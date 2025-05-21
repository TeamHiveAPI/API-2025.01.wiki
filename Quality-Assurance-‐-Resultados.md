# 📖 Introdução

Este documento tem como objetivo apresentar os resultados dos indicadores escolhidos.

## 💎 Métricas de Qualidade de Código

### 📃 Cobertura de Testes

**Como foi medido:** Software Sonarqube, porcentagem

**Resultado Esperado:** Pelo menos 66% do código

**Resultado Obtido:** X do código

---

### 📃 Uso de Padrões e Convenções

**Como foi medido:** Revisão humana, nota de 0 a 10

**Resultado Esperado:** Aplicação dos conceitos abaixo

Nomeação em Português e Snake Case

Estrutura de pastas separadas por domínio

* Exemplo para front-end: (components, pages, interfaces, hooks)
* Exemplo para back-end : (controllers, services, models, routes)

Indentação consistente, linhas em branco para separar blocos lógicos.

Funções curtas e com uma única responsabilidade.

Uso consistente de try/catch em chamadas assíncronas, padronização de mensagens de erro, não deixar erros “silenciosos” (sem log ou retorno).

Aplicação de commitlint

**Resultado Obtido:** Nota 7 de 10. Foi verificado identação inconsistente, algumas funções são longas, o commitlint não foi seguido a risca e no front-end não foi criado uma pasta de interfaces.

---

### 📃 Facilidade de Manutenção

**Como foi medido:** Fórmula matemática

**Resultado Esperado:** Taxa de MTTR de até 2 horas

**Resultado Obtido:** 40 + 100 + 60 + 30 + 20 / 5 = 50 minutos

**Observação:** só foi calculado o tempo de resolução de 5 bugs pois começamos a rastrear esse tempo a partir da metade da última sprint. 

---

## 💎 Métricas de Qualidade de Processos

### 📃 Automação de Build, Testes e Deploy

**Como foi medido:** Revisão Humana, nota de 0 a 10

**Resultado Esperado:** Garantir que o Pipeline CI/CD esteja configurado e funcionando corretamente no Github Actions.

**Resultado Obtido:** Build e testes funcionam, mas deploy ainda não funciona. Nota 5/10

---

### 📃 Automação de Build, Testes e Deploy

**Como foi medido:** Revisão Humana, nota de 0 a 10

**Resultado Esperado:** Garantir que o Pipeline CI/CD esteja configurado e funcionando corretamente no Github Actions.

**Resultado Obtido:** Build e testes funcionam, mas deploy ainda não funciona. Nota 5/10

---

### 📃 Gestão Visual de Tarefas

**Como foi medido:** Revisão Humana, nota de 0 a 10

**Resultado Esperado:** A equipe deve organizar as atividades de forma transparente no JIRA e acompanhar o progresso e os prazos de cada tarefa.

**Resultado Obtido:** As atividades foram organizadas corretamente de acordo com os requisitos, mas muitas vezes o prazo não era respeitado. 7/10

---

### 📃 Documentação Contínua

**Como foi medido:** Revisão Humana, nota de 0 a 10

**Resultado Esperado:** A equipe deve manter a documentação sempre atualizada.

**Resultado Obtido:** O resultado esperado foi obtido com sucesso. 10/10

---

### 📃 Escalabilidade de Processos

**Como foi medido:** Revisão Humana, nota de 0 a 10

Tempo médio: tempo total de execução das tarefas ÷ nº de tarefas

Taxa de bugs: Nº de bugs ÷ nº de tarefas

Comparação percentual: (Valor depois - Valor antes) ÷ Valor antes, multiplicado por 100

**Resultado Esperado:** A equipe deve manter o padrão de qualidade estabelecido mesmo com mais demandas, o que aconteceu na última sprint.

**Resultado Obtido:** 

### VALOR ANTES (Sprints 01 e 02)

Tempo médio: 5280 min / 35 tarefas = 150 minutos por tarefa

Taxa de bugs: 18 ÷ 35 = 0,5 bugs por tarefa

### VALOR DEPOIS (Sprint 03)

Tempo médio: 2500 min / 12 tarefas = 208 minutos por tarefa

Taxa de bugs: 5 ÷ 12 = 0,66 bugs por tarefa

### COMPARAÇÃO PERCENTUAL

Tempo médio por tarefa: (208-150)/150 = 58/150 x 100 = 38,67%

Taxa de bugs por tarefa (0,66 - 0,5)/0,5 = 0,16/0,5 x 100 = 32%

**Resultado final:** O tempo médio por tarefa cresceu cerca de 38,67% e a taxa de bugs por tarefa aumentou 32%. Considerando que a demanda cresceu por 1/3 (33%), os resultados estão relativamente satisfatórios.

---

## 💎 Métricas de qualidade do Produto

### 📃 Cumprimento de Requisitos

**Como foi medido:** Fórmula matemática

**Resultado Esperado:** Deixar de cumprir no máximo 2 requisitos

**Resultado final:** 35 requisitos (funcionais + não funcionais) cumpridos de 33. Ou seja, está dentro do resultado esperado.
Foi deixado de fazer os requisitos RF24 e RFN11

---

### 📃 Experiência do Usuário (UX)

**Resultado Esperado:** Teste de usabilidade ter bons resultados (usuário não teve dificuldade para realizar a atividade proposta).
**Resultado final:** Os 3 testes foram realizados com sucesso e tiveram resultados ótimos (nenhum erro grave). Os erros médios e baixos já foram consertados.

[Clique aqui](https://www.figma.com/proto/wJCnZvuQVIxjMCnKWIaUWI/Testes-Criativos?node-id=454-180&p=f&t=zh1pbpteAeP3KVy0-0&scaling=contain&content-scaling=fixed&page-id=425%3A2) para ver os resultados.

---

### 📃 Confiabilidade

**Como foi medido:** Revisão humana, nota de 0 a 10

**Resultado Esperado:** Menos de 5 reports de bugs no primeiro mês de produção

**Resultado final:** Não foi recebido nenhum bug após o deploy para produção. Nota 10/10

