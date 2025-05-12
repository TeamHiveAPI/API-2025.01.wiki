# Rastreamento de Requisitos

## Como é feito no projeto

No projeto, o rastreamento de requisitos é realizado por meio de tabelas estruturadas que facilitam a organização e o vínculo entre os elementos do backlog, as sprints, os requisitos definidos e o desenvolvimento.
Abaixo estão as tabelas utilizadas, e suas colunas:


## Sprint Backlog




📝 Notas sobre o Sprint Backlog
- **Estimativa de Esforço Sprint 1**: Total de **80 horas**.
- **Estimativa de Esforço Sprint 2**: Total de **112 horas**.
- **Estimativa de Esforço Sprint 3**: Total de **80 horas**.
- **Estimativa de Dificuldade**:
  - **Média**: Tarefas que envolvem desenvolvimento de interfaces ou configurações.
  - **Alta**: Tarefas complexas, como implementação do datalogger, montagem física e calibração da estação.
- **Foco**: Concluir os requisitos de hardware (estação física) e educacionais (guia), além de implementar o datalogger para suportar a coleta de dados em cenários reais.


## Requisitos Funcionais


## Requisitos Não Funcionais


## User Story


Esse formato garante rastreabilidade clara entre as funcionalidades implementadas e os requisitos do projeto, além de manter o alinhamento com as boas práticas de DevOps e metodologias ágeis.


## Fluxo na prática

O fluxo de rastreamento funciona de trás para frente, partindo do código desenvolvido. Começa no commit, onde o desenvolvedor usa o código da atividade do Jira na branch. A partir desse código, é possível localizar a tarefa no Jira, que contém o ID do Sprint Backlog. Esse ID leva ao item correspondente no Product Backlog, que por fim está ligado ao Requisito Funcional. Com isso, conseguimos rastrear todo o caminho do que foi desenvolvido até o requisito que originou a demanda

![req track fluxo](https://github.com/user-attachments/assets/5be8d964-68ab-4289-86c7-0beb45120aef)

