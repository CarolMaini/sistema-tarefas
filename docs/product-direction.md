# Direção do produto e conceitos de domínio

**Status:** documento de alinhamento funcional em evolução  
**Data:** 2026-11-30  
**Escopo:** visão do produto, linguagem do domínio, regras já acordadas e decisões ainda abertas.

> Este documento registra as decisões de produto discutidas mais recentemente. Ele deve ser consultado antes de iniciar novas implementações funcionais. O arquivo `spec.md` contém requisitos e decisões de uma etapa anterior e ainda precisa ser revisado para refletir integralmente esta direção. Em caso de conflito de conceito, prevalece provisoriamente este documento; detalhes ainda não decididos devem permanecer em aberto, sem serem inventados pela implementação.

## 1. Visão do produto

O Organizador é um sistema doméstico de organização familiar. Seu objetivo é ajudar famílias a planejar e distribuir as rotinas da casa, acompanhar o que precisa ser feito e incentivar a participação de todos os membros, inclusive crianças, respeitando seus papéis e permissões.

O produto não deve se transformar em um sistema profissional/industrial de gestão de manutenção (CMMS), nem exigir processos complexos típicos de operações empresariais. Deve ser simples, acolhedor e prático para o cotidiano doméstico.

O sistema deve ajudar a família a responder:

- O que precisa ser feito hoje, nesta semana ou neste mês?
- Quais tarefas pertencem a cada espaço de trabalho?
- Quem está responsável por cada atividade?
- Quais atividades estão disponíveis para alguém assumir?
- O que foi concluído e por quem?
- Como as responsabilidades estão distribuídas entre os membros da família?
- A participação está equilibrada ou uma pessoa está concentrando muitas tarefas?

A manutenção preventiva doméstica é um caso de uso importante, mas o produto não deve ficar limitado a equipamentos ou ativos. Espaços podem representar ambientes, rotinas ou contextos familiares.

## 2. Princípios de produto

1. **Família em primeiro lugar:** a família é a organização principal; os espaços de trabalho são contextos dentro dela.
2. **Uso doméstico e simplicidade:** priorizar fluxos fáceis de entender e manter. Evitar burocracia, terminologia industrial e abstrações sem necessidade comprovada.
3. **Participação de todos:** adultos e crianças podem participar das rotinas, com permissões adequadas ao papel de cada pessoa.
4. **Responsabilidade compartilhada:** tornar visível o que cada pessoa recebe e executa, ajudando a distribuir o trabalho de forma mais justa.
5. **Histórico útil, não burocrático:** registrar o suficiente para saber o que foi feito, quando e por quem.
6. **Automação discreta:** recorrências devem gerar atividades concretas automaticamente, sem exigir que a família recrie tarefas manualmente.
7. **Evolução incremental:** aproveitar a arquitetura e o código existentes sempre que adequado; não reescrever módulos ou renomear entidades sem análise de impacto.

## 3. Linguagem e conceitos do domínio

### 3.1 Família

A Família é a organização principal do sistema. Ela reúne os membros da casa e é proprietária dos espaços de trabalho.

**Decisão aprovada: opção A — uma família, vários espaços compartilhados.** Todos os espaços de trabalho pertencem à família e todos os membros da família têm acesso a todos eles. Não haverá uma lista independente de membros/autorização por workspace como regra padrão. As permissões de cada pessoa serão determinadas pelo seu papel na família: o acesso aos espaços é compartilhado, mas as ações que cada membro pode realizar continuam sujeitas ao seu papel. A matriz detalhada de papéis e permissões ainda será especificada.

A família não deve ser confundida com um workspace. Um usuário poderá estar associado a uma família; a possibilidade de um usuário participar de mais de uma família ainda precisa ser decidida.

### 3.2 Membro da família

Representa uma pessoa que participa da organização familiar. Cada membro possui um papel que determina quais ações pode realizar.

O sistema deve contemplar a participação de crianças. A experiência e as permissões infantis devem ser adequadas à idade e à supervisão familiar. Não presumir que toda criança terá uma conta independente ou as mesmas permissões de um adulto; esse fluxo ainda será definido.

### 3.3 Espaço de trabalho (Workspace)

O conceito e o nome **Espaço de trabalho / Workspace devem ser mantidos**. Não substituir por Ativo.

Um espaço de trabalho organiza tarefas de um contexto da vida doméstica, por exemplo:

- Casa
- Cozinha
- Banheiro
- Jardim
- Veículos
- Rotina das crianças
- Equipamentos domésticos

Um workspace não representa necessariamente um bem físico. Pode representar um ambiente, uma área, uma rotina ou outro contexto útil à família.

Os workspaces pertencem à família e são compartilhados com todos os membros dela. **Todo membro da família pode visualizar e acessar todos os workspaces.** O que cada pessoa pode criar, editar, excluir, atribuir ou concluir será controlado pelo papel familiar, não por uma associação individual a cada workspace. Não implementar listas independentes de membros por workspace nem restrições de visibilidade por workspace.

### 3.4 Tarefa (Task)

O conceito **Tarefa / Task deve ser mantido**. Não criar uma entidade adicional chamada Plano de manutenção.

Uma tarefa descreve o que deve ser feito e pode conter, conforme a necessidade do produto:

- título e descrição/instruções;
- workspace ao qual pertence;
- frequência ou regra de recorrência, quando aplicável;
- data de início e eventual data final;
- responsável padrão opcional para as ocorrências geradas;
- estado ativo/inativo.

Uma tarefa recorrente já representa o planejamento da atividade. Para cada data prevista, a tarefa gera diretamente uma ordem de serviço. Não haverá uma entidade `Occurrence` intermediária.

Exemplos:
- No workspace Banheiro: “Limpar privada”, semanalmente.
- No workspace Banheiro: “Limpar paredes e piso”, a cada 15 dias.
- No workspace Robô aspirador: “Trocar mops”, a cada 15 dias.
- No workspace Robô aspirador: “Limpar base e baldes de água suja”, mensalmente.

Os exemplos acima demonstram que a mesma estrutura de tarefa pode organizar rotinas de ambientes e cuidados com equipamentos. O sistema não precisa modelar tecnicamente cada tipo de equipamento.

### 3.5 Ordem de serviço

A **Ordem de serviço (WorkOrder)** é a unidade concreta de trabalho: cada tarefa gera sua própria ordem de serviço para cada data prevista. A ordem substitui diretamente a antiga ocorrência (*Occurrence*); não haverá uma entidade intermediária entre tarefa e ordem de serviço.

Uma ordem de serviço corresponde a uma tarefa em uma data específica. Se três tarefas do workspace Banheiro estiverem previstas para a mesma data, serão geradas três ordens de serviço independentes — uma para cada tarefa. Elas podem aparecer agrupadas visualmente por workspace e data, mas não serão reunidas em uma única ordem.

A ordem de serviço concentra o ciclo de responsabilidade e execução anteriormente distribuído entre *Occurrence*, *Assignment* e *Execution*. Cada ordem possui seu próprio responsável, estado e registro de execução.

No mínimo, deverá representar:
- tarefa de origem;
- workspace da tarefa;
- data prevista;
- cópia dos dados descritivos relevantes da tarefa no momento da geração (por exemplo, título e descrição), para que edições posteriores da tarefa não alterem uma ordem já criada;
- responsável atual, opcional;
- estado da execução;
- data/hora de início, se aplicável;
- data/hora de conclusão;
- pessoa que efetivamente concluiu;
- observações da execução e, se necessário, evidências/anexos.

**Responsável e executor são conceitos distintos:** uma pessoa pode ser designada como responsável e outra pode ajudar ou registrar a conclusão. O modelo final deve preservar essa distinção sem criar um fluxo complexo.

#### Responsabilidade e reivindicação

- Cada ordem de serviço possui um único responsável atual, opcional. Se a tarefa definir um responsável padrão, a ordem será gerada atribuída a ele.
- Se não houver responsável padrão, a ordem fica disponível para ser assumida por um membro autorizado da família.
- Um membro autorizado pode reivindicar uma ordem sem responsável para si.
- A reivindicação deve ser atômica no banco de dados para impedir que duas pessoas assumam a mesma ordem simultaneamente.
- Os papéis da família determinarão quem pode atribuir, reivindicar, editar ou concluir ordens.

O responsável da ordem é distinto da pessoa que efetivamente registra a conclusão. A possibilidade de colaboração/ajuda de outros membros e as regras de reatribuição ainda serão detalhadas.

## 4. Recorrência: calendário fixo

**Decisão aprovada:** a recorrência seguirá um calendário fixo, ancorado na programação original, e não será recalculada a partir da data real de conclusão.

Exemplo:
- frequência: a cada 15 dias;
- data prevista: 01/12;
- conclusão atrasada: 05/12;
- próxima data prevista: 16/12, mantendo o calendário original.

Atrasos não devem deslocar indefinidamente a programação preventiva. As regras detalhadas de frequência semanal, quinzenal e mensal, inclusive comportamento de datas e dias da semana, precisam ser revisadas para garantir que a implementação atual corresponda à intenção do produto.

## 5. Distribuição de responsabilidades

A distribuição justa das atividades é parte importante da proposta do produto, não apenas um detalhe de dashboard.

A visão familiar deverá permitir observar, ao menos:
- tarefas atribuídas a cada membro;
- tarefas concluídas por cada membro;
- tarefas pendentes ou atrasadas por membro;
- participação dos membros ao longo de um período.

Contagem simples de tarefas não equivale necessariamente a esforço. Uma tarefa rápida e uma limpeza extensa têm pesos diferentes. Uma estimativa opcional de duração ou esforço pode ser considerada futuramente, mas não deve ser adicionada ao MVP sem validação.

Evitar gamificação, competição ou pontuação como requisito central. O objetivo é apoiar conversas e decisões familiares sobre equilíbrio, não criar pressão ou julgamento entre membros.

## 6. Escopo inicial recomendado

Priorizar um fluxo doméstico completo e simples:

1. Criar e administrar uma família.
2. Cadastrar membros e seus papéis.
3. Criar espaços de trabalho da família.
4. Cadastrar tarefas, recorrentes ou pontuais, dentro dos espaços.
5. Gerar uma ordem de serviço independente para cada tarefa em cada data prevista, conforme a recorrência.
6. Atribuir cada ordem a um membro ou deixá-la disponível para reivindicação.
7. Registrar conclusão e quem efetivamente executou.
8. Consultar calendário e histórico por tarefa, espaço e família.
9. Visualizar a distribuição básica de tarefas entre os membros.

Não priorizar no início:
- gestão profissional de ativos e inventário técnico;
- ordens de serviço com aprovações e etapas complexas;
- pontuação, rankings ou gamificação;
- relatórios empresariais avançados;
- automações sofisticadas de notificações;
- múltiplos níveis de execução ou fluxos de manutenção especializados.

Essa lista orienta prioridades e não determina a exclusão imediata de código existente.

## 7. Mapeamento conceitual em relação ao código atual

Este mapeamento é uma direção de domínio, não uma instrução para renomear classes, tabelas ou aplicações imediatamente.

| Estrutura atual | Direção conceitual |
|---|---|
| Workspace | Manter como Espaço de trabalho |
| Workspace Member | Rever sua responsabilidade à luz de Família e Membro da família |
| Task | Manter como Tarefa |
| Scheduling | Manter como programação/recorrência da tarefa |
| Occurrence | Eliminar como entidade intermediária; sua responsabilidade passa diretamente para WorkOrder |
| Assignment | Incorporar ao ciclo da Ordem de serviço |
| Execution | Incorporar ao ciclo da Ordem de serviço |
| Audit | Manter para registrar ações relevantes |

Antes de qualquer alteração estrutural, analisar modelos, chaves estrangeiras, serviços, views, formulários, URLs, templates, permissões, testes e migrações. **O projeto ainda não possui uso real nem dados de produção que precisem ser preservados.** Durante esta fase, modelos e migrações antigas podem ser substituídos, simplificados ou removidos quando necessário, sem exigir compatibilidade ou migração dos dados de desenvolvimento. A implementação deve deixar o esquema e as migrações iniciais coerentes com o novo domínio.

## 8. Questões ainda abertas

Os pontos abaixo **não estão decididos** e devem ser discutidos antes de fechar a especificação funcional:

1. Papéis da família: nomes, permissões e diferenças entre responsáveis adultos, adultos e crianças.
2. Cadastro e convite: como criar a família, convidar membros e associar contas existentes.
3. Crianças: se terão login próprio, perfil supervisionado ou outra forma de participação.
4. Multiplicidade: se um usuário poderá participar de mais de uma família.
5. **Acesso a workspaces — DECIDIDO:** todos os membros da família têm acesso e podem visualizar todos os espaços de trabalho. As ações disponíveis em cada espaço serão controladas pelo papel familiar. A matriz de permissões ainda precisa ser definida.
6. Ordens de serviço: um responsável atual por ordem está definido; faltam detalhar reatribuição e colaboração/ajuda de outros membros.
7. Estados: definir o ciclo mínimo (por exemplo, disponível, atribuída/em andamento e concluída) e o tratamento de cancelamentos.
8. Conclusão: definir se observação, horário e anexo serão obrigatórios ou opcionais.
9. Recorrência: revisar as regras de calendário mensal, semanal e quinzenal, incluindo início, fim, alterações e geração futura.
10. Distribuição justa: decidir quais indicadores entram na primeira versão e se haverá estimativa de esforço/duração.
11. Calendário: confirmar os comportamentos e filtros das visões semanal e mensal.

Não tomar decisões sobre esses itens por inferência durante a implementação. Registrar novas decisões neste documento e depois consolidá-las em `spec.md`.

## 9. Diretriz para agentes de desenvolvimento

Antes de implementar qualquer funcionalidade relacionada a família, workspace, tarefa, recorrência ou ordem de serviço:

1. Ler este documento e a Constitution.
2. Inspecionar o código e os testes atuais.
3. Separar comportamento já implementado de comportamento apenas planejado.
4. Apresentar o impacto em modelos, dados, permissões, interfaces e migrações.
5. Não renomear ou remover estruturas sem justificativa e plano de compatibilidade.
6. Implementar somente decisões aprovadas; questões abertas exigem esclarecimento.
7. Testar regras de negócio, autorização, concorrência e preservação do histórico.

## 10. Relação com os demais documentos

- `spec.md`: especificação anterior, a ser revisada e consolidada com as decisões deste documento.
- `.specify/memory/constitution.md`: princípios obrigatórios de produto e engenharia.
- `docs/architecture.md`: arquitetura técnica existente; deve ser atualizada quando decisões arquiteturais forem aprovadas.
- `docs/authorization.md`: descreve regras atuais de autorização por workspace; não deve ser interpretado como definição final dos futuros papéis familiares.
- `docs/recurrence-rules.md`: descreve a implementação atual da recorrência; deve ser comparado com a decisão de calendário fixo e com as regras funcionais finais.

