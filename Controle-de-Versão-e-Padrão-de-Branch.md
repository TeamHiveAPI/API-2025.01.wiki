# Controle de Versão

**Para identificar e organizar as versões do projeto, utilizamos o padrão de versionamento x.y.z, onde:**

* x representa a versão principal (grandes mudanças ou marcos importantes),

* y representa a versão secundária (novas funcionalidades ou melhorias),

* z representa o número da compilação ou correções menores.

_Preferimos defini# r a versão principal (x) por Sprints, ou seja, a cada Sprint, a versão aumenta_

_Esse modelo facilita o acompanhamento da evolução do sistema e garante clareza sobre o nível de alteração em cada nova versão liberada._

----

# Padrão de Branch

O controle de versão do projeto é feito utilizando o sistema Git, adotando um fluxo baseado no modelo GitFlow, adaptado às necessidades e práticas da equipe. 

Esse modelo contribui para a organização, rastreabilidade e colaboração durante o desenvolvimento, permitindo que múltiplos desenvolvedores atuem simultaneamente de forma segura e estruturada.

No projeto, utilizamos três tipos principais de branches:

* Main: armazena a versão estável e homologada do projeto. Todo o código presente aqui está pronto para produção.

* Develop: funciona como a principal branch de integração. Todas as funcionalidades desenvolvidas são reunidas e testadas nessa etapa antes de serem promovidas para a main.

* Branches de tarefa: criadas para cada atividade ou funcionalidade específica. Seguem um padrão de nomenclatura que garante rastreabilidade: `SCRUM-IDdoJira-descricao-da-tarefa`


Cada commit feito dentro da branch da tarefa deve conter o código da atividade do Jira, o que permite vincular diretamente o código desenvolvido à atividade planejada.

Após a finalização da tarefa e validação da entrega, a branch é integrada à develop. Quando todas as funcionalidades previstas em uma sprint estão estabilizadas, a develop é fundida na main, consolidando a versão final do projeto.

