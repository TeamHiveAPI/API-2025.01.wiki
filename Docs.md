# 📚 Documentação - Estrutura

> **Atenção:** Consulte o [Fluxo de Documentação](#fluxo-de-documentacao) para entender o processo, responsabilidades e links oficiais dos documentos.

---

## 📑 Índice

- [Fluxo de Documentação](#fluxo-de-documentacao)
- [Arquitetura](#arquitetura)
- [Backend](#backend)
- [DevOps](#devops)
- [Frontend](#frontend)
- [Geral](#geral)
- [Templates](#templates)

---

## Fluxo de Documentação

# 📚 Fluxo de Documentação Profissional

Este documento define o fluxo, organização e responsabilidades para a documentação do projeto, visando clareza, rastreabilidade e facilidade de manutenção.

---

## 🗂️ Estrutura Geral

A documentação está organizada em três grandes grupos:

### 1. 📋 Documentos de Processo

> **Foco:** Como o time trabalha, padrões, versionamento e governança da documentação.

- **Changelog de Documentação:** [changelog.md](devops-changelog)
- **Changelogs Técnicos (possíveis links):** 
  - Backend: [changelog_backend.md](https://github.com/TeamHiveAPI/API-2025.01-BACK/tree/develop/changelog_backend.md)
  - Frontend: [changelog_frontend.md](https://github.com/TeamHiveAPI/API-2025.01-FRONT/tree/develop/changelog_frontend.md)
- **Fluxo de Documentação:** [fluxo_documentacao.md](devops-fluxo_documentacao)
- **Templates:** [templates](templates-template_arquitetura) (consulte os templates de instalação, changelog, rotas backend, etc.)
- **Requisitos Funcionais:** [Lista de funcionalidades obrigatórias do sistema](https://github.com/TeamHiveAPI/API-2025.01/wiki/Rastreabilidade-de-Requisitos#requisitos-funcionais)
- **Requisitos Não Funcionais:** [Restrições e qualidades do sistema](https://github.com/TeamHiveAPI/API-2025.01/wiki/Rastreabilidade-de-Requisitos#requisitos-n%C3%A3o-funcionais)
- **Backlog da Sprint:** [Planejamento e acompanhamento das tarefas da sprint](https://github.com/TeamHiveAPI/API-2025.01/wiki/Rastreabilidade-de-Requisitos#sprint-backlog)
- **Política de Versionamento:** [Critérios para atualização de versões e controle de mudanças](https://github.com/TeamHiveAPI/API-2025.01/wiki/Controle-de-Vers%C3%A3o-e-Padr%C3%A3o-de-Branch#controle-de-vers%C3%A3o)

---

### 2. 🏗️ Documentos de Projeto

> **Foco:** Como o sistema é planejado e desenvolvido.

- **Guia de Instalação Backend:** [guia_instalacao_backend.md](backend-guia_instalação-backend)
- **Guia de Instalação Frontend:** [guia_instalacao_frontend.md](frontend-guia_instalacao_frontend)
- **Guia de Instalação Geral:** [guia_instalacao_geral.md](geral-guia_instalacao_geral)
- **Backlog do Produto:** [Lista priorizada de funcionalidades e requisitos do produto](https://github.com/TeamHiveAPI/API-2025.01/wiki/Rastreabilidade-de-Requisitos#product-backlog)
- **Documentação de Rotas Backend:** [rotas_backend.md](backend-rotas_backend)
- **Documentação de Arquitetura:** [arquitetura_sistema.md](arquitetura-arquitetura)

---

### 3. 📦 Documentos de Produto

> **Foco:** O que o sistema entrega ao usuário final.

- **Manual do Usuário:** [Possível link para download do manual](manual_usuario.pdf) (`manual_usuario.pdf`)

---

## 🔄 Fluxo de Atualização

1. **Criação/Alteração:** Sempre que houver mudança relevante, crie ou atualize o documento correspondente.
2. **Padronização:** Utilize os templates disponíveis para garantir uniformidade.
3. **Revisão:** Submeta a alteração para revisão de outro membro do time (preferencialmente).
4. **Registro:** Atualize o changelog de documentação detalhando a alteração. Atualize também os changelogs técnicos conforme necessário.
5. **Publicação:** Após revisão, publique a versão final na pasta correta.
6. **Comunicação:** Informe o time sobre mudanças relevantes.

---

## 📝 Boas Práticas

- **Clareza e Objetividade:** Seja direto, evite jargões desnecessários.
- **Atualização Contínua:** Mantenha os documentos sempre atualizados.
- **Controle de Versão:** Sempre registre mudanças no changelog de documentação e nos changelogs técnicos.
- **Separação de Contextos:** Mantenha claro o que é processo, projeto e produto.

---

## 📌 Observações Finais

- Revise periodicamente a estrutura e os templates para garantir aderência às necessidades do time e do projeto.
- Adapte o fluxo conforme o crescimento do projeto ou exigências do professor/cliente.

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

## Backend

### backend/guia_instalacao_backend.md
# 🌦️ API-2025.01-BACK - Weather Station API

![Python](https://img.shields.io/badge/Python-3.8%2B-blue) ![FastAPI](https://img.shields.io/badge/FastAPI-0.68%2B-green) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-blue) ![GitHub](https://img.shields.io/badge/GitHub-Repository-lightgrey)

Bem-vindo ao backend da **Weather Station API**! Este projeto foi desenvolvido pela equipe **TeamHiveAPI** para gerenciar dados de estações meteorológicas, incluindo informações de estações, parâmetros, medidas, alertas e usuários. Utilizamos o framework **FastAPI** para criar uma API RESTful eficiente e o **PostgreSQL** como banco de dados relacional.

---

## 📋 Sobre o Projeto

Este é o backend da API para o projeto de estações meteorológicas do curso **2025.01**. Ele foi projetado para:

- Armazenar e gerenciar dados de estações meteorológicas.
- Monitorar parâmetros como temperatura, umidade, etc.
- Gerenciar alertas baseados em condições definidas.
- Oferecer autenticação e gerenciamento de usuários.

### **Funcionalidades**
- **Estações Meteorológicas**: Cadastro e gerenciamento de estações com informações como localização, status e data de instalação.
- **Parâmetros**: Registro de parâmetros de medição com unidades e fatores de conversão.
- **Medidas**: Armazenamento de medições realizadas pelas estações.
- **Alertas**: Definição e monitoramento de alertas com base em condições específicas.
- **Usuários**: Gerenciamento de usuários com níveis de acesso.

---

## 🚀 Como Começar

Siga os passos abaixo para clonar, configurar e rodar o projeto na sua máquina.

### **Pré-requisitos**
Antes de começar, você precisará instalar as seguintes ferramentas:

- [Git](https://git-scm.com/downloads) (para clonar o repositório)
- [Python 3.8+](https://www.python.org/downloads/) (para executar o backend)
- [PostgreSQL 15+](https://www.postgresql.org/download/) (para o banco de dados)
- [DBeaver](https://dbeaver.io/download/) ou [pgAdmin](https://www.pgadmin.org/download/) (opcional, para gerenciar o banco)
- [VS Code](https://code.visualstudio.com/) (opcional, para editar o código)

---

### **Passo 1: Clonar o Repositório**

1. Abra o terminal (PowerShell ou CMD no Windows).
2. Navegue até o diretório onde deseja salvar o projeto:
   ```bash
   cd Desktop
   ```
3. Clone o repositório:
  ```bash
  git clone https://github.com/TeamHiveAPI/API-2025.01-BACK.git
  ```
4. Entre na pasta do projeto:
  ```bash
  cd API-2025.01-BACK
  ```
Passo 2: Configurar o Ambiente Virtual
Crie um ambiente virtual para isolar as dependências:
  ```bash
  python -m venv venv
  ```
Ative o ambiente virtual:
No Windows:
  ```bash
  venv\Scripts\activate
  ```
No Linux/Mac:
  ```bash
  source venv/bin/activate
  ```
Passo 3: Instalar as Dependências
Instale as dependências listadas no arquivo requirements.txt:
  ```bash
  pip install -r requirements.txt
  ```
Nota: Se o arquivo requirements.txt não existir, instale as bibliotecas manualmente:
  ```bash
  pip install fastapi uvicorn sqlalchemy psycopg2-binary
  ```
Passo 4: Configurar o Banco de Dados
Crie o banco de dados no PostgreSQL:
Abra o DBeaver ou pgAdmin.
Conecte-se com o usuário e senha do PostgreSQL (ex.: usuário postgres, senha 1234).
Crie um banco chamado api:
No DBeaver: clique com o botão direito em "Databases" > "Create New Database" > nomeie como api.
No terminal do PostgreSQL:
```sql
CREATE DATABASE api;
```
Atualize a URL de conexão:
Abra o arquivo database.py e verifique a variável DATABASE_URL:
```python
DATABASE_URL = "postgresql://postgres:1234@localhost:5432/api"
```
Ajuste o usuário (postgres), senha (1234), host (localhost), porta (5432) e nome do banco (api) conforme sua configuração.

Passo 5: Rodar a Aplicação
Inicie o servidor FastAPI com Uvicorn:
```bash
uvicorn main:app --reload
```
O parâmetro --reload faz o servidor reiniciar automaticamente ao alterar o código.
O servidor será iniciado em http://127.0.0.1:8000.

Passo 6: Aplicar Variáveis de Ambiente
Este projeto já contém um arquivo .env.sample com os exemplos de variáveis necessárias.

Copie esse arquivo para criar seu próprio .env:

```bash
cp .env.sample .env
```
# 🚀 Como Rodar o Código ESP32 (`esp32.ino`)

Este guia explica como configurar a IDE do Arduino, instalar bibliotecas, configurar o Mosquitto e rodar o código `esp32.ino` para o projeto de estação meteorológica.

---

## 1️⃣ Instalar a IDE do Arduino

- Baixe a IDE do Arduino (versão recomendada: **1.8.19**).

---

## 2️⃣ Instalar Bibliotecas Necessárias

1. Abra a IDE do Arduino.
2. Vá em **Sketch > Incluir Biblioteca > Gerenciar Bibliotecas...**
3. Procure e instale exatamente estas bibliotecas:
   - `DHT sensor library`
   - `PubSubClient`
   - `Adafruit Undefined Sensor` *(caso tenha problemas com o sensor)*
   - `WIFI` *(já vem incluída com o ESP32)*

---

## 3️⃣ Instalar a Placa do ESP32 na IDE do Arduino

1. Vá em **Arquivo > Preferências**.
2. No campo **URLs adicionais para Gerenciadores de Placas**, adicione:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
3. Abra **Ferramentas > Placa > Gerenciador de Placas...**
4. Procure por `esp32` e instale:
   - `esp32 by Espressif Systems`
   - `Arduino ESP32 Boards`

---

## 4️⃣ Configurar a Placa e Porta COM

1. Vá em **Ferramentas > Placa > ESP32 Arduino > ESP32 Dev Module** (exatamente esse nome).
2. Vá em **Ferramentas > Porta** e selecione a COM correta do seu ESP32 (geralmente COM3 ou COM4).

---

## 5️⃣ Configurar o Monitor Serial

1. Vá em **Ferramentas > Monitor serial**.
2. Ajuste a velocidade para **115200**.
   > *O monitor serial só funciona se o ESP32 estiver conectado e a porta COM correta selecionada.*

---

## 6️⃣ Instalar e Configurar o Mosquitto

1. Baixe e instale do site oficial:  
   [https://mosquitto.org/download/](https://mosquitto.org/download/)
2. Torne o Mosquitto acessível de outras máquinas (ESP32):
   - Vá até a pasta de instalação (geralmente `C:\Program Files\mosquitto`).
   - Edite ou crie o arquivo `mosquitto.config` e adicione ao final:
     ```
     # Permite conexões de qualquer IP
     listener 1883 0.0.0.0

     # Permite conexões anônimas (para testes)
     allow_anonymous true

     # Habilita logging
     log_dest file C:\Program Files\mosquitto\mosquitto.log
     log_type all
     ```
     > *Para editar na pasta do Mosquitto, abra o editor como administrador.*
3. Execute e teste o Mosquitto:
   - No terminal (como administrador):
     ```
     net stop mosquitto
     net start mosquitto
     ```
   - Em outro terminal (também como administrador):
     ```
     mosquitto -v
     ```
   - Para testar:
     ```
     mosquitto_sub -t "api-fatec/estacao/dados/" -h 127.0.0.1 -p 1883
     ```

---

## 7️⃣ Solução de Problemas: Erro "rc=-2" ao conectar com MQTT

1. Crie uma variável de ambiente `Path` com o caminho para o arquivo `mosquitto.exe`.
2. Verifique o firewall e crie regras de entrada para permitir conexões externas na porta **1883**.

---

## 8️⃣ Montar o Esquema Físico e Carregar o Código no ESP32

1. Pegue a placa fornecida pelo professor com o ESP32 e ligue o sensor no módulo 3 (pino 14).
   > *Atenção ao encaixar o GND do sensor com o GND da placa!*
2. Conecte o ESP32 ao computador e configure a porta COM conforme explicado.
3. Copie o código do arquivo `esp32.ino` para a IDE do Arduino:
   - Preencha o nome da sua rede Wi-Fi (SSID).
   - Preencha a senha da sua rede (password).
   - Edite o IP local da sua máquina para configurar corretamente o MQTT.
   - Para testes, altere o tempo de envio de `60000` (10 minutos) para `30000` (30 segundos).
4. Clique no botão de upload (seta para a direita) para compilar e enviar o código ao ESP32.
   > *IMPORTANTE: Feche o monitor serial antes de gravar o código no ESP32, senão a porta COM estará ocupada.*

---


### backend/rotas_backend.md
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

## DevOps

### devops/changelog.md
# 📄 Changelog de Documentação

Registro de alterações na estrutura e arquivos de documentação do projeto.

---

## [0.2.0] - 2025-05-20

### 📂 Estrutura
- Documentação realocada da pasta `/Docs` para a seção Wiki do repositório principal, aproveitando os recursos nativos do GitHub Wiki.

### 📝 Arquivos Criados
- `templates/template_manual.md` (template de manual do usuário em Markdown)

### 🛠️ Melhorias
- Organização aprimorada da documentação para melhor navegação e manutenção.
- Utilização das ferramentas mais adequadas do GitHub, como a Wiki, para centralizar e facilitar o acesso à documentação.

---

## [0.1.0] - 2025-05-19

### 📂 Estrutura
- Criada pasta `/Docs` para centralizar documentação.

### 📝 Arquivos Criados
- `backend/guia_instalacao_backend.md`
- `frontend/guia_instalacao_frontend.md`
- `geral/guia_instalacao_geral.md`
- `backend/rotas_backend.md`
- `templates/template_RotasBackend.md`
- `templates/template_instalacao.md`
- `templates/template_arquitetura.md`
- `arquitetura/arquitetura_sistema.md`

### 🛠️ Melhorias
- Padronização dos cabeçalhos em Markdown.
- Estruturação dos guias de instalação (backend, frontend, geral).
- Criação de templates reutilizáveis para instalação, rotas backend e arquitetura de sistema.


---

## [0.0.1] - 2025-05-18

### 📂 Estrutura
- Início do versionamento da documentação.

### 📝 Arquivos Criados
- Primeira estrutura de documentação criada.

---

## Frontend

### frontend/guia_instalacao_frontend.md
# 🌤️ API-2025.01-FRONT - Estação Meteorológica Frontend

![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-yellow) ![Node.js](https://img.shields.io/badge/Node.js-18%2B-green) ![Vite](https://img.shields.io/badge/Vite-Frontend-blue) ![Chart.js](https://img.shields.io/badge/Chart.js-4.x-orange)

Este é o frontend do projeto **API Estação Meteorológica** da equipe **TeamHiveAPI**, desenvolvido para visualizar dados meteorológicos consumindo a API do backend. A interface foi construída com foco em simplicidade, desempenho e visualização de dados.

---

## 🚀 Como Começar

Siga os passos abaixo para clonar, instalar e rodar o projeto em sua máquina local.

### ✅ Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- [Git](https://git-scm.com/downloads) - para clonar o repositório
- [Node.js 18+](https://nodejs.org/) - ambiente de execução JavaScript
- [VS Code](https://code.visualstudio.com/) (opcional, para edição de código)

---

### 📦 Tecnologias Utilizadas (Essenciais)

- **JavaScript ES6+**
- **Vite** (empacotador frontend)
- **Chart.js** (gráficos dinâmicos)

---

## 📁 Clonar o Repositório

1. Abra o terminal e navegue até o diretório desejado:
   ```bash
   cd Desktop
   ```

2. Clone o repositório:
   ```bash
   git clone https://github.com/TeamHiveAPI/API-2025.01-FRONT.git
   ```

3. Acesse a pasta do projeto:
   ```bash
   cd API-2025.01-FRONT
   ```

---

## 📥 Instalar as Dependências

Use o npm para instalar os pacotes necessários:

```bash
npm install
```

---

## ▶️ Rodar a Aplicação

Para iniciar o servidor de desenvolvimento:

```bash
npm run dev
```

A aplicação estará disponível em:
**http://localhost:5173**

---

## Geral

### geral/guia_instalacao_geral.md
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

### geral/manual_usuario.pdf
[Download do Manual do Usuário](manual_usuario.pdf)

---

## Templates

### templates/template_arquitetura.md
# 🏗️ Arquitetura do Sistema - [Nome do Projeto]

Descreva aqui a arquitetura do sistema, detalhando os principais componentes, fluxos de dados e integrações.

---

## 📊 Visão Geral

O sistema é composto por [n] grandes blocos:

1. **[Componente 1]** — Breve descrição.
2. **[Componente 2]** — Breve descrição.
3. **[Componente 3]** — Breve descrição.
4. *(Adicione/remova conforme necessário)*

---

## 🔄 Fluxo de Dados

1. **[Etapa 1]:**  
   Descreva o início do fluxo de dados.

2. **[Etapa 2]:**  
   Explique como os dados são transmitidos/processados.

3. **[Etapa 3]:**  
   Detalhe o armazenamento, transformação ou consumo dos dados.

4. *(Adicione/remova etapas conforme necessário)*

---

## 📐 Diagrama de Arquitetura (ASCII)

```plaintext
+-------------------+      [Protocolo]      +-------------+      +-----------------+
| [Componente 1]    |  ----------->         | [Componente 2]      | [Componente N]  |
+-------------------+                       +-------------+      +-----------------+
        |                                         |                     ^
        |                                         v                     |
        |                                 +-----------+                 |
        |                                 | [Outro]   |                 |
        |                                 +-----------+                 |
        |                                         |                     |
        |                                         v                     |
        |                                 +-----------+                 |
        |                                 | [Outro]   |                 |
        |                                 +-----------+                 |
        |                                         |                     |
        |                                         v                     |
        |                                 +-----------+                 |
        |                                 | [Outro]   |<----------------+
        |                                 +-----------+                 |
        |                                         ^                     |
        |                                         |                     |
        |                                 +-----------+                 |
        |                                 | [Backend] |-----------------+
        +-------------------------------> +-----------+
```

*(Adapte o diagrama conforme a arquitetura do seu sistema.)*

---

## 📝 Descrição dos Componentes

- **[Componente 1]:**
  - Função e responsabilidades.
  - Protocolos/tecnologias utilizadas.

- **[Componente 2]:**
  - Função e responsabilidades.
  - Protocolos/tecnologias utilizadas.

- **[Componente N]:**
  - Função e responsabilidades.
  - Protocolos/tecnologias utilizadas.

*(Adicione/remova conforme necessário)*

---

## 🔒 Segurança

- **Comunicação:** [Ex: HTTPS, MQTT, etc.]
- **Autenticação:** [Ex: JWT, OAuth2, etc.]
- **Controle de acesso:** [Ex: níveis de usuário, permissões, etc.]

---

## 🗂️ Resumo Visual Simplificado

```plaintext
[Componente 1] --[Protocolo]--> [Componente 2] --[Processo]--> [Componente 3] <--[API/HTTP]--> [Frontend/Outro]
```

---

## 📎 Observações

- [Inclua observações importantes, decisões de arquitetura, pontos de atenção, etc.]

---

### templates/template_changelog.md
# 📄 Changelog de Documentação (Template)

Registro de alterações na documentação do projeto, organizado por versão e data.

---

## [x.x.x] - AAAA-MM-DD

### 📂 Estrutura
- Criação, remoção ou reorganização de pastas e arquivos de documentação.

### 📝 Arquivos Criados
- Novos arquivos de guia, templates, exemplos, etc.

### 🛠️ Melhorias
- Padronização, ajustes de formatação, melhorias de clareza ou navegação.

### 🐞 Correções
- Correções de erros, typos, links quebrados ou informações desatualizadas.

---

## Como Usar

- **Estrutura:** Mudanças na organização dos arquivos e pastas de documentação.
- **Arquivos Criados:** Novos arquivos adicionados à documentação.
- **Melhorias:** Qualquer melhoria semântica, visual ou de navegação.
- **Correções:** Ajustes de erros, informações ou links.

---

### templates/template_instalacao.md
# 📦 Nome do Projeto

Breve descrição do projeto e seu propósito.

---

## ✅ Pré-requisitos

- [Git](https://git-scm.com/downloads)
- [Tecnologia 1] (ex: Node.js, Python, etc)
- [Tecnologia 2]
- [Editor de código] (opcional)

---

## 🚀 Como Instalar

### 1. Clonar o Repositório

```bash
git clone <URL-do-repositorio>
cd <nome-da-pasta>
```

### 2. Instalar Dependências

```bash
# Exemplo para Node.js
npm install

# Exemplo para Python
pip install -r requirements.txt
```

### 3. Configurar Variáveis de Ambiente

- Copie o arquivo de exemplo:
  ```bash
  cp .env.sample .env
  ```
- Edite o arquivo `.env` conforme necessário.

### 4. Configurar Banco de Dados (se aplicável)

- Crie o banco de dados conforme instruções do projeto.
- Atualize a string de conexão no arquivo de configuração.

### 5. Rodar a Aplicação

```bash
# Exemplo para Node.js
npm run dev

# Exemplo para Python
uvicorn main:app --reload
```

Acesse a aplicação em: `http://localhost:<porta>`

---

## 🛠️ Observações

- Adicione instruções específicas do projeto aqui.
- Consulte a documentação para detalhes avançados.

---

### templates/template_manual.md
# 📖 Manual do Usuário - [Nome do Sistema]

Bem-vindo ao manual do usuário do **[Nome do Sistema]**! Este guia tem como objetivo apresentar as principais funcionalidades, explicar o uso do sistema e ajudar na resolução de problemas comuns.

---

## 📑 Índice

1. [Introdução](#introdução)
2. [Acesso ao Sistema](#acesso-ao-sistema)
   - [Cadastro de Usuário](#cadastro-de-usuário)
   - [Login](#login)
3. [Funcionalidades Principais](#funcionalidades-principais)
   - [Funcionalidade 1](#funcionalidade-1)
   - [Funcionalidade 2](#funcionalidade-2)
   - [Funcionalidade 3](#funcionalidade-3)
   - *(Adicione/remova conforme necessário)*
4. [Imagens e Exemplos](#imagens-e-exemplos)
5. [Resolução de Problemas Comuns](#resolução-de-problemas-comuns)
6. [Contato e Suporte](#contato-e-suporte)

---

## Introdução

Descreva brevemente o objetivo do sistema, público-alvo e principais benefícios.

---

## Acesso ao Sistema

### Cadastro de Usuário

Explique como criar uma nova conta no sistema.

1. Acesse a tela de cadastro.
2. Preencha os campos obrigatórios (ex: nome, e-mail, senha).
3. Clique em **Cadastrar**.
4. Verifique seu e-mail para ativação (se aplicável).

*Exemplo de tela de cadastro:*

![Cadastro](CAMINHO/IMAGEM_CADASTRO.png)

---

### Login

Explique como acessar o sistema com uma conta existente.

1. Acesse a tela de login.
2. Informe seu e-mail e senha.
3. Clique em **Entrar**.

*Exemplo de tela de login:*

![Login](CAMINHO/IMAGEM_LOGIN.png)

---

## Funcionalidades Principais

### Funcionalidade 1

Descreva a funcionalidade, como acessar e utilizar.

*Exemplo de imagem:*

![Funcionalidade 1](CAMINHO/IMAGEM_FUNC1.png)

---

### Funcionalidade 2

Descreva a funcionalidade, como acessar e utilizar.

*Exemplo de imagem:*

![Funcionalidade 2](CAMINHO/IMAGEM_FUNC2.png)

---

### Funcionalidade 3

Descreva a funcionalidade, como acessar e utilizar.

*Exemplo de imagem:*

![Funcionalidade 3](CAMINHO/IMAGEM_FUNC3.png)

---

## Imagens e Exemplos

Inclua aqui capturas de tela, exemplos de uso e fluxos importantes para o usuário.

---

## Resolução de Problemas Comuns

| Problema                          | Possível Solução                                  |
|------------------------------------|---------------------------------------------------|
| Não consigo acessar minha conta    | Verifique e-mail/senha. Use "Esqueci minha senha".|
| Página não carrega                 | Verifique sua conexão com a internet.             |
| Erro ao cadastrar                  | Confira se todos os campos obrigatórios foram preenchidos corretamente. |
| Outros problemas                   | Consulte o suporte técnico.                       |

---

## Contato e Suporte

- E-mail: [suporte@seudominio.com](mailto:suporte@seudominio.com)
- Telefone: (xx) xxxx-xxxx
- [Link para FAQ ou Central de Ajuda](#)

---


### templates/template_RotasBackend.md
# 📚 API - Documentação de Rotas (Template)

**Versão:** x.x.x  
**Última atualização:** DD/MM/YYYY

---

## 1️⃣ Visão Geral

Descreva aqui o propósito da API, principais recursos e contexto de uso.

---

## 2️⃣ Endpoints Principais

### 2.1 [Nome do Recurso]

- **[GET]** `/recurso/`  
  Descrição da listagem (**200**)

- **[POST]** `/recurso/`  
  Descrição da criação (**201**)  
  **Body:**
  ```json
  {
    "campo1": "tipo*",
    "campo2": "tipo"
    // ...
  }
  ```

- **[GET]** `/recurso/{id}`  
  Descrição do detalhe (**200/404**)

- **[PUT]** `/recurso/{id}`  
  Descrição da atualização (**200/404**)

- **[DELETE]** `/recurso/{id}`  
  Descrição da exclusão (**204/404**)

**Modelo Completo:**
```json
{
  "id": 0,
  "campo1": "valor",
  "campo2": "valor"
  // ...
}
```

---

### 2.2 [Outro Recurso]

- **[GET]** `/outro-recurso/`  
  Descrição (**200**)
- **[POST]** `/outro-recurso/`  
  Descrição (**201**)
- **[GET]** `/outro-recurso/{id}`  
  Descrição (**200/404**)

**Modelo Completo:**
```json
{
  "campoA": "tipo*",
  "campoB": "tipo"
  // ...
}
```

---

## 3️⃣ Segurança

- **Autenticação:** [Tipo de autenticação, ex: JWT Bearer Token]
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

### 5.1 Exemplo de Requisição

**POST** `/recurso/`  
**Headers:** `{ "Authorization": "Bearer {token}" }`  
**Body:**
```json
{
  "campo1": "valor",
  "campo2": "valor"
}
```

---

## 6️⃣ Dashboard (Opcional)

- **[GET]** `/dashboard/algum-endpoint`  
  **Resposta:**
  ```json
  {
    "campoX": 0,
    "campoY": 0
  }
  ```

---

