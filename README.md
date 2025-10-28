# Projeto ESP8266 com SinricPro - Controle de Relé IoT

Este projeto implementa um sistema de automação residencial usando ESP8266 (NodeMCU v2) que permite controlar um relé tanto localmente (botão físico) quanto remotamente através da plataforma SinricPro, integrando com assistentes de voz como Alexa e Google Assistant.

## 📋 Funcionalidades

- **Controle Local**: Botão físico para ligar/desligar o relé
- **Controle Remoto**: Controle via aplicativo SinricPro
- **Integração com Assistentes de Voz**: Compatível com Alexa e Google Assistant
- **Feedback em Tempo Real**: Sincronização entre controle local e remoto
- **Debounce**: Proteção contra múltiplos acionamentos acidentais
- **Monitoramento Serial**: Log detalhado das operações

## 🛠️ Componentes Necessários

### Hardware

- **ESP8266 NodeMCU v2** - Microcontrolador principal
- **Módulo Relé** - Para controlar cargas AC/DC
- **Botão (Push Button)** - Controle manual local
- **Resistor Pull-up** (se necessário) - Para o botão
- **Jumpers e Protoboard** - Para conexões

### Software

- **PlatformIO** - Ambiente de desenvolvimento
- **Arduino Framework** - Framework base
- **Biblioteca SinricPro** - Comunicação com a plataforma
- **ESP8266WiFi** - Conectividade Wi-Fi

## 🔧 Configuração do Hardware

### Pinagem

```
ESP8266 NodeMCU v2:
├── GPIO 0 (D3) ──── Botão ──── GND
├── GPIO 5 (D1) ──── IN do Módulo Relé
├── 3.3V ──────────── VCC do Módulo Relé
└── GND ───────────── GND do Módulo Relé
```

### Diagrama de Ligação

```
[ESP8266]     [Módulo Relé]     [Carga AC/DC]
    │              │                 │
    D1 ────────── IN               │
    3V3 ─────────── VCC             │
    GND ─────────── GND             │
                    │                 │
                   COM ──────────── Fase
                   NO ───────────── Carga
```

## ⚙️ Configuração do Software

### 1. Configuração da Rede Wi-Fi

Edite as constantes no arquivo `src/main.cpp`:

```cpp
#define WIFI_SSID "SEU_WIFI_AQUI"      // Nome da rede Wi-Fi
#define WIFI_PASS "SUA_SENHA_AQUI"     // Senha da rede Wi-Fi
```

### 2. Configuração do SinricPro

1. Acesse [SinricPro.com](https://sinric.pro/) e crie uma conta
2. Crie um novo dispositivo do tipo "Switch"
3. Copie as credenciais e atualize no código:

```cpp
#define APP_KEY "sua-app-key-aqui"
#define APP_SECRET "seu-app-secret-aqui"
#define SWITCH_ID "seu-switch-id-aqui"
```

### 3. Instalação e Upload

#### Usando PlatformIO

```bash
# Clone o repositório
git clone [url-do-repositorio]
cd Projeto-01

# Compile e faça upload
pio run --target upload

# Monitor serial (opcional)
pio device monitor
```

#### Dependências Automáticas

O arquivo `platformio.ini` já está configurado com:

- Plataforma: ESP8266
- Board: NodeMCU v2
- Framework: Arduino
- Biblioteca: SinricPro SDK

## 🚀 Como Usar

### 1. Primeira Inicialização

1. Faça upload do código para o ESP8266
2. Abra o monitor serial (9600 baud)
3. Aguarde a conexão Wi-Fi e SinricPro
4. Verifique as mensagens de status

### 2. Controle Local

- **Pressione o botão** conectado ao GPIO 0
- O relé mudará de estado (ON/OFF)
- O estado será sincronizado com a plataforma SinricPro

### 3. Controle Remoto

- Use o aplicativo **SinricPro** no smartphone
- Controle via **Alexa**: "Alexa, ligar [nome do dispositivo]"
- Controle via **Google Assistant**: "Ok Google, ligar [nome do dispositivo]"

## 📊 Funcionamento Detalhado

### Estados do Sistema

```
Estado Inicial: Relé DESLIGADO (HIGH)
├── Comando Local (Botão) ──► Inverte estado + Notifica SinricPro
├── Comando Remoto (App/Voz) ──► Recebe estado + Atualiza relé
└── Feedback: Serial Monitor mostra todas as operações
```

### Lógica do Relé

- **Relé ATIVO**: GPIO LOW (lógica invertida)
- **Relé INATIVO**: GPIO HIGH
- **Proteção Debounce**: 1 segundo entre acionamentos

### Fluxo de Comunicação

```mermaid
graph TD
    A[ESP8266] --> B[Wi-Fi Router]
    B --> C[Internet]
    C --> D[SinricPro Server]
    D --> E[Aplicativo]
    D --> F[Alexa/Google]

    G[Botão Local] --> A
    A --> H[Módulo Relé]
    H --> I[Carga]
```

## 🔗 Como Funciona a Conexão NodeMCU ↔ SinricPro ↔ Alexa

### Visão Geral da Arquitetura

A comunicação entre NodeMCU, SinricPro e Alexa funciona através de uma arquitetura em nuvem que atua como ponte entre os dispositivos:

```
[Alexa Echo] ──► [Amazon Cloud] ──► [SinricPro Cloud] ──► [NodeMCU via WiFi]
     ↑                                      ↓
[Comando de Voz]                    [Resposta/Status]
```

### 1. 🏠 Configuração Inicial do NodeMCU

#### Conexão Wi-Fi

```cpp
void setupWiFi() {
    WiFi.begin(WIFI_SSID, WIFI_PASS);
    // NodeMCU conecta na rede local
    // Obtém IP local (ex: 192.168.1.100)
}
```

#### Estabelecimento da Conexão SinricPro

```cpp
void setupSinricPro() {
    SinricProSwitch& mySwitch = SinricPro[SWITCH_ID];
    mySwitch.onPowerState(onPowerState);
    SinricPro.begin(APP_KEY, APP_SECRET);
    // Conecta aos servidores SinricPro via WebSocket Seguro (WSS)
}
```

### 2. 🌐 Funcionamento do SinricPro (Servidor Intermediário)

O SinricPro atua como **ponte** entre dispositivos IoT e assistentes de voz:

#### Características:

- **Protocolo**: WebSocket Seguro (WSS) na porta 443
- **Autenticação**: APP_KEY + APP_SECRET
- **Identificação**: SWITCH_ID único para cada dispositivo
- **Função**: Traduzir comandos de voz em comandos para dispositivos IoT

#### Fluxo de Dados:

```
NodeMCU ←──→ SinricPro Cloud ←──→ Amazon Alexa Service
   ↑              ↑                     ↑
WebSocket     REST API             Voice Commands
(Tempo Real)  (HTTP/HTTPS)        (Natural Language)
```

### 3. 🎤 Integração com Amazon Alexa

#### Configuração na Alexa:

1. **Skill SinricPro**: Instalada no aplicativo Alexa
2. **Account Linking**: Conecta conta SinricPro com Amazon
3. **Device Discovery**: Alexa encontra dispositivos SinricPro
4. **Voice Recognition**: Processa comandos em linguagem natural

#### Processo de Comando de Voz:

```mermaid
sequenceDiagram
    participant User
    participant Alexa
    participant Amazon
    participant SinricPro
    participant NodeMCU

    User->>Alexa: "Alexa, ligar a luz"
    Alexa->>Amazon: Processa comando de voz
    Amazon->>Amazon: Converte para intent JSON
    Amazon->>SinricPro: Envia comando via REST API
    SinricPro->>NodeMCU: Transmite via WebSocket
    NodeMCU->>NodeMCU: Executa ação (liga relé)
    NodeMCU->>SinricPro: Confirma status
    SinricPro->>Amazon: Retorna confirmação
    Amazon->>Alexa: Resposta de voz
    Alexa->>User: "Ok, ligando a luz"
```

### 4. 📡 Detalhes Técnicos da Comunicação

#### WebSocket Connection (NodeMCU ↔ SinricPro)

```cpp
// Conexão permanente bidirecional
SinricPro.handle(); // Mantém conexão ativa no loop()

// Recebimento de comandos
bool onPowerState(const String &deviceId, bool &state) {
    // Recebe comando do SinricPro
    myPowerState = state;
    digitalWrite(RELE_PIN, myPowerState ? LOW : HIGH);
    return true; // Confirma execução
}

// Envio de status
mySwitch.sendPowerStateEvent(myPowerState);
// Notifica SinricPro sobre mudança local
```

#### Formato das Mensagens JSON

```json
// Comando recebido (SinricPro → NodeMCU)
{
    "deviceId": "690144dcacd5d3d66b57a517",
    "action": "setPowerState",
    "value": {
        "state": true
    }
}

// Resposta enviada (NodeMCU → SinricPro)
{
    "deviceId": "690144dcacd5d3d66b57a517",
    "action": "setPowerState",
    "value": {
        "state": true
    },
    "success": true
}
```

### 5. 🔄 Sincronização Bidirecional

#### Controle Local → Nuvem

```cpp
void handleButtonPress() {
    if (digitalRead(BUTTON_PIN) == LOW) {
        myPowerState = !myPowerState;
        digitalWrite(RELE_PIN, myPowerState ? LOW : HIGH);

        // Notifica SinricPro da mudança local
        SinricProSwitch& mySwitch = SinricPro[SWITCH_ID];
        mySwitch.sendPowerStateEvent(myPowerState);
        // Alexa recebe atualização em tempo real
    }
}
```

#### Controle Remoto → Local

```cpp
bool onPowerState(const String &deviceId, bool &state) {
    // Comando vem da Alexa via SinricPro
    myPowerState = state;
    digitalWrite(RELE_PIN, myPowerState ? LOW : HIGH);
    return true; // Confirma para SinricPro → Alexa
}
```

### 6. 🛡️ Segurança e Autenticação

#### Camadas de Segurança:

1. **WPA2/WPA3**: Rede Wi-Fi criptografada
2. **TLS/SSL**: Comunicação HTTPS/WSS criptografada
3. **API Keys**: APP_KEY + APP_SECRET únicos
4. **Device ID**: SWITCH_ID para identificação específica
5. **OAuth 2.0**: Account linking Alexa ↔ SinricPro

#### Fluxo de Autenticação:

```
1. NodeMCU autentica com SinricPro (APP_KEY + APP_SECRET)
2. SinricPro valida credenciais
3. Estabelece conexão WebSocket segura
4. Alexa já está autenticada via Account Linking
5. Comandos são roteados com base no SWITCH_ID
```

### 7. ⚡ Latência e Performance

#### Tempos Típicos:

- **Comando Local**: < 100ms (direto no NodeMCU)
- **Comando Alexa**: 1-3 segundos (através da nuvem)
- **Sincronização**: < 500ms (WebSocket em tempo real)

#### Otimizações:

```cpp
SinricPro.handle(); // Chamado no loop() para manter conexão ativa
// Reconexão automática em caso de queda
// Heartbeat para detectar desconexões
```

### 8. 🔧 Troubleshooting de Conectividade

#### Problemas Comuns:

| Sintoma                            | Causa Provável                 | Solução                      |
| ---------------------------------- | ------------------------------ | ---------------------------- |
| Alexa não encontra dispositivo     | Account linking não feito      | Reconfigurar skill SinricPro |
| Comando local funciona, remoto não | Problema de internet/SinricPro | Verificar conexão WebSocket  |
| Delay muito alto                   | Rede Wi-Fi lenta               | Melhorar sinal Wi-Fi         |
| Desconexões frequentes             | Roteador com timeout baixo     | Configurar keep-alive        |

#### Debug via Serial Monitor:

```
Connected to SinricPro          ← Conexão WebSocket OK
Device turned on (via SinricPro) ← Comando da Alexa recebido
Device turned off (manually)    ← Botão local pressionado
```

## 🔍 Monitoramento e Debug

### Monitor Serial

O sistema fornece logs detalhados:

```
[Wifi]: Connecting.....connected!
[WiFi]: IP-Address is 192.168.1.100
Connected to SinricPro
Device 690144dcacd5d3d66b57a517 turned on (via SinricPro)
Device 690144dcacd5d3d66b57a517 turned off (manually via flashbutton)
```

### Solução de Problemas

| Problema              | Possível Causa           | Solução                         |
| --------------------- | ------------------------ | ------------------------------- |
| Não conecta Wi-Fi     | SSID/senha incorretos    | Verificar credenciais           |
| Não conecta SinricPro | APP_KEY/SECRET inválidos | Verificar credenciais SinricPro |
| Relé não responde     | Conexão GPIO incorreta   | Verificar pinagem               |
| Botão não funciona    | Pull-up não configurado  | Verificar INPUT_PULLUP          |

## 📁 Estrutura do Projeto

```
Projeto-01/
├── platformio.ini          # Configuração do PlatformIO
├── src/
│   └── main.cpp            # Código principal
├── include/                # Headers personalizados (vazio)
├── lib/                    # Bibliotecas locais (vazio)
├── test/                   # Testes unitários (vazio)
└── README.md              # Este arquivo
```

## 🔒 Segurança

- **Credenciais Wi-Fi**: Mantenha em local seguro
- **Chaves SinricPro**: Não compartilhe publicamente
- **Rede Local**: Use rede Wi-Fi segura (WPA2/WPA3)
- **Controle de Acesso**: Configure permissões no SinricPro

## 🚀 Possíveis Expansões

- **Múltiplos Relés**: Controle de várias cargas
- **Sensores**: Temperatura, umidade, movimento
- **Scheduling**: Programação de horários
- **Feedback Visual**: LEDs de status
- **Interface Web**: Página de configuração local
- **OTA Updates**: Atualizações remotas

## 📄 Licença

Este projeto é desenvolvido para fins educacionais. Use com responsabilidade e de acordo com as regulamentações locais de instalações elétricas.

## 🤝 Contribuições

Sinta-se à vontade para contribuir com melhorias, correções de bugs ou novas funcionalidades através de Pull Requests.

---

**⚠️ Aviso de Segurança**: Sempre desligue a alimentação elétrica antes de fazer conexões com cargas AC. Em caso de dúvidas, consulte um eletricista qualificado.
