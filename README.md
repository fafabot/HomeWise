# HomeWise — Ecossistema IoT de Monitoramento Residencial (Água & Energia)

![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?style=flat-square&logo=node.js&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Cloud%20Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-Schema%20Relacional-4479A1?style=flat-square&logo=mysql&logoColor=white)
![ESP8266](https://img.shields.io/badge/ESP8266-C%2B%2B%20%2F%20PlatformIO-E7352C?style=flat-square&logo=espressif&logoColor=white)
![React Native](https://img.shields.io/badge/Mobile-React%20Native%20%2F%20Expo-61DAFB?style=flat-square&logo=react&logoColor=black)

> **TCC — Curso Técnico em Desenvolvimento de Sistemas**  
> Escola SENAI "Luis Eulálio de Bueno Vidigal Filho" (SENAI Suzano – SP, 2026)

O **HomeWise** é um ecossistema completo de Internet das Coisas (IoT) desenvolvido para monitorar o consumo residencial de **água** e **energia elétrica** em tempo real. Em vez de descobrir vazamentos, desperdícios ou sobrecargas apenas no fechamento da fatura mensal, o morador acompanha as medições ao vivo no celular, define metas e recebe alertas automáticos de anomalias.

---

## Repositórios do Ecossistema

| Camada | Repositório | Stack Principal |
| :--- | :--- | :--- |
| **Firmware IoT + API Back-end + Regras Cloud** | **[HomeWise](https://github.com/fafabot/HomeWise)** *(este repo)* | C++ (PlatformIO/ESP8266), Node.js, Express 5, Cloud Firestore, MySQL |
| **Aplicativo Mobile** | **[HomeWise-Mobile](https://github.com/fafabot/HomeWise-Mobile)** | React Native, Expo, TypeScript, Firebase Auth & Firestore |
| **Hotsite & Dashboard Web** | **[Homewise_](https://github.com/gbmatheuss/Homewise_)** | HTML5, CSS3, JavaScript |

---

## Arquitetura do Sistema

```mermaid
flowchart LR
    A["Sensor YF-S201 (Água)"] --> C["Central HomeWise\nESP8266 (C++ / PlatformIO)"]
    B["PZEM-004T v3 (Energia AC)"] --> C
    C --> D["Display OLED SSD1306\n(Leitura Local I2C)"]
    C -->|"Ingestão Direta HTTPS/TLS (10s)\n(Produção / 100% Online)"| F["Google Cloud Firestore\n+ Regras RBAC / LGPD"]
    C -.->|"Modo Alternativo / Local\n(HTTP POST JSON)"| E["API Back-end\nNode.js + Express 5"]
    E -.-> F
    E -.->|"Schema Relacional"| G["MySQL"]
    F -->|"onSnapshot Tempo Real"| H["App Mobile\nReact Native + Expo + TS"]
```

> **Decisão arquitetural da entrega final:** para o sistema funcionar **100% online** sem depender de um computador ou servidor local ligado, a versão final do firmware envia as leituras diretamente ao **Google Cloud Firestore via HTTPS/TLS** (com validação estrutural/física e RBAC aplicados em `firestore.rules`). A **API REST em Node.js + Express 5 (`api/`)** permanece mantida no repositório como camada intermediária/alternativa com validação de payload e consultas REST.

---

## Principais Destaques Técnicos

### Back-end, Dados & Segurança
* **Ingestão Direta em Nuvem + Segurança (`firestore.rules`):** na versão final, o ESP8266 grava diretamente no **Cloud Firestore** via HTTPS/TLS, com regras granulares de segurança validando tipos e faixas físicas, controle de acesso por papéis (**RBAC**: `morador`, `admin`, `suporte`), bloqueio contra escalonamento de privilégios, isolamento **multitenant** por `dispositivo_id`, imutabilidade dos logs de telemetria (`leituras`) e exclusão de conta em conformidade com a **LGPD**.
* **API RESTful (`api/server.js`):** desenvolvida e mantida no repositório em **Node.js + Express 5** como camada intermediária/alternativa, com normalização e validação rigorosa de payload (limites físicos de tensão, vazão, potência e energia), controle de CORS, limite de corpo JSON (`32kb`) e suporte a **Firebase Admin SDK** com fallback via **Firestore REST API**.
* **Otimização de Custos & Persistência:** modelagem híbrida preparada para **Cloud Firestore** (com downsampling diário em `consumo_diario` e envio espaçado a cada 10s — 8.640 gravações/dia dentro do plano gratuito Spark) e esquema relacional **MySQL** (`api/sql/schema.sql`) com índice composto `(dispositivo_id, criado_em)`.

### Firmware & Hardware Embarcado (`src/`, `include/`)
* **Microcontrolador:** ESP8266 (`WeMos D1 R1` / `LOLIN NodeMCU V3`) compilado em **C++ via PlatformIO**.
* **Sensores reais integrados:**
  * **YF-S201 (Água):** leitura por interrupção externa (`GPIO14`) com divisor de tensão de proteção (`5V → 3,3V`) e calibração empírica de vazão.
  * **Peacefair PZEM-004T v3 (Energia):** comunicação UART via `EspSoftwareSerial` medindo tensão RMS (`V`), corrente (`A`), potência ativa (`W`) e energia acumulada (`kWh`).
  * **Display OLED SSD1306 (I2C `0x3C`):** acompanhamento instantâneo no próprio protótipo.
* **Resiliência embarcada:** otimização de buffers TLS/BearSSL (`setBufferSizes(1024, 512)`) economizando ~20 KB de RAM Heap, sincronização de relógio via **NTP** com guarda temporal antes do envio e fila de recuperação offline.

---

## Prévia do Ecossistema (App Conectado em Tempo Real)

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/01-inicio-dashboard.png" width="180" alt="Dashboard HomeWise" /><br /><sub><b>Dashboard em Tempo Real</b></sub></td>
    <td align="center"><img src="docs/screenshots/02-agua-monitoramento.png" width="180" alt="Monitoramento de Água" /><br /><sub><b>Consumo de Água</b></sub></td>
    <td align="center"><img src="docs/screenshots/03-energia-monitoramento.png" width="180" alt="Monitoramento de Energia" /><br /><sub><b>Consumo de Energia</b></sub></td>
    <td align="center"><img src="docs/screenshots/04-alertas-diagnostico.png" width="180" alt="Alertas e Diagnóstico" /><br /><sub><b>Alertas & Anomalias</b></sub></td>
    <td align="center"><img src="docs/screenshots/10-escanear-qrcode.png" width="180" alt="Pareamento via QR Code" /><br /><sub><b>Pareamento QR Code</b></sub></td>
  </tr>
</table>

---

## Rotas da API REST (`api/`)

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Verifica status da API e do modo de conexão ao Firestore (`admin` ou `rest`). |
| `POST` | `/api/dados` | Valida e persiste uma leitura enviada pela Central ESP8266. |
| `GET` | `/api/dashboard?dispositivo_id=...` | Retorna a última leitura e histórico recente (até 30 registros). |
| `GET` | `/api/historico?dispositivo_id=...&limite=100` | Consulta histórico de telemetria (até 500 registros). |

Documentação detalhada de setup e contratos em [`api/README.md`](api/README.md).

---

## Como Executar

### 1. API Back-end (Node.js + Express)
```bash
cd api
cp .env.example .env
# Preencha FIREBASE_SERVICE_ACCOUNT_KEY (ou serviceAccountKey.json) ou FIREBASE_API_KEY
npm install
npm run check
npm start
```

### 2. Firmware ESP8266 (PlatformIO)
1. Copie `include/credenciais.h.example` para `include/credenciais.h` *(arquivo ignorado pelo Git)* e informe `WIFI_SSID`, `WIFI_PASSWORD` e `FIREBASE_API_KEY`.
2. Abra a pasta raiz no **VS Code** com a extensão **PlatformIO IDE**.
3. Execute **Build** e **Upload** para a placa configurada em `platformio.ini` e acompanhe o **Monitor Serial** em `115200 baud`.

### Ligações de Baixa Tensão (Bancada)

| Módulo | Pinos no ESP8266 (NodeMCU V3 / WeMos D1) | Observação |
| :--- | :--- | :--- |
| **OLED SSD1306** | `SDA → GPIO4 (D2)`, `SCL → GPIO5 (D1)`, `VCC → 3V3` | Endereço I2C `0x3C` |
| **YF-S201 (Água)** | `Sinal → GPIO14 (D5)`, `VCC → 5V` | Usar divisor resistivo `5V → 3,3V` no pino de sinal |
| **PZEM-004T v3** | `TX → GPIO12 (D6)`, `RX → GPIO13 (D7)`, `5V → 5V` | Rede AC `127/220V` exige isolamento e supervisão elétrica |

---

## Estrutura de Pastas

```text
HomeWise/
├── api/                 # API REST em Node.js + Express 5 + schema SQL (MySQL)
├── docs/screenshots/    # Capturas de tela do ecossistema
├── include/             # Configurações de pinagem, calibração e template de credenciais
├── src/                 # Código-fonte C++ do firmware ESP8266 (sensores, OLED, HTTPS/NTP)
├── firestore.rules      # Regras de segurança Cloud Firestore (RBAC, multitenancy e LGPD)
└── platformio.ini       # Configuração de build e dependências embarcadas
```

---

## Autores

Projeto desenvolvido em equipe no Curso Técnico em Desenvolvimento de Sistemas (**SENAI Suzano – SP, 2026**):

* **Rafael de Aquino Souza** — [GitHub](https://github.com/fafabot) · [LinkedIn](https://www.linkedin.com/in/rafael-aquino-souza-fabot/)
* **Ayran Cruz Alves**
* **Gabriel Ambires Teodoro de Oliveira**
* **Luiz Roberto Gonçalves de Oliveira Junior**
* **Matheus Luiz Guimarães Barros**
