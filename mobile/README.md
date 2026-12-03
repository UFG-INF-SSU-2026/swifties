# Swifties Monitor — app mobile (Expo Go)

Equivalente mobile do `../dashboard`: conecta ao broker Mosquitto por **MQTT sobre WebSocket (porta 9001)**, assina `consumidor/+/decisao` e mostra, por ativo, estado (Normal/Atenção/Crítico/…), RMS Norm, ΔT, curtose, gráficos de tendência e histórico de mudanças de estado. Vibra ao entrar em estado **Crítico** (desativável).

Além de ler, o app **interage com o circuito**:

- **Modo manutenção (aba Ativos):** o botão do card publica um comando em `app/<ativo>/comando`. O hub suspende o diagnóstico do ativo (estado `MANUTENCAO`) e repassa o estado ao nó, que pisca o LED em branco. Ao encerrar, o hub reaprende a linha de base. O botão só confirma quando a decisão do hub muda, e avisa se ele não responder em 8 s.
- **Celular como sensor de vibração (aba Sensor):** o acelerômetro (`expo-sensors`, já incluso no Expo Go) é lido a ~100 Hz. A cada 2 s o app calcula RMS, pico, curtose e frequência dominante **com o mesmo algoritmo do ESP32** (`src/sensor.ts` ↔ `publisher/sensores.py`) e publica um evento `medicao.vibracao` do contrato v1 em `swifties/mobile/<id>/medicao/vibracao`. O hub trata o celular como mais um ativo (`celular-<id>`). Como o celular não tem termômetro, ele usa sempre o DS18B20 do ESP32: o app escolhe sozinho a máquina do ESP32 (a que já publicou ΔT, o `motor-linha3-02`), os eventos levam `temperaturaDe` e o hub calcula o ΔT do celular com esse termômetro. A aba mostra também um gráfico do RMS medido no próprio celular. A transmissão continua ao trocar de aba.

Para demonstrar o sensor: celular parado na mesa ao iniciar (linha de base) → apoiado sobre algo que vibre ou balançado por ~25 s (Atenção) → vibração forte com batidas, que elevam a curtose (Crítico). Precisa de um celular real: o simulador iOS não tem acelerômetro.

## Rodar
1. Suba o broker (`../broker`) e o consumidor (`../consumidor`) e algum publisher/mock.
2. ```bash
   cd mobile && npm install && npx expo start
   ```
3. Escaneie o QR code com o Expo Go (celular e computador na mesma rede Wi-Fi).
4. Na aba **Ajustes**, informe o IP do computador (ex.: `192.168.1.241`), porta `9001`, usuário/senha (`mobile`/`mobile123`). Fica salvo no aparelho. O usuário `mobile` só lê decisões, envia comandos e publica como sensor (ver `../broker/README.md`).

Obs.: `localhost` não funciona no celular — use o IP da LAN. Se não conectar, libere a porta 9001 no firewall.
