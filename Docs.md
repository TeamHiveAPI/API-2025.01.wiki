# 📑 Documentação do Sistema de Estação Meteorológica

## 📌 Índice

1. [Guia de Instalação](#guia-de-instalação)
   - [Sobre o Projeto](#sobre-o-projeto)
   - [Pré-requisitos](#pré-requisitos)
   - [Instalação do Backend](#instalação-do-backend)
     - [Clonar Repositório](#1-clonar-o-repositorio-backend)
     - [Ambiente Virtual](#2-configurar-ambiente-virtual)
     - [Dependências](#3-instalar-dependências)
     - [Banco de Dados](#4-configurar-o-banco-de-dados)
     - [Variáveis de Ambiente](#5-variaveis-de-ambiente)
     - [Execução](#6-rodar-o-backend)
   - [Instalação do Frontend](#instalação-do-frontend)
     - [Clonar Repositório](#1-clonar-o-repositorio-frontend)
     - [Dependências](#2-instalar-dependências-1)
     - [Execução](#3-rodar-o-frontend)
   - [Observações](#observações)

2. [Arquitetura](#arquitetura)
   - [Visão Geral](#visão-geral)
   - [Fluxo de Dados](#fluxo-de-dados)
   - [Diagrama de Arquitetura](#diagrama-de-arquitetura-ascii)
   - [Componentes](#descrição-dos-componentes)
   - [Segurança](#segurança)

3. [Rotas do Backend](#rotas-do-backend)
   - [Endpoints](#2️⃣-endpoints-principais)
     - [Estaçōes Meteorológicas](#21-estaçōes-meteorológicas)
     - [Parâmetros/Sensores](#22-parâmetrossensores)
     - [Medições](#23-medições)
     - [Sistema de Alertas](#24-sistema-de-alertas)
     - [Autenticação](#25-autenticação)
   - [Modelos de Dados](#modelos-completos)
   - [Exemplos Práticos](#5️⃣-exemplos-práticos)

4. [Guia de testes de integração] (# Plano de Testes de Integração DevOps com Continuous Delivery)

---

## Guia de Instalação

Este guia reúne os passos para instalar e rodar **tanto o backend quanto o frontend** do projeto Estação Meteorológica da equipe **TeamHiveAPI**.

---

## 📋 Sobre o Projeto

O projeto é composto por dois módulos principais:

- **Backend:** API RESTful desenvolvida em Python (FastAPI) para gerenciar dados meteorológicos, usuários, alertas e integrações.
- **Frontend:** Interface web desenvolvida em JavaScript (Vite + Chart.js) para visualização dos dados meteorológicos.

---

## ✅ Pré-requisitos

Antes de começar, instale:

- [Git](https://git-scm.com/downloads)
- [Node.js 18+](https://nodejs.org/) (para o frontend)
- [Python 3.8+](https://www.python.org/downloads/) (para o backend)
- [PostgreSQL 15+](https://www.postgresql.org/download/) (para o backend)
- [DBeaver](https://dbeaver.io/download/) ou [pgAdmin](https://www.pgadmin.org/download/) (opcional, para gerenciar o banco)
- [VS Code](https://code.visualstudio.com/) (opcional)

---

## 🚀 Instalação do Backend

### 1. Clonar o Repositorio Backend

```bash
cd Desktop
git clone https://github.com/TeamHiveAPI/API-2025.01-BACK.git
cd API-2025.01-BACK
```

### 2. Configurar Ambiente Virtual

```bash
python -m venv venv
# Ative o ambiente virtual:
# No Windows:
venv\Scripts\activate
# No Linux/Mac:
source venv/bin/activate
```

### 3. Instalar Dependências

```bash
pip install -r requirements.txt
# Se não houver requirements.txt:
pip install fastapi uvicorn sqlalchemy psycopg2-binary
```

### 4. Configurar o Banco de Dados

- Crie um banco chamado `api` no PostgreSQL.
- Atualize a string de conexão no arquivo `database.py`:
  ```python
  DATABASE_URL = "postgresql://postgres:1234@localhost:5432/api"
  ```
  *(Ajuste usuário, senha, host e porta conforme sua configuração.)*

### 5. Variaveis de Ambiente

```bash
cp .env.sample .env
# Edite o arquivo .env conforme necessário.
```

### 6. Rodar o Backend

```bash
uvicorn main:app --reload
# Acesse: http://127.0.0.1:8000
```

---

## 🚀 Instalação do Frontend

### 1. Clonar o Repositorio Frontend

```bash
cd Desktop
git clone https://github.com/TeamHiveAPI/API-2025.01-FRONT.git
cd API-2025.01-FRONT
```

### 2. Instalar Dependências

```bash
npm install
```

### 3. Rodar o Frontend

```bash
npm run dev
# Acesse: http://localhost:5173
```

---

## 🛠️ Observações

- Certifique-se de que o backend esteja rodando antes de acessar o frontend.
- Ajuste URLs de API no frontend se necessário.
- Consulte os guias específicos de backend e frontend para detalhes avançados.

---


## Arquitetura

### arquitetura/arquitetura_sistema.md
# 🏗️ Arquitetura do Sistema - Estação Meteorológica

Este documento descreve a arquitetura do sistema, detalhando os principais componentes, fluxos de dados e integrações.

---

## 📊 Visão Geral

O sistema é composto por quatro grandes blocos:

1. **Estação Meteorológica (Dispositivo Físico/ESP32)**
2. **Broker MQTT (Mosquitto)**
3. **Banco de Dados Temporário (MongoDB)**
4. **Banco de Dados Principal (PostgreSQL)**
5. **Backend (API FastAPI)**
6. **Frontend (React)**

---

## 🔄 Fluxo de Dados

1. **Coleta de Dados:**
   A estação meteorológica (ESP32) coleta dados dos sensores (temperatura, umidade, luminosidade, chuva).

2. **Envio via MQTT:**
   O ESP32 publica os dados coletados em tópicos MQTT para o broker.

3. **Armazenamento Temporário (MongoDB):**
   Um serviço (Subscriber) consome os dados do broker MQTT e armazena temporariamente no MongoDB.

4. **Migração para PostgreSQL:**
   Outro serviço (mongo_to_postgres) consome os dados do MongoDB (também via MQTT) e os insere no banco de dados relacional PostgreSQL, que é o banco principal do sistema.

5. **Disponibilização via API:**
   O backend (FastAPI) expõe endpoints HTTP para consulta, cadastro e gerenciamento dos dados armazenados no PostgreSQL.

6. **Consumo pelo Frontend:**
   O frontend (React) consome a API via HTTP para exibir dashboards, gráficos e informações ao usuário.

---

## 📐 Diagrama de Arquitetura

```plaintext
+------------------------------------------+
| Estação Meteorológica: Dispositivo Físico|
| ESP32 + Sensores                         |
+------------------------------------------+
                     |
                     | MQTT
                     v
           +-----------------------+
           |   Broker MQTT         |
           |     (Mosquitto)       |
           +-----------------------+
                     |
                     | MQTT
                     v
           +-----------------------+
           |   Service (Python)    |
           |   Subscriber MQTT     |
           +-----------------------+
                     |
                     v
           +------------------------------+
           | Banco de Dados Temporário    |
           |         MongoDB              |
           +------------------------------+
                     |
                     | Serviço de Conversão:
                     | mongo-to-postgres
                     v
           +------------------------------+
           | Banco de Dados Principal     |
           |         PostgreSQL           |
           +------------------------------+
                     |
                     | HTTPS
                     v
           +------------------------------+
           | Backend (FastAPI)            |
           +------------------------------+
                     |
                     | HTTPS
                     v
           +------------------------------+
           | Frontend (React) |
           +------------------------------+

```
---

## 📝 Descrição dos Componentes

- **Estação Meteorológica (ESP32):**
  - Coleta dados dos sensores físicos.
  - Envia os dados via protocolo MQTT para o broker.

- **Broker MQTT (Mosquitto):**
  - Responsável por receber e distribuir mensagens entre dispositivos e serviços.
  - Atua como intermediário entre a estação e os serviços de backend.
  - Utiliza o software Mosquitto como broker MQTT.

- **MongoDB:**
  - Armazena temporariamente os dados recebidos via MQTT.
  - Facilita o desacoplamento e a persistência inicial dos dados.

- **Worker (MQTT → PostgreSQL):**
  - Serviço responsável por consumir dados do MongoDB (via MQTT ou polling).
  - Realiza transformações/validações e insere os dados no PostgreSQL.

- **PostgreSQL:**
  - Banco de dados relacional principal do sistema.
  - Armazena dados normalizados e prontos para consulta via API.

- **Backend (FastAPI):**
  - Expõe endpoints HTTP RESTful para CRUD de estações, sensores, medições, alertas e usuários.
  - Realiza autenticação, autorização e regras de negócio.

- **Frontend (React):**
  - Interface web para visualização dos dados meteorológicos.
  - Consome a API do backend para exibir dashboards, gráficos e relatórios.

---

## 🔒 Segurança

- **Autenticação:** JWT nos endpoints protegidos da API.
- **Controle de acesso:** Níveis de usuário (admin, usuário comum).


## 🗂️ Resumo Visual Simplificado

```plaintext
[ESP32] --MQTT--> [Broker MQTT] --(persistência)--> [MongoDB] --(worker)--> [PostgreSQL] <--HTTP--> [Backend FastAPI] <--HTTP--> [Frontend]
```

---


## Rotas do Backend

# 🌦️ API Estação Meteorológica

**Última atualização:** 18/06/2025

---

## 1️⃣ Visão Geral

API RESTful para gerenciamento de estações meteorológicas com:

- Cadastro de estações e sensores
- Armazenamento de medidas meteorológicas
- Sistema de alertas configuráveis
- Gerenciamento de usuários com autenticação JWT

---

## 2️⃣ Endpoints Principais

### 2.1 Estaçōes Meteorológicas

- **[GET]** `/estacoes/`  
  Lista todas as estações (**200**)

- **[POST]** `/estacoes/`  
  Cria nova estação (**201**)  
  **Body:**
  ```json
  {
    "nome": "string*",
    "latitude": "number*",
    "longitude": "number*"
    // ...
  }
  ```

- **[GET]** `/estacoes/{id}`  
  Detalhes da estação (**200/404**)

- **[PUT]** `/estacoes/{id}`  
  Atualiza estação (**200/404**)

- **[DELETE]** `/estacoes/{id}`  
  Remove estação (**204/404**)

**Modelo Completo:**
```json
{
  "id": 0,
  "uid": "string",
  "nome": "string",
  "cep": "string",
  "coordenadas": {
    "latitude": 0.0,
    "longitude": 0.0
  },
  "status": "ativa|inativa",
  "sensores": [
    {
      "id": 0,
      "nome": "string",
      "tipo": "string"
    }
  ]
}
```

---

### 2.2 Parâmetros/Sensores

- **[GET]** `/parametros/`  
  Lista parâmetros (**200**)

- **[POST]** `/parametros/`  
  Cria parâmetro (**201**)

- **[GET]** `/parametros/{id}`  
  Detalhes do parâmetro (**200/404**)

**Modelo Completo:**
```json
{
  "nome": "string*",
  "unidade": "string*",
  "escala": {
    "min": 0.0,
    "max": 100.0
  },
  "tipo_parametro_id": 0
}
```

---

### 2.3 Medições

- **[GET]** `/medidas/`  
  Lista medições (**200**)

- **[POST]** `/medidas/`  
  Registra medição (**201**)

- **[POST]** `/medidas/lote`  
  Registro em lote (**201**)

**Modelo Completo:**
```json
{
  "estacao_id": 0,
  "parametro_id": 0,
  "valor": 0.0,
  "data_hora": "datetime"
}
```

---

### 2.4 Sistema de Alertas

- **[GET]** `/alertas/`  
  Alertas ativos (**200**)

- **[GET]** `/alertas/passados`  
  Histórico (**200**)

- **[POST]** `/alertas-definidos/`  
  Configura alerta (**201**)

**Modelo de Alerta Definido:**
```json
{
  "parametro_id": 0,
  "condicao": "string",
  "valor_referencia": 0.0,
  "mensagem": "string"
}
```

---

### 2.5 Autenticação

- **[POST]** `/auth/login`  
  Autenticação (**200/401**)  
  **Body:**
  ```json
  {
    "username": "string*",
    "password": "string*"
  }
  ```
  **Resposta:**
  ```json
  {
    "access_token": "jwt_token",
    "user": {
      "id": 0,
      "nome": "string",
      "nivel_acesso": "string"
    }
  }
  ```

---

## 3️⃣ Segurança

- **Autenticação:** JWT Bearer Token
- **Header obrigatório:**  
  `Authorization: Bearer <token>`
- **Níveis de acesso:**
  - Admin (CRUD completo)
  - Comum (Visualização dos dashboards)



---

## 4️⃣ Códigos de Resposta

- **200** - OK (Sucesso)
- **201** - Created (Recurso criado)
- **204** - No Content (Exclusão)
- **400** - Bad Request (Dados inválidos)
- **401** - Unauthorized (Autenticação)
- **404** - Not Found (Recurso não existe)
- **422** - Unprocessable Entity (Validação)
- **500** - Server Error (Erro interno)

---

## 5️⃣ Exemplos Práticos

### 5.1 Registrar Medição

**POST** `/medidas/`  
**Headers:** `{ "Authorization": "Bearer {token}" }`  
**Body:**
```json
{
  "estacao_id": 1,
  "parametro_id": 3,
  "valor": 25.4,
  "data_hora": "2023-05-14T14:30:00Z"
}
```

### 5.2 Configurar Alerta

**POST** `/alertas-definidos/`  
**Body:**
```json
{
  "parametro_id": 3,
  "condicao": ">",
  "valor_referencia": 30.0,
  "mensagem": "Temperatura acima do limite"
}
```

---

## 6️⃣ Dashboard

- **[GET]** `/dashboard/contagem-entidades`  
  **Resposta:**
  ```json
  {
    "estacoes_ativas": 0,
    "alertas_ativos": 0,
    "medidas_hoje": 0
  }
  ```

---


### Plano de Testes de Integração DevOps com Continuous Delivery

### 1. Contexto do Projeto

Backend: FastAPI com PostgreSQL

Frontend: React TypeScript

Testes unitários: pytest (backend), Jest (frontend)

CI/CD: GitHub Actions com deploy automático

Branching: Gitflow (develop -> main)

Entregas: 3 ciclos de 20 dias cada

Responsável: Dev Tester

### 2. Visão da Pirâmide de Testes

        🔺 Testes E2E (Selenium, Playwright)
       🔹 Testes de Integração (pytest, httpx, banco real)
      🔸 Testes Unitários (pytest, Jest)

   

Unitários: garantem lógica isolada.

Integração: garantem comunicação entre módulos.

E2E: garantem fluxos completos do ponto de vista do usuário.

Referência: Martin Fowler - Continuous Delivery & Test Pyramid.

### 3. Objetivos dos Testes de Integração

Validar comunicação Backend ↔ Banco

Validar comunicação Frontend ↔ Backend

Validar consistência de dados reais

Garantir que os módulos interajam corretamente

Bloquear merge caso falhem no pipeline

### 4. Como os Testes de Integração se encaixam no DevOps

Rodam após os testes unitários.

Executados sempre no merge para develop.

Dev Tester supervisiona execução no pipeline.

Corrigir falhas antes de prosseguir para main.

### 5. Práticas de Continuous Delivery

Testes sempre rodando automaticamente no CI.

Feedback rápido para os devs.

Pipeline bloqueia deploy em caso de falha.

Ambientes isolados para execução dos testes.

Minimizar uso de skips (apenas quando controlados).

### 6. Checklists

### Checklist de Execução

- [x] Banco PostgreSQL disponível via Docker
- [x] Variáveis de ambiente carregadas (pytest dotenv)
- [x] API FastAPI levantada para testes
- [x] Dados de teste carregados via fixtures
- [x] CI disparado via GitHub Actions

### Checklist de Qualidade

- [x] Testes cobrem todos endpoints CRUD principais
- [x] Cobertura mínima 80%
- [x] Falhas identificam feature e causa
- [x] Sem uso de `skip` sem justificativa
- [x] Documentação de novos testes integrada



### 7. Exemplo de Casos de Teste de Integração

US01 - Criar Estação Meteorológica

Inserção de todos os campos obrigatórios

Validação de campos vazios (nome, CEP, lat, long)

Registro aparece na listagem após criação

US22 - Dashboard em Tempo Real

Mock de recebimento de dados recentes

Verificação de atualização a cada 5 minutos

Confirma exibição de gráficos e tabelas

US36 - Login Admin

Testa login válido

Testa login inválido

Testa sessão criada no frontend

