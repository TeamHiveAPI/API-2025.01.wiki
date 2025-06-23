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

4. [Guia de testes de integração](#Guia-de-testes-de-integração)

5. [Guia de Monitoramento](#Guia-de-Monitoramento)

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


## Guia de testes de integração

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

---
## Guia de Monitoramento
Este projeto configura um sistema de monitoramento utilizando o Prometheus e Grafana e regras de alertas específicas para garantir a saúde e o desempenho adequado da infraestrutura do servidor. As métricas monitoradas incluem CPU, carga do sistema, memória, swap e espaço em disco.

Visão Geral
O Prometheus é uma ferramenta de monitoramento e alerta open-source que coleta e armazena métricas em tempo real. Ele é amplamente utilizado para monitorar servidores, containers, e outras infraestruturas em tempo real. O Prometheus coleta dados de suas instâncias e, com base em regras configuradas, envia alertas para que os administradores de sistema possam agir proativamente.

Componentes principais do sistema:
Prometheus: Coleta e armazena as métricas.
Alertmanager: Gerencia os alertas e os envia para canais como e-mail, Slack ou outras plataformas.
Node Exporter: Exporta métricas de sistemas operacionais, como CPU, memória, disco e rede.
Grafana: gera dashboards com base nas metricas armazenadas pelo Prometheus
Como Funciona o Monitoramento
Instalação e Configuração:
Requisitos
Sistema operacional: Ubuntu 22.04 LTS
Privilégios: Acesso root ou um usuário com privilégios sudo
Conexão: Necessário acesso à internet
Passo 1: Instalar o Prometheus
Atualizar pacotes

sudo apt update -y
Criar o usuário Prometheus

sudo useradd --no-create-home --shell /bin/false prometheus
Criar diretórios de configuração e dados

sudo mkdir /etc/prometheus
sudo mkdir /var/lib/prometheus
sudo chown prometheus:prometheus /var/lib/prometheus
Baixar e extrair o Prometheus

cd /tmp
wget https://github.com/prometheus/prometheus/releases/download/v2.46.0/prometheus-2.46.0.linux-amd64.tar.gz
tar -xvf prometheus-2.46.0.linux-amd64.tar.gz
cd prometheus-2.46.0.linux-amd64    
Mover arquivos de configuração e binários

sudo mv console* /etc/prometheus
sudo mv prometheus.yml /etc/prometheus
sudo chown -R prometheus:prometheus /etc/prometheus
sudo mv prometheus /usr/local/bin/
Configurar o serviço Prometheus Crie o arquivo de serviço com:

sudo nano /etc/systemd/system/prometheus.service
Cole o seguinte conteúdo no arquivo:

```bash
[Unit]
Description=Prometheus
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
    --config.file /etc/prometheus/prometheus.yml \
    --storage.tsdb.path /var/lib/prometheus/ \
    --web.console.templates=/etc/prometheus/consoles \
    --web.console.libraries=/etc/prometheus/console_libraries

[Install]
WantedBy=multi-user.target
```
Salvar e ativar o serviço

sudo systemctl start prometheus
sudo systemctl enable prometheus
sudo systemctl status prometheus
acessar no seu navegador http://<ip_da_maquina>:9090

Passo 2: Instalar o Node Exporter
Baixar e extrair o Node Exporter

 cd /tmp
 wget https://github.com/prometheus/node_exporter/releases/download/v1.6.1/node_exporter-1.6.1.linux-amd64.tar.gz
 sudo tar xvfz node_exporter-*.*-amd64.tar.gz
 sudo mv node_exporter-*.*-amd64/node_exporter /usr/local/bin/
Criar o usuário Node Exporter

sudo useradd -rs /bin/false node_exporter    
Configurar o serviço Node Exporter Crie o arquivo com:

sudo nano /etc/systemd/system/node_exporter.service
Cole o seguinte conteúdo:

```bash
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```
Salvar e ativar o serviço

sudo systemctl daemon-reload
sudo systemctl start node_exporter
sudo systemctl enable node_exporter
sudo systemctl status node_exporter
Adicionar o Node Exporter no Prometheus Edite o arquivo de configuração do Prometheus:

sudo nano /etc/prometheus/prometheus.yml
    scrape_interval: 5s
    static_configs:
        - targets: ['<ip_da_maquina>:9100']
Reiniciar o Prometheus

sudo systemctl restart prometheus
Passo 2: Instalar Grafana
Adicionar o repositório Grafana

wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
sudo apt update
Instalar e ativar o Grafana

sudo apt install grafana -y
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
sudo systemctl status grafana-server
Acessar o Grafana

http://<ip_da_maquina>:3000
Usuário: admin Senha: admin

No Grafana, clique em Add Data Source e selecione Prometheus.

Insira a URL do Prometheus, por exemplo: http://<ip_da_maquina>:9090

Clique em Save & Test para validar.

Clique no ícone + no menu esquerdo e selecione Import.

Use o ID 14513 para importar um dashboard do Grafana.com.

Selecione o Prometheus como fonte de dados e clique em Import.

Agora seu Dashboard está rodando!.

Regras de Alerta:
Alertas de CPU: Disparam quando o uso da CPU ultrapassa o limite de 90% por um tempo contínuo.
Alertas de Carga do Sistema: Disparam quando a carga do sistema (número de processos que estão esperando para serem executados) atinge um nível insustentável.
Alertas de Memória: Disparam quando a utilização da memória atinge ou ultrapassa 90%.
Alertas de Swap: Disparam quando o uso de swap se torna excessivo, indicando que o sistema está ficando sem memória física.
Alertas de Espaço em Disco: Disparam quando o uso do disco atinge um limite crítico, o que pode levar a falhas no sistema.
Métricas Monitoradas
1. CPU
Métrica:
avg(rate(node_cpu_seconds_total{mode="user"}[1m])) * 100
Descrição: Monitora o tempo de CPU usado em modo "usuário", em relação ao tempo total de CPU disponível.
Thresholds:
Safe: avg(rate(node_cpu_seconds_total{mode="user"}[1m])) * 100 < 75
Warning: avg(rate(node_cpu_seconds_total{mode="user"}[1m])) * 100 >= 75 and < 90
Alert: avg(rate(node_cpu_seconds_total{mode="user"}[1m])) * 100 >= 90
2. Carga do Sistema
Métrica:
node_load1: Carga média do sistema nos últimos 1 minuto.
node_load5: Carga média do sistema nos últimos 5 minutos.
node_load15: Carga média do sistema nos últimos 15 minutos.
Thresholds:
Safe: node_load1 < 1 and node_load5 < 5 and node_load15 < 15
Warning: node_load1 >= 1 and node_load1 < 2
Alert: node_load1 >= 2 or node_load5 >= 10 or node_load15 >= 20
3. Memória
Métrica:
(node_memory_MemTotal_bytes - node_memory_MemFree_bytes) / node_memory_MemTotal_bytes * 100
Descrição: Mede a porcentagem de memória usada no sistema.
Thresholds:
Safe: < 75%
Warning: >= 75% and < 90%
Alert: >= 90%
4. Swap
Métrica:
(node_memory_SwapTotal_bytes - node_memory_SwapFree_bytes) / node_memory_SwapTotal_bytes * 100
Descrição: Mede a porcentagem de swap utilizada.
Thresholds:
Safe: < 25%
Warning: >= 25% and < 50%
Alert: >= 50%
5. Espaço em Disco (Root)
Métrica:
(node_filesystem_size_bytes{mountpoint="/"} - node_filesystem_free_bytes{mountpoint="/"}) / node_filesystem_size_bytes{mountpoint="/"} * 100
Descrição: Mede a porcentagem de uso do espaço em disco da partição root (/).
Thresholds:
Safe: < 75%
Warning: >= 75% and < 85%
Alert: >= 85%
Como Visualizar os Alertas no Prometheus
Acesse a interface web do Prometheus:

Abra o navegador e digite http://<ip_do_servidor>:9090.
Clique na aba "Alerts" para visualizar os alertas ativos.
Alertmanager:

Caso esteja configurado, o Alertmanager irá enviar notificações quando os alertas forem disparados.
Você pode configurá-lo para enviar mensagens via e-mail, Slack, ou outras plataformas de notificação.
Conclusão
A configuração de monitoramento com o Prometheus e as regras de alertas descritas são essenciais para garantir a saúde da infraestrutura de servidores. Monitorar o uso de CPU, memória, swap, carga do sistema e espaço em disco ajuda a identificar e resolver problemas antes que eles afetem a operação do sistema.

Se você estiver utilizando o Alertmanager corretamente, será possível receber notificações e agir de forma proativa para resolver os problemas. O objetivo do monitoramento é garantir que o sistema esteja funcionando de forma eficiente e que os administradores possam ser alertados sobre possíveis falhas antes que elas ocorram.

