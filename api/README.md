# API HomeWise (Node.js + Express + Cloud Firestore)

API RESTful responsável por validar, normalizar e persistir as leituras de consumo de água e energia enviadas pela Central **ESP8266**, além de fornecer endpoints de consulta para dashboard e histórico.

---

## Arquitetura de Persistência

* **Cloud Firestore (padrão em execução):** suporta autenticação via **Firebase Admin SDK** (`FIREBASE_SERVICE_ACCOUNT_KEY` ou arquivo local `serviceAccountKey.json`, ignorado pelo Git) com fallback automático para a **Firestore REST API** usando `FIREBASE_API_KEY` definida no `.env`.
* **MySQL (esquema relacional complementar):** o arquivo [`sql/schema.sql`](sql/schema.sql) mantém a modelagem relacional da tabela `leituras` com índice composto `(dispositivo_id, criado_em)` para cenários de persistência SQL local.

---

## Configuração Rápida

1. Copie o modelo de variáveis de ambiente:
```bash
cp .env.example .env
```

2. Edite o arquivo `.env` *(nunca versionar credenciais reais)*:
```env
PORT=3000
DEVICE_ID=central_homewise_01
CORS_ORIGIN=*
FIREBASE_PROJECT_ID=homewise-65bb1

# Opcao 1 (recomendada): Firebase Admin SDK
# FIREBASE_SERVICE_ACCOUNT_KEY='{"type":"service_account",...}'

# Opcao 2 (fallback REST): Web API Key do projeto Firebase
FIREBASE_API_KEY=SUA_FIREBASE_API_KEY_AQUI
```

3. Instale as dependências, valide a sintaxe e inicie o servidor:
```bash
npm install
npm run check
npm start
```

A API escuta na porta configurada em `PORT` (`3000` por padrão) em `0.0.0.0`, aceitando conexões da Central ESP8266 na mesma rede local.

---

## Endpoints

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Verifica se a API está online e se as credenciais do Firebase estão configuradas. |
| `POST` | `/api/dados` | Valida limites físicos/tipos e grava uma nova leitura na coleção `leituras`. |
| `GET` | `/api/dashboard?dispositivo_id=central_homewise_01` | Retorna a última leitura e até 30 registros recentes. |
| `GET` | `/api/historico?dispositivo_id=central_homewise_01&limite=100` | Retorna até 500 registros históricos. |

### Exemplo de payload (`POST /api/dados`)

```json
{
  "dispositivo_id": "central_homewise_01",
  "consumo_agua_litros": 12.5,
  "vazao_l_min": 1.7,
  "potencia_w": 350,
  "energia_kwh": 0.82,
  "tensao_v": 127.4
}
```

### Validações aplicadas no Back-end
* Limite de payload JSON em `32kb` e tratamento padronizado de JSON malformado (`HTTP 400`).
* Verificação de faixas físicas válidas (ex.: tensão `0–300 V`, vazão `0–10.000 L/min`, potência `0–100.000 W`, valores não negativos e tamanho máximo de `dispositivo_id`).
* Compatibilidade com aliases curtos (`agua`, `vazao`, `energia`, `potencia`, `tensao`) para testes rápidos.
