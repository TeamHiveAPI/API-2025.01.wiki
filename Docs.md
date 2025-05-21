# 📑 Documentação do Sistema de Estação Meteorológica

## 📌 Índice

1. [Guia de Instalação Geral](#-guia-de-instalação-geral---api-estação-meteorológica)
   - [Sobre o Projeto](#-sobre-o-projeto)
   - [Pré-requisitos](#-pré-requisitos)
   - [Instalação do Backend](#-instalação-do-backend)
     - [Clonar Repositório](#1-clonar-o-repositório-backend)
     - [Ambiente Virtual](#2-configurar-ambiente-virtual)
     - [Dependências](#3-instalar-dependências)
     - [Banco de Dados](#4-configurar-o-banco-de-dados)
     - [Variáveis de Ambiente](#5-variáveis-de-ambiente)
     - [Execução](#6-rodar-o-backend)
   - [Instalação do Frontend](#-instalação-do-frontend)
     - [Clonar Repositório](#1-clonar-o-repositório-frontend)
     - [Dependências](#2-instalar-dependências)
     - [Execução](#3-rodar-o-frontend)
   - [Observações](#-observações)

2. [Arquitetura do Sistema](#-arquitetura-do-sistema)
   - [Visão Geral](#-visão-geral)
   - [Fluxo de Dados](#-fluxo-de-dados)
   - [Diagrama de Arquitetura](#-diagrama-de-arquitetura-ascii)
   - [Componentes](#-descrição-dos-componentes)
   - [Segurança](#-segurança)

3. [API Backend](#-api-estação-meteorológica)
   - [Endpoints](#-endpoints-principais)
     - [Estaçōes Meteorológicas](#21-estaçōes-meteorológicas)
     - [Parâmetros/Sensores](#22-parâmetrossensores)
     - [Medições](#23-medições)
     - [Sistema de Alertas](#24-sistema-de-alertas)
     - [Autenticação](#25-autenticação)
   - [Modelos de Dados](#modelos-completos)
   - [Exemplos Práticos](#-exemplos-práticos)

---


# 🌦️ Guia de Instalação Geral - API Estação Meteorológica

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

### 1. Clonar o Repositório Backend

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

### 5. Variáveis de Ambiente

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

### 1. Clonar o Repositório Frontend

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
6. **Frontend (Vite + Chart.js)**

---

## 🔄 Fluxo de Dados

1. **Coleta de Dados:**
   A estação meteorológica (ESP32) coleta dados dos sensores (temperatura, umidade, etc).

2. **Envio via MQTT:**
   O ESP32 publica os dados coletados em tópicos MQTT para o broker.

3. **Armazenamento Temporário (MongoDB):**
   Um serviço/worker consome os dados do broker MQTT e armazena temporariamente no MongoDB.

4. **Migração para PostgreSQL:**
   Outro serviço/worker consome os dados do MongoDB (também via MQTT) e os insere no banco de dados relacional PostgreSQL, que é o banco principal do sistema.

5. **Disponibilização via API:**
   O backend (FastAPI) expõe endpoints HTTP para consulta, cadastro e gerenciamento dos dados armazenados no PostgreSQL.

6. **Consumo pelo Frontend:**
   O frontend (Vite + Chart.js) consome a API via HTTP para exibir dashboards, gráficos e informações ao usuário.

---

## 📐 Diagrama de Arquitetura (ASCII)

```plaintext
+-------------------+      MQTT      +-------------+      |      +-----------------+
| Estação FÍSICA    |  ----------->  |  Broker     |      |      |   Frontend      |
| (ESP32 + sensores)|                |   MQTT      |      |      | (Vite + Chart.js)|
+-------------------+                +-------------+      |      +-----------------+
         |                                   |           |              ^
         |                                   v           |              |
         |                             +-----------+      |              |
         |                             |  MongoDB   |      |              |
         |                             +-----------+      |              |
         |                                   |           |              |
         |                                   v           |              |
         |                             +-----------+      |              |
         |                             |  Worker    |      |              |
         |                             | (MQTT->PG) |      |              |
         |                             +-----------+      |              |
         |                                   |           |              |
         |                                   v           |              |
         |                             +-----------+      |              |
         |                             | PostgreSQL |<-----+--------------+
         |                             +-----------+      |
         |                                   ^
         |                                   |
         |                             +-----------+
         |                             |  Backend  |
         +---------------------------->| (FastAPI) |
                                       +-----------+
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

- **Frontend (Vite + Chart.js):**
  - Interface web para visualização dos dados meteorológicos.
  - Consome a API do backend para exibir dashboards, gráficos e relatórios.

---

## 🔒 Segurança

- **Comunicação entre frontend e backend:** via HTTPS (recomendado).
- **Autenticação:** JWT nos endpoints protegidos da API.
- **Controle de acesso:** Níveis de usuário (admin, operador, leitura).


## 🗂️ Resumo Visual Simplificado

```plaintext
[ESP32] --MQTT--> [Broker MQTT] --(persistência)--> [MongoDB] --(worker)--> [PostgreSQL] <--HTTP--> [Backend FastAPI] <--HTTP--> [Frontend]
```

---


# Rotas do backend da api

# 🌦️ API Estação Meteorológica

**Versão:** 1.0.0
**Última atualização:** 19/05/2025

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
  - Operador (Leitura/Escrita)
  - Leitura (Apenas consulta)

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



