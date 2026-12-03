# Nó produtor — ESP32 (MicroPython, Wokwi)

Mede vibração e temperatura de um motor, valida as leituras, detecta máquina ligada/desligada e publica eventos (contrato v1) via MQTT. Guarda eventos em buffer quando o enlace cai e reenvia ao restabelecer.

## Executar

### Wokwi no VS Code (recomendado)
A simulação roda na própria máquina: não pausa quando a aba do navegador fica em segundo plano, e o gateway privado do Wokwi alcança o broker local direto (`host.wokwi.internal:1883`), sem ngrok. No site, cada PUBACK atravessa o gateway público do Wokwi e o túnel; medimos eventos chegando com 30 s ou mais de atraso, o que deixa o hub sem dados na janela de 30 s.

1. Subir o broker (`../broker/README.md`; o ngrok não é necessário) e o consumidor.
2. Instalar no VS Code a extensão **Wokwi Simulator** e ativar a licença gratuita (`F1` → *Wokwi: Request a New License*).
3. Instalar o `mpremote`: `../.venv/bin/pip install mpremote` (ou `pip install mpremote`).
4. Rodar `./publisher/wokwi-vscode.sh` uma vez: ele baixa o firmware do MicroPython (v1.28.0, a mesma do `diagram.json`) para `publisher/micropython.bin`, que não é versionado.
5. No VS Code: `F1` → *Wokwi: Select Config File* → `publisher/wokwi.toml`; depois `F1` → *Wokwi: Start Simulator*. O diagrama abre com o MicroPython sem nenhum script.
6. Rodar `./publisher/wokwi-vscode.sh` de novo: ele envia `sensores.py` e `evento.py` ao ESP32 simulado pela serial virtual (porta 4000) e executa `main.py`, mostrando o console no terminal. Para aplicar uma mudança no código, `Ctrl-C` e rodar o script outra vez.

Em `main.py`, `USAR_GATEWAY_LOCAL = True` seleciona `host.wokwi.internal:1883`.

### Site do Wokwi
1. Subir o broker (`../broker/README.md`) e copiar o endereço público do ngrok.
2. Novo projeto no Wokwi: **ESP32 · MicroPython**.
3. Substituir `diagram.json` e `main.py`; criar `sensores.py` e `evento.py`.
4. Em `main.py`, `USAR_GATEWAY_LOCAL = False` e ajustar o endereço e a porta do ngrok.
5. Iniciar a simulação e manter a aba do Wokwi **visível**: o navegador desacelera a simulação em segundo plano. Na máquina local: `docker compose exec mosquitto mosquitto_sub -t 'swifties/#' -v`.

## Arquivos
| Arquivo | Responsabilidade |
|---|---|
| `main.py` | configuração, laço principal, botão, LED, estado operacional |
| `wokwi.toml`, `wokwi-vscode.sh` | simulação no Wokwi para VS Code (firmware, serial virtual, envio dos módulos) |
| `sensores.py` | MPU6050, DS18B20, janela de vibração, indicadores, validação |
| `evento.py` | contrato v1, buffer store-and-forward, conexão MQTT |

## Montagem
| Componente | Pino | Papel |
|---|---|---|
| MPU6050 | 21 (SDA) / 22 (SCL) | vibração |
| DS18B20 carcaça | 18 | temperatura da carcaça |
| DS18B20 ambiente | 19 | temperatura ambiente |
| Botão | 4 | cortar / restabelecer enlace (simulado) |
| LED RGB + 3× 220 Ω | 25 / 26 / 27 | estado do nó |

Cada DS18B20 fica em um barramento próprio: evita depender da ordem de varredura do 1-Wire.

## Funcionamento
| A cada | O quê |
|---|---|
| 2 s | converte temperaturas; lê 750 ms depois (sem bloquear) → `medicao.temperatura` |
| 2 s | janela de 64 amostras a ~100 Hz → indicadores → `medicao.vibracao`; se o estado operacional mudar → `maquina.mudanca_operacao` |
| 50 ms | mantém a conexão MQTT, publica eventos do buffer (mais antigo primeiro) por até 300 ms, atualiza LED |
| 1 s | lê o canal de comando (estado de manutenção) sem bloquear |

**Vibração.** Cada amostra = leitura real do MPU6050 + `A·sin(2π·29,6·t)` na direção do deslocamento do acelerômetro + ruído, com `A = ‖a − a_repouso‖` (repouso = 0, 0, 1 g; teto 4 g; zona morta 0,05 g), fixada pela primeira leitura de cada janela. No Wokwi, a intensidade é controlada pelos sliders de aceleração do MPU6050; `rms_resultante ≈ 0,707 × A`. Da janela: `rms_x/y/z`, `rms_resultante` (gravidade removida pela média), `pico`, `curtose` e `freq_dominante` (cruzamentos de zero com histerese).

**Estado operacional.** `LIGADA` se `rms_resultante ≥ 0,20 g`; `DESLIGADA` se `< 0,10 g`; entre os dois mantém o estado (histerese). A mudança só vale após **2 janelas** consecutivas. A classificação NORMAL/ATENÇÃO/CRÍTICO é do consumidor.

## Validação
| Fluxo | `INVALIDO` quando (`motivo`) |
|---|---|
| Vibração | MPU6050 não responde (`mpu_sem_resposta`) · magnitude real fora de 0,05–8 g (`mpu_fora_de_faixa`) · `pico < rms_resultante` · RMS > 50 g · curtose fora de 1–50 |
| Temperatura | sensor ausente · fora de −10–150 °C · ambiente ≥ carcaça + 5 °C · variação > 5 °C/min em relação à leitura anterior (`salto_de_temperatura`) |

Evento inválido **é publicado** com `quality: "INVALIDO"` e `motivo` — o consumidor conta a falha; nada some em silêncio.

## Contrato v1
```json
{
  "schemaVersion": 1,
  "eventId": "esp32-07-1789612330-3",
  "eventType": "medicao.vibracao",
  "deviceId": "esp32-07",
  "entityId": "motor-linha3-02",
  "sequence": 3,
  "eventTime": "2026-09-17T02:32:15Z",
  "quality": "VALIDO",
  "motivo": null,
  "data": { "rms_x": 1.379, "rms_y": 0.011, "rms_z": 0.012, "rms_resultante": 1.379,
            "pico": 1.97, "curtose": 1.5, "freq_dominante": 29.4 }
}
```
| `eventType` | `data` |
|---|---|
| `medicao.vibracao` | `rms_x`, `rms_y`, `rms_z`, `rms_resultante`, `pico` (g), `curtose`, `freq_dominante` (Hz) |
| `medicao.temperatura` | `temp_carcaca`, `temp_ambiente`, `delta_t` (°C) |
| `maquina.mudanca_operacao` | `estado`, `anterior`, `rms_resultante` |

- `eventId = deviceId-bootId-sequence`; `bootId` = horário NTP no boot → único mesmo após reinício (chave de deduplicação).
- `eventTime` em UTC (NTP). Se o evento for do buffer, `eventTime` é o da medição, não o do envio.
- Com medição inválida, `data` pode ser `null`.

## MQTT
| Tópico | Conteúdo | QoS | Retido |
|---|---|---|---|
| `swifties/esp32-07/medicao/vibracao` | evento `medicao.vibracao` | 1 | não |
| `swifties/esp32-07/medicao/temperatura` | evento `medicao.temperatura` | 1 | não |
| `swifties/esp32-07/maquina/mudanca_operacao` | evento `maquina.mudanca_operacao` | 1 | não |
| `swifties/esp32-07/status` | `ONLINE` ao conectar · `OFFLINE` (last will) | 1 | sim |

- Tópico = `swifties/<deviceId>/` + `eventType` com `.` trocado por `/`. O consumidor assina `swifties/#`.
- **QoS 1:** o nó espera o PUBACK do broker (timeout 5 s). Sem PUBACK, o evento continua no buffer e é reenviado — o consumidor pode receber repetição e deduplica por `eventId`.
- **Last will:** se a conexão cair sem DISCONNECT (queda real ou botão), o broker publica `OFFLINE` em nome do nó. O silêncio fica visível.
- **Reconexão:** nova tentativa a cada 5 s.
- Autenticação por usuário/senha (`esp32-07`) e ACL: o nó só publica em `swifties/esp32-07/#`. Sem TLS (protótipo): pelo túnel ngrok a senha trafega em claro.

## Buffer e enlace
Lista de até 100 eventos. Cheia → descarta o mais antigo e conta `perdidos`. Um evento só sai do buffer após o PUBACK.

| LED | Significado |
|---|---|
| azul | inicializando |
| verde | em dia |
| amarelo | drenando buffer |
| vermelho | desconectado ou buffer cheio |
| magenta | última leitura inválida |
| branco piscando | ativo em manutenção (comandado pelo app) |

## Canal de volta (hub → nó)
O nó assina `consumidor/motor-linha3-02/manutencao` (QoS 1) a cada conexão. O consumidor publica ali, com `retain`, o estado de manutenção decidido a partir do app, então um nó que reinicia recebe o estado atual logo após assinar. O laço lê o canal sem bloquear (`check_msg`) uma vez por segundo. Com o enlace caído vale o vermelho; ao reconectar, o estado retido volta.

## Roteiro de demonstração
1. **Máquina ligada:** deslocar o acelerômetro ~2 g (ex.: X = 2 g, Z = 1 g) → após 2 janelas, `[OPERACAO] DESCONHECIDO -> LIGADA`. Esperar ~15 s: o consumidor aprende a linha de base com esse deslocamento; só depois variar a intensidade.
2. **Desligar:** voltar o acelerômetro ao repouso (0, 0, 1 g) → após ~10 s, evento `maquina.mudanca_operacao` com `DESLIGADA`.
3. **Falha de enlace (simulada):** botão → socket fechado sem DISCONNECT → `OFFLINE` aparece no `mosquitto_sub`, LED vermelho, `[BUFFER]` a cada evento. Botão de novo → `ONLINE`, LED amarelo, eventos atrasados chegam em ordem de `sequence` com `eventTime` original.
4. **Falha real do broker:** `docker compose stop mosquitto` → `[MQTT] envio falhou`, tentativas a cada 5 s; `docker compose start mosquitto` → reconecta e drena o buffer.
5. **Sensor solto:** alterar bruscamente o DS18B20 da carcaça → um evento `INVALIDO / salto_de_temperatura`, LED magenta; a leitura seguinte já é válida.
6. **Manutenção pelo app:** no app, em **Ativos**, tocar em **Iniciar manutenção** no card do `motor-linha3-02` → `[MANUTENCAO] iniciada` no console e LED branco piscando; o card fica Manutenção. **Encerrar manutenção** → LED volta ao normal e o hub reaprende a linha de base.
7. **Acelerômetro com defeito:** zerar os três eixos do MPU6050 (diferente do repouso, que mantém Z = 1 g) → `INVALIDO / mpu_fora_de_faixa`.

## Limitações declaradas
- A oscilação é **sintetizada** sobre a leitura real: o Wokwi só oferece valores estáticos no MPU6050, então o acelerômetro controla a *intensidade* (deslocamento em relação ao repouso) e não a forma de onda. O processamento é real; o fenômeno, não. No hardware real, `SIMULAR_VIBRACAO = False` em `sensores.py` desliga a injeção (e convém configurar o filtro passa-baixa do MPU, registrador 0x1A, por causa de aliasing a 100 Hz).
- A linha de base do consumidor é o deslocamento em que o acelerômetro está nos primeiros ~15 s após o boot.
- A janela de vibração bloqueia o laço por ~0,64 s a cada 2 s (o botão usa interrupção e não é perdido).
- `freq_dominante` por cruzamentos de zero tem resolução de ~0,8 Hz; a curtose de uma senoide pura é 1,5, então a curtose só varia com ruído.
- Buffer em RAM: reiniciar o ESP32 perde os eventos pendentes.
- QoS 1 confirma só a entrega ao broker, não que o consumidor validou ou processou o evento.
- O publish QoS 1 bloqueia o laço até o PUBACK (pelo túnel, tipicamente centenas de ms).
- O endereço do ngrok gratuito muda a cada reinício: é preciso atualizar `main.py`.