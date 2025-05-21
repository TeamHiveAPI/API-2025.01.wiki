# 📖 Introdução

Este documento tem como objetivo apresentar as atividades de Quality Assurance (QA) realizadas durante o desenvolvimento da API, considerando o contexto de que o principal objetivo do projeto é o aprendizado.

O papel do QA é fundamental para assegurar a qualidade do produto final. Abaixo será descrito as abordagens escolhidas para validar a qualidade não só do código, mas também dos processos do time.

O foco principal é demonstrar como o processo de QA pode contribuir para a melhoria contínua de um projeto e para a entrega de um sistema mais confiável, estável e alinhado com as expectativas do cliente.

**Conteúdo abaixo:**

Sobre Qualidade de Código

* Indicativos escolhidos de Qualidade do Código

* Indicativos NÃO escolhidos de Qualidade do Código

Sobre Qualidade de Processos

* Indicativos escolhidos de Qualidade de Processos

* Indicativos NÃO escolhidos de Qualidade de Processos

----

## 💎 Sobre Qualidade de Código

----

# ✅ Indicativos escolhidos de Qualidade do Código

###  ✅ Cobertura de Testes
**O que é:** Percentual de código coberto por testes unitários, de integração e de sistema.

**Como deve ser:** É interessante ter o percentual alto, pois significa que a maior parte do sistema foi testado e passou nos testes com sucesso. Mas é importante lembrar que não adianta o percentual ser alto se os testes em si forem ruins.

**Resultado esperado:** Cobertura de **pelo menos 2/3 do código**, detectado pelo software SonarQube.

---

### ✅ Uso de Padrões e Convenções  
**O que é:** Prática de escrever o código seguindo padrões estabelecidos, como nomeação adequada, identação e padrão de organização e estrutura 

**Como deve ser:** O código deve ser claro, legível e fácil de entender por qualquer pessoa da equipe. Além disso, erros simples devem ser evitados com o uso de ferramentas automáticas de verificação (linters).

**Resultado esperado** Padronização de pelo menos **2/3 do código**

---

### ✅ Facilidade de Manutenção  
**O que é:** É a capacidade de entender o código do sistema para que sejá facil evoluí-lo e corrigí-lo em caso de falhas.

**Como deve ser:** Um código bem modularizado, com responsabilidades em códigos separados, facilita a manutenção. Quanto mais limpo, melhor para toda a equipe, evitando retrabalho

**Resultado esperado:** Boa taxa de MTTR (Mean Time To Repair): Mede o tempo entre a abertura do bug e sua resolução. Quanto menor, melhor.

---



---

# ⭕ Indicativos NÃO escolhidos de Qualidade do Código

Apesar de serem indicativos importantes de qualidade em projetos de software, alguns aspectos de qualidade foram **não escolhidos** para este projeto devido ao nosso contexto de foco no aprendizado e desenvolvimento do código em si, sem a necessidade de implantação em um ambiente de produção real.
Isso *não* significa que não tentamos fazer com que nosso código tenha as qualidades abaixo, apenas significa que no QA estes indicativos não tiveram foco.

### ⭕ Desempenho  

### ⭕ Segurança

----

## 💎 Sobre Qualidade de Processos

----

# ✅ Indicativos escolhidos de Qualidade de Processos

### ✅ Automação de Build, Testes e Deploy
**O que é:** Processo automatizado que compila o código, executa testes (unitários, integração e sistema) e realiza o deploy do sistema sempre que uma nova mudança é detectada.

**Como deve ser:** A automação de Build, Testes e Deploy deve obedecer os seguintes parâmetros:
*Testes:* Rodar ao ter novos commits na Develop ou na Main
*Deploy:* Rodar ao ter novos commits na Main

**Resultado esperado:** Garantir que o pipeline de build e testes **esteja configurado no Github Actions** e funcionando de acordo com os parâmetros estabelecidos acima.

---

### ✅ Gestão Visual de Tarefas - SCRUM
**O que é:** Usar uma ferramenta visual para gerenciar as tarefas do projeto, no qual as tarefas são divididas em etapas claras (por exemplo, "A fazer", "Em Progresso", "Feito").

**Como deve ser:** A equipe deve organizar as atividades de forma transparente e acompanhar o progresso e os prazos de cada tarefa.

**Resultado esperado e como comprovar:** A equipe deve **utilizar o JIRA** para gerenciar o fluxo das tasks e garantir que **todas as tarefas estejam bem organizadas de acordo com os requisitos da sprint atual**.

---

### ✅ Documentação Contínua
**O que é:** Processo de manter a documentação atualizada ao longo de todo o ciclo de vida do projeto.

**Como deve ser:** A documentação deve ser mantida constantemente atualizada para refletir as mudanças no código e nas funcionalidades do sistema, pois o cliente sempre pode querer modificar, adicionar ou remover requisitos em um contexto real.

**Resultado esperado e como comprovar:** Deve ser garantido a **atualização constante de pelo menos os documentos de Requisitos Funcionais e dos Requisitos Não Funcionais.**

---

### ✅ Escalabilidade de Processos
**O que é:** Capacidade das atividades de se adaptarem e crescerem diante do aumento da demanda, mantendo a qualidade e a produtividade.

**Como deve ser:** Mesmo diante de um possível aumento da demanda, é necessário que a equipe seja resiliente e consiga manter o padrão de qualidade e produtividade pré-existente

**Resultado esperado:** Monitorar o tempo médio para conclusão das tarefas e processos antes e depois do aumento de demanda, e verificar se começou a ter mais bugs ou não. É esperado que essa taxa seja baixa.

---

# ⭕ Indicativos NÃO escolhidos de Qualidade de Processos

Apesar de serem indicativos importantes de qualidade em projetos de software, alguns aspectos de qualidade foram **não escolhidos** para este projeto devido ao nosso contexto de foco no aprendizado e desenvolvimento do código em si, sem a necessidade de implantação em um ambiente de produção real.
Isso *não* significa que não tentamos fazer com que nosso código tenha as qualidades abaixo, apenas significa que no QA estes indicativos não tiveram foco.

### ⭕ Gestão de Release e Versionamento Complexo

### ⭕ Automação de Testes de Performance e Stress
