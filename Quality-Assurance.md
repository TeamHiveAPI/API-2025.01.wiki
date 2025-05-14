# 📖 Introdução

Este documento tem como objetivo apresentar as atividades de Quality Assurance (QA) realizadas durante o desenvolvimento da API, considerando o contexto de que o principal objetivo do projeto é o aprendizado.

O papel do QA é fundamental para assegurar a qualidade do produto final. Abaixo será descrito as abordagens escolhidas para validar a qualidade não só do código, mas também dos processos do time.

O foco principal é demonstrar como o processo de QA pode contribuir para a melhoria contínua de um projeto e para a entrega de um sistema mais confiável, estável e alinhado com as expectativas do cliente.

**Conteúdo abaixo:**

1. Sobre Qualidade de Código
> 1A. Indicativos escolhidos de Qualidade do Código

> 1B. Indicativos NÃO escolhidos de Qualidade do Código

2. Sobre Qualidade de Processos
> 2A. Indicativos escolhidos de Qualidade de Processos

> 2B. Indicativos NÃO escolhidos de Qualidade de Processos

----

## 💎 Sobre Qualidade de Código

----

# ✅ Indicativos escolhidos de Qualidade do Código

###  ✅ Cobertura de Testes Automatizados
**O que é:** Percentual de código coberto por testes unitários, de integração e de sistema.

**Como deve ser:** É interessante ter o percentual alto, pois significa que a maior parte do sistema foi testado e passou nos testes com sucesso. Mas é importante lembrar que não adianta o percentual ser alto se os testes em si forem ruins.

**Por que é importante para nós:** No nosso contexto de aprendizado, é interessante escrever estes testes pois assim é verificado a confiabilidade do código da equipe, e a pessoa responsável pelos testes aprende mais sobre sua respectiva área de DevOps.

**Resultado esperado e como comprovar:** Cobertura de **pelo menos dois terços do código**, detectado pelo software SonarQube.

---

### ✅ Código com Padrões e Convenções  
**O que é:** É a prática de escrever o código seguindo padrões estabelecidos, como nomeação adequada, identação, e por último, mas não menos importante, boas práticas de organização e estrutura

**Como deve ser:** O código deve ser claro, legível e fácil de entender por qualquer pessoa da equipe. Além disso, erros simples devem ser evitados com o uso de ferramentas automáticas de verificação (linters).

**Por que é importante para nós:** Diminui o retrabalho e melhora a compreensão do sistema como um todo. Em um contexto de aprendizado, é essencial saber das boas práticas desde o início para que os alunos estejam preparados para o mercado de trabalho.

**Resultado esperado e como comprovar:** **Pelo menos 50% do código**, detectado pelos softwares ESLint (para o front-end, pois usamos React) e PYLint (para o back-end, pois usamos Python)

---

### ✅ Facilidade de Manutenção  
**O que é:** É a capacidade de entender o código do sistema para que sejá facil evoluí-lo e corrigí-lo em caso de falhas.

**Como deve ser:** Um código bem modularizado, com responsabilidades em códigos separados, facilita a manutenção. Quanto mais limpo, melhor para toda a equipe, evitando muito retrabalho

**Por que é importante para nós:** Também é importante escrever código que seja fácil de realizar manutenções por causa do mercado de trabalho, que utiliza boas práticas. Aprender isso desde o início deixará o aluno pronto para o mercado de trabalho.

**Resultado esperado e como comprovar:** **Menos de 15 reclamações/dificuldades graves até o final do projeto**. Também é possível usar o SonarQube para dar uma nota para a manutenibilidade do código, entretanto, o Team HIVE dará preferência aos depoimentos do time.

---

### ✅ Refatoração do Código  
**O que é:** É o processo de reestruturar o código sem mudar seu comportamento. O objetivo é melhorar a legibilidade, reduzir a duplicação e melhorar a manutenção.

**Como deve ser:** É bem vindo que partes do nosso código sejam refatoradas regularmente para garantir que ele permaneça limpo, modular e eficiente. Isso inclui a eliminação de código duplicado e a simplificação de funções e métodos complexos, que aparecem ao decorrer das sprints.

**Por que é importante para nós:** Refatorar o código frequentemente ajuda a evitar a "dívida técnica" e a manter a qualidade do código ao longo do tempo. Um código bem refatorado é mais fácil de entender, modificar e expandir no futuro, além de facilitar a colaboração entre os membros da equipe.

**Resultado Esperado:** A equipe deve realizar **pelo menos uma refatoração a cada sprint**, quando necessário, para manter o código limpo e bem organizado.

**Como Comprovar:** O software **SonarQube** pode detectar áreas do código que precisam de refatoração devido à alta complexidade ou duplicação de código. Aprender a refatorar códigos é uma boa prática que é muito bem vinda no mercado de trabalho.

---

# ⭕ Indicativos NÃO escolhidos de Qualidade do Código

Apesar de serem indicativos importantes de qualidade em projetos de software, alguns aspectos de qualidade foram **não escolhidos** para este projeto devido ao nosso contexto de foco no aprendizado e desenvolvimento do código em si, sem a necessidade de implantação em um ambiente de produção real.
Isso *não* significa que não tentamos fazer com que nosso código tenha as qualidades abaixo, apenas significa que no QA estes indicativos não tiveram foco.

---

### ⭕ Confiabilidade  
**Por que não foi escolhido:** A confiabilidade é um indicativo fundamental para sistemas em produção, mas como nosso projeto está focado no aprendizado e não será implantado em um ambiente de produção real, não foi considerado um critério relevante para o nosso contexto de aprendizado.

---

### ⭕ Desempenho  
**Por que não foi escolhido:** O desempenho é crucial para sistemas de grande escala ou aplicações com alta demanda de usuários. No entanto, como o foco do projeto é a construção e o aprendizado sobre o código, o desempenho não foi priorizado, pois, novamente, nosso código não entrará em um ambiente de produção.

---

### ⭕ Baixa Taxa de Bugs em Produção  
**Por que não foi escolhido:** Esse indicativo é relevante para sistemas que já estão em produção, onde é essencial que o software tenha uma taxa muito baixa de bugs para evitar falhas críticas. Como o nosso projeto é acadêmico, ele não será colocado em produção, logo, este critério não se aplica.

----

## 💎 Sobre Qualidade de Processos

----

# ✅ Indicativos escolhidos de Qualidade de Processos

### ✅ Automação de Build e Testes
**O que é:** Processo automatizado que compila o código e executa testes (unitários, integração e sistema) sempre que é detectado uma mudança nova.

**Como deve ser:** A automação do build e dos testes deveria ser contínua, de forma que qualquer alteração no código passe imediatamente por essas etapas, garantindo que erros sejam detectados rapidamente.

**Por que é importante para nós:** Em um contexto de aprendizado, é uma bela oportunidade para entender melhor a integração entre as etapas de desenvolvimento e testes, considerando que isso está sempre presente no mercado de trabalho.

**Resultado esperado e como comprovar:** O Team HIVE deve garantir que o pipeline de build e testes **esteja configurado no Github Actions.**

---

### ✅ Gestão Visual de Tarefas - SCRUM
**O que é:** Usar uma ferramenta visual para gerenciar as tarefas do projeto, no qual as tarefas são divididas em etapas claras (por exemplo, "A fazer", "Em Progresso", "Feito").

**Como deve ser:** A equipe deve organizar as atividades de forma transparente e acompanhar o progresso e os prazos de cada tarefa.

**Por que é importante para nós:** A gestão visual melhora a colaboração e facilita muito o planejamento. Para o aprendizado, ela ajuda os alunos a entenderem como o trabalho em equipe pode ser gerido de forma eficaz no mercado de trabalho.

**Resultado esperado e como comprovar:** A equipe deve **utilizar o JIRA** para gerenciar o fluxo das tasks e garantir que **todas as tarefas estejam bem organizadas de acordo com os requisitos da sprint atual**.

---

### ✅ Revisões de Código (Code Review)
**O que é:** Processo de revisão de código para detectar problemas, melhorar a qualidade do código e garantir boas práticas de desenvolvimento.

**Como deve ser:** A revisão de código deve ser uma prática obrigatória para garantir que o código esteja de acordo com as boas práticas e padrões estabelecidos pela equipe. Todos os pull requests devem ser revisados antes de serem integrados na branch Develop.

**Por que é importante para nós:** A revisão de código é uma excelente oportunidade para aprimorar as habilidades de análise e melhoria do código de outros, além de promover o compartilhamento de boas práticas e o aprendizado contínuo dentro da equipe.

**Resultado esperado e como comprovar:** **100% dos pull requests de atividades mais críticas/importantes devem ser revisados antes de serem mesclados**, e o responsável pela revisão é o QA.

---

### ✅ Documentação Contínua
**O que é:** Processo de manter a documentação atualizada ao longo de todo o ciclo de vida do projeto.

**Como deve ser:** A documentação deve ser mantida constantemente atualizada para refletir as mudanças no código e nas funcionalidades do sistema, pois o cliente sempre pode querer modificar, adicionar ou remover um requisito em um contexto real.

**Por que é importante para nós:** A documentação é crucial para o aprendizado, pois facilita a compreensão do projeto como um todo. Também ajuda a equipe a se manter alinhada em relação ao que está sendo construído.

**Resultado esperado e como comprovar:** Deve ser garantido a **criação e atualização constante de pelo menos os documentos de Requisitos Funcionais e dos Requisitos Não Funcionais**, pois julgamos ser o documento mais importante.

---

### ✅ Entregas Incrementais e Iterativas
**O que é:** Desenvolver o sistema de forma incremental e iterativa, entregando pequenas partes do projeto a cada sprint, com o objetivo de entregar o que é mais importante primeiro e menos importante por último.

**Como deve ser:** A equipe deve trabalhar em ciclos curtos (sprints), entregando funcionalidades em partes pequenas e bem definidas.

**Por que é importante para nós:** Esse modelo ajuda a garantir que o projeto seja desenvolvido de maneira organizada e incremental. Também é o padrão de processo da FATEC.

**Resultado esperado e como comprovar:** A equipe deve garantir que **as entregas são feitas de acordo com o combinado em cada sprint**, com um ciclo de feedback em cada sprint, através de uma reunião curta de retrospectiva.

---

# ⭕ Indicativos NÃO escolhidos de Qualidade de Processos

Apesar de serem indicativos importantes de qualidade em projetos de software, alguns aspectos de qualidade foram **não escolhidos** para este projeto devido ao nosso contexto de foco no aprendizado e desenvolvimento do código em si, sem a necessidade de implantação em um ambiente de produção real.
Isso *não* significa que não tentamos fazer com que nosso código tenha as qualidades abaixo, apenas significa que no QA estes indicativos não tiveram foco.

---

### ⭕ Escalabilidade de Processos
**Por que não foi escolhido:** No contexto de aprendizado, a escalabilidade do processo não será uma prioridade, já que o foco está no aprendizado do desenvolvimento do sistema e não em otimizações para produção em larga escala, sem contar que nosso sistema não será lançado oficialmente

---

### ⭕ Gestão de Release e Versionamento Complexo
**Por que não foi escolhido:** Processos complexos de gestão de releases e versionamento avançado são mais relevantes quando um sistema está em produção e precisa ser liberado para um grande número de usuários. Nosso projeto não será lançado em um ambiente de produção, logo, este indicativo se torna desnecessário.

---

### ⭕ Automação de Deploy em Ambientes de Produção
**Por que não foi escolhido:** Embora seja uma prática importante no mercado de trabalho, a automação do deploy em ambientes de produção não é um foco no nosso projeto pois ele não irá ao ar.

---

### ⭕ Conformidade e Regulamentações
**Por que não foi escolhido:** A conformidade com regulamentações de segurança, privacidade de dados (como GDPR, LGPD, HIPAA) e outras normas legais pode ser um foco importante para empresas que lidam com dados sensíveis. Contudo, além do nosso código não ir ao ar, o regulamento da FATEC diz que todo o código que produzimos na API é público, ou seja, não temos direito autoral.

---

### ⭕ Automação de Testes de Performance e Stress
**Por que não foi escolhido:** Testes de desempenho são cruciais para sistemas em produção de larga escala, onde a capacidade de lidar com grandes volumes de tráfego é essencial. No entanto, nosso projeto não será lançado ao vivo, então este indicativo não se aplica ao nosso contexto.