# Consumidor — hub local (névoa)

POC do consumidor MQTT: assina os eventos do nó (`../publisher`) via broker
(`../broker`), junta vibração e temperatura numa janela deslizante por
ativo e aplica a regra de degradação sustentada de `atv02.md` (questão 9),
publicando a decisão de volta em MQTT.

```
mosquitto (../broker) ──swifties/#──► consumidor ──consumidor/<entityId>/decisao──► mosquitto_sub
app mobile ──app/<entityId>/comando──► consumidor ──consumidor/<entityId>/manutencao (retido)──► nó (LED)
```

## Comandos do app: modo manutenção

O app publica `{"acao": "INICIAR_MANUTENCAO" | "ENCERRAR_MANUTENCAO", "origem": "<clientId>"}` em
`app/<entityId>/comando`. O consumidor:

- ignora ativos que nunca enviaram evento e ações desconhecidas;
- ao **iniciar**, passa a publicar `MANUTENCAO` para o ativo (o diagnóstico fica suspenso, mesmo com vibração anômala ou silêncio do nó);
- ao **encerrar**, descarta a linha de base e as janelas: o ativo passou por intervenção, então o hub a reaprende (`DADOS_INSUFICIENTES` → `NORMAL`);
- publica o estado em `consumidor/<entityId>/manutencao` com `retain`. O nó assina esse tópico e pisca o LED em branco. O próprio consumidor também o assina, então uma manutenção em andamento sobrevive ao reinício do hub.

## Nós só de vibração (celular como sensor)

O app pode publicar `medicao.vibracao` (contrato v1) a partir do acelerômetro do celular, em `swifties/mobile/<deviceId>/...`. Um ativo que nunca enviou temperatura é avaliado só por vibração: não exige o mínimo de amostras de temperatura e a regra usa apenas RMS e curtose (`CRITICO` exige RMS ≥ 2× a baseline **e** curtose ≥ 6; `ATENCAO`, 80% das janelas acima de 1,5× a baseline). A baseline de RMS tem piso de 0,02 g, para um sensor parado (só ruído) não gerar RMS normalizado enorme.

**Temperatura emprestada.** O celular não tem termômetro. Quando ele está apoiado numa máquina, o evento de vibração traz o campo opcional `"temperaturaDe": "<entityId>"`, e o consumidor usa as temperaturas desse ativo (o DS18B20 do ESP32) na janela do celular: o card do celular passa a ter ΔT, e as regras térmicas (`ATENCAO` com ΔT ≥ baseline + 10 °C, `CRITICO` com RMS ≥ 2× e ΔT ≥ baseline + 20 °C) valem também para ele. Sem o campo, o ativo volta a ser avaliado só por vibração.

## Rodar

### Com Docker Compose
```bash
cd marco2/consumidor
cp .env.example .env          
docker compose up --build
```
Por padrão `MQTT_HOST=host.docker.internal`, que alcança o broker publicado
por `docker compose up` em `../broker` (porta `1883` exposta ao host).

### Sem Docker
```bash
cd marco2/consumidor
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
MQTT_HOST=localhost python main.py
```

## Acompanhar
```bash
mosquitto_sub -h localhost -t 'consumidor/#' -v
```

## Testar sem o Wokwi/ngrok

`ferramentas/mock_publisher.py` publica eventos sintéticos do contrato v1
direto no broker local:

```bash
python3 ferramentas/mock_publisher.py --cenario normal
python3 ferramentas/mock_publisher.py --cenario atencao
python3 ferramentas/mock_publisher.py --cenario critico
python3 ferramentas/mock_publisher.py --cenario desligada
python3 ferramentas/mock_publisher.py --cenario invalido
python3 ferramentas/mock_publisher.py --cenario duplicata
python3 ferramentas/mock_publisher.py --cenario sem_comunicacao
```

A janela é de 30s (mínimo de 3 amostras de cada tipo) e o ΔT usa a média das 3 últimas temperaturas, para uma mudança no sensor aparecer em poucos segundos. A janela segue o **relógio do próprio nó** (o maior `eventTime` recebido dele), não o relógio do hub: no Wokwi a simulação roda mais devagar que o tempo real e o `eventTime` do ESP32 chega dezenas de segundos atrasado (medimos ~95 s, crescendo), o que esvaziaria uma janela pelo relógio do hub. A falta de comunicação (`SEM_COMUNICACAO`, 15 s) continua medida pela chegada dos eventos. Na temperatura emprestada, o celular usa as temperaturas da máquina na janela do relógio dela. O `rmsNorm` publicado é o da última medição (o painel responde em segundos), mas a decisão usa a mediana e a fração de excedentes da janela inteira. A cada ciclo o consumidor publica a decisão atual (com `retain`), não só quando ela muda, para o dashboard ter métricas novas a cada 2s e mostrar o último estado ao abrir.

Rode `python main.py` numa aba e o cenário desejado em outra. Os cenários `atencao`/`critico` esperam ~12s entre a rajada que define a baseline e a rajada anômala, de propósito: o consumidor só reavalia a cada 2s (`PASSO_S`), então as duas rajadas precisam cair em ciclos diferentes — senão a primeira avaliação mistura as duas e aprende uma baseline errada (e sempre volta `NORMAL` na primeira janela).

## Persistência (TimescaleDB)

O consumidor grava no TimescaleDB enquanto roda (`db.py`, thread própria, em lotes):
`medicoes_vibracao` e `medicoes_temperatura` (só eventos `VALIDO`) e `decisoes` (só quando o estado do ativo muda). Esquema em `db/schema.sql` (hypertables, compressão após 7 dias, retenção de 1 ano nas medições), aplicado automaticamente na conexão (`DB_APLICAR_SCHEMA=1`).

Configure no `.env`: `POSTGRES_HOST` (IP da VPS), `POSTGRES_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`. Sem `POSTGRES_HOST` a gravação fica desabilitada. Se o banco cair, o hub segue decidindo e tenta de novo a cada 5 s (fila de até 5000 itens; excedendo, descarta os mais antigos).
