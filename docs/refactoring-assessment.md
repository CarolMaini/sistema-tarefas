# Diagnóstico técnico e estratégia de refatoração

**Status:** diagnóstico da Issue #78 concluído  
**Data:** 2026-11-30  
**Branch analisada:** main

Este documento consolida as descobertas técnicas registradas na Issue [#78](https://github.com/CarolMaini/sistema-tarefas/issues/78). A Issue mantém o histórico do trabalho; este arquivo é a referência técnica consolidada para as próximas implementações.

## 1. Resultado executivo

A implementação atual foi construída em torno de Workspaces pertencentes a usuários, membros e papéis locais por Workspace, tarefas, regras de recorrência, ocorrências datadas, atribuições e execuções. Esse desenho não corresponde ao domínio familiar aprovado.

A refatoração introduzirá Família como organização principal, substituirá a autorização local por papéis familiares e usará WorkOrder como unidade concreta de execução. O projeto ainda não está em uso real e não há necessidade de preservar os dados atuais de desenvolvimento.

**Decisão aprovada:** reconstruir o histórico de migrações dos domínios afetados, em vez de prolongar a sequência legada com migrações de transição. A fundação de autenticação e o modelo accounts.User devem ser mantidos, salvo necessidade técnica identificada durante a implementação.

Nenhum código funcional foi alterado e nenhum banco foi apagado ou reinicializado durante o diagnóstico.

## 2. Stack e estrutura identificadas

- Python 3.12 e Django 6.1.3.
- PostgreSQL configurado para produção; SQLite na configuração local/testes.
- Django Templates, HTML, Tailwind CSS e JavaScript.
- django-allauth para autenticação.
- Celery, Redis e Celery Beat configurados na infraestrutura.
- Gunicorn e WhiteNoise no container de produção.
- Docker e Docker Compose.
- pytest/pytest-django, Ruff e GitHub Actions.

Aplicações Django encontradas:

| App | Situação observada |
|---|---|
| accounts | Usuário customizado, autenticação e demonstração |
| workspaces | Workspace, proprietário, membros e papéis locais |
| tasks | Tarefas, atribuições e execução/anexos |
| scheduling | Regras de recorrência e ocorrências datadas |
| audit | Eventos e histórico |
| dashboard | Visão geral |
| access | Estrutura inicial; não estava em INSTALLED_APPS |
| notifications | Estrutura inicial; não estava em INSTALLED_APPS |

A aplicação é um monólito modular Django, com banco compartilhado. Não foi identificada arquitetura de microsserviços ou frontend SPA.

## 3. Modelo atual e divergências em relação ao domínio aprovado

### 3.1 Workspace e autorização

**Implementado atualmente:** Workspace possui owner e relações WorkspaceMembership com papéis locais (manager, collaborator e reader). Métodos do próprio Workspace concentram regras de visibilidade, gerenciamento, criação de tarefas e elegibilidade de responsáveis.

**Direção aprovada:** Workspace pertence a uma Família. Todos os membros da família visualizam todos os Workspaces; ações são autorizadas pelo papel familiar. A associação e a visibilidade individual por Workspace deixam de ser o mecanismo padrão.

A remoção de WorkspaceMembership exige substituir seus usos em navegação, views, formulários, dashboard, atribuições e verificações de autorização.

### 3.2 Tasks e recorrência

**Implementado atualmente:** Task representa a atividade; ScheduleRule mantém a configuração de recorrência e se relaciona com a tarefa.

**Direção aprovada:** Task continua representando o planejamento da atividade. A configuração de recorrência poderá permanecer em entidade/regra técnica separada, desde que não crie dependência circular nem contrarie o domínio. Os detalhes de modelagem serão definidos durante a etapa de Tasks e recorrência.

### 3.3 Ocorrências, atribuições e execução

**Implementado atualmente:**
- TaskOccurrence representa a unidade datada e possui unicidade por tarefa/data.
- TaskAssignment permite múltiplas atribuições por ocorrência.
- TaskExecution depende de uma atribuição e valida que o autor da execução seja o próprio responsável.

**Direção aprovada:**
- TaskOccurrence será substituída diretamente por WorkOrder; não haverá entidade intermediária Occurrence.
- Deve existir no máximo uma WorkOrder por Task/data prevista.
- Cada WorkOrder possui um único responsável atual, opcional.
- Responsável e executor são conceitos distintos; quem registra a conclusão pode ser diferente do responsável.
- A execução/evidências devem deixar de depender obrigatoriamente de Assignment. A decisão entre incorporar os dados de execução à WorkOrder ou manter um registro subordinado será tomada no desenho técnico dessa etapa.

### 3.4 Estados

A implementação atual distribui estados entre ocorrência (open/cancelled) e atribuição (pending/completed/cancelled). O ciclo aprovado para WorkOrder é:

- **Disponível:** sem responsável atual.
- **Atribuída:** possui responsável e ainda não foi concluída.
- **Concluída:** execução registrada.
- **Cancelada:** não deverá mais ser executada.

Não introduzir estado separado de “Em andamento” na primeira versão.

### 3.5 Recorrência e geração

**Implementado atualmente:** frequências semanal, quinzenal e mensal, com seleção de dias da semana. A regra mensal gera ocorrências nos dias da semana selecionados que existirem em cada mês; não representa um dia fixo do mês. A criação gera inicialmente até 365 dias quando não há término.

Não foi identificado job Celery periódico responsável por ampliar continuamente essa janela. Celery/Redis/worker/beat estão configurados, mas não foram encontrados módulos de tarefas Celery nem configuração de tarefas periódicas na árvore analisada.

**Direção aprovada:** frequências diária, semanal, mensal e anual, com calendário fixo ancorado na programação original. A conclusão atrasada não desloca as próximas datas. A geração futura deverá ser idempotente e ter manutenção automática do horizonte por tarefa agendada.

Os detalhes de intervalos, dias selecionados, datas mensais inexistentes, anos bissextos, início/fim e comportamento após alterações ainda precisam ser especificados.

### 3.6 Interfaces, histórico e demonstração

Os fluxos de dashboard, tarefas, workspaces e scheduling consultam diretamente os modelos antigos. Views, formulários, URLs e templates também usam conceitos como ocorrência e atribuição e precisarão ser adaptados em conjunto.

O histórico de auditoria está ligado a Workspace, Task, Assignment e Execution. Eventos são criados explicitamente nas views; não foram identificados signals automáticos de auditoria.

Há implementação de anexos de execução (JPG, PNG e PDF, limite de 10 MB), potencialmente reaproveitável após a remoção da dependência de Assignment e revisão das permissões.

O fluxo de demonstração em accounts.demo cria dados usando WorkspaceMembership, TaskOccurrence e TaskAssignment; deverá ser adaptado ao novo domínio familiar ou temporariamente desativado.

## 4. Dependências e pontos de impacto

- accounts.User é o usuário customizado do Django (AUTH_USER_MODEL), com e-mail único, nome de exibição e fuso horário. Login e cadastro são fornecidos pelo django-allauth.
- Workspace centraliza hoje autorização e elegibilidade por meio de can_view, can_manage_space, can_create_tasks, can_assign_user e get_assignable_users.
- WorkspaceMembership sustenta navegação, inclusão/remoção de membros, papéis locais e elegibilidade de responsáveis.
- Views de workspaces, tasks, scheduling e dashboard consultam essas relações direta ou indiretamente.
- ScheduleRuleForm restringe o responsável padrão aos usuários elegíveis no Workspace e oferece frequências legadas.
- TaskExecutionForm exige horários de início e fim e mantém comentários/anexo; a validação atual vincula o executor ao responsável.
- TaskListView, DashboardView, calendário, detalhe e histórico consultam TaskOccurrence/TaskAssignment.
- URLs expõem conceitos antigos, incluindo occurrences e complete-assignment.
- AuditEvent referencia Workspace, Task, Assignment e Execution com FKs protegidas.
- Apenas User está registrado no Django Admin; não foi identificada camada genérica de permissões do Django. As regras estão concentradas nos métodos do Workspace e nas verificações das views.
- DemoReadOnlyMiddleware bloqueia métodos diferentes de GET/HEAD/OPTIONS para sessões de demonstração.

Cada endpoint de escrita e cada download de arquivo deverá validar no servidor a participação familiar e a permissão correspondente; opções de formulário ou ocultação de controles na interface não são fronteira de segurança.

## 5. Histórico atual de migrações

O grafo versionado apresenta a seguinte sequência:

1. accounts.0001: usuário customizado, dependente de auth.
2. workspaces.0001: Workspace e WorkspaceMembership, dependente de User.
3. scheduling.0001: ScheduleRule e TaskOccurrence inicialmente sem FKs de domínio.
4. tasks.0001: Task e TaskAssignment, dependente de scheduling.0001, workspaces.0001 e User.
5. scheduling.0002: adiciona FKs de Task e ScheduleRule, dependente de tasks.0001.
6. tasks.0002: adiciona TaskExecution, dependente de TaskAssignment.
7. scheduling.0003/0004: adicionam anchor_date e default_assignee.
8. audit.0001/0002/0003: cria AuditEvent, amplia ações e adiciona referências aos modelos legados.

Existe um ciclo estrutural entre tasks e scheduling: tasks.0001 depende de scheduling.0001 por TaskAssignment -> TaskOccurrence; scheduling.0002 depende de tasks.0001 para adicionar FKs reversas. A auditoria também depende dos modelos legados.

## 6. Estratégia de refatoração aprovada

A reconstrução das migrações deve ser coordenada com a substituição dos modelos, evitando deixar o banco em estado intermediário incompatível.

Ordem de domínio recomendada:

1. **Accounts:** manter accounts.User e sua migração inicial como fundação, evitando alterações desnecessárias na autenticação.
2. **Families:** criar Família, participação familiar com papel, convite e integridade, incluindo a regra de pelo menos um Administrador.
3. **Workspaces:** remover proprietário/membership locais e vincular cada Workspace à Família.
4. **Tasks:** manter Task ligada ao Workspace; definir a configuração de recorrência sem dependência circular.
5. **Scheduling/WorkOrders:** criar WorkOrder ligada diretamente a Task e data prevista, com unicidade por tarefa/data, responsável atual opcional e estados aprovados.
6. **Execution/evidências:** permitir executor distinto do responsável e preservar anexos/histórico útil sem dependência obrigatória de Assignment.
7. **Audit:** atualizar eventos e referências para Família, Workspace, Task e WorkOrder, evitando referências aos modelos removidos.
8. **Interfaces e serviços:** adaptar autorização, consultas, forms, views, URLs, templates, dashboard, calendário, histórico, demonstração e notificações.
9. **Recorrência automática:** implementar serviço idempotente e tarefa Celery periódica para manter horizonte futuro, com testes de concorrência e datas.
10. **Infraestrutura/documentação:** atualizar CI, documentação e configuração Render na main após a aplicação estar validada.

A direção desejada das dependências é unidirecional:

**User → Family → Workspace → Task → ScheduleRule/WorkOrder → Execution → Audit**

Se ScheduleRule permanecer em scheduling, ela referencia Task; Task não deve importar nem referenciar WorkOrder. A auditoria deve ficar na ponta final do grafo.

## 7. Dados, migrações e Render

- Dados atuais de desenvolvimento não precisam ser preservados.
- Reconstruir arquivos de migração não apaga automaticamente bancos existentes.
- Nenhum reset destrutivo deve ser executado durante o planejamento ou antes de a nova estrutura estar pronta e aprovada.
- O novo grafo deverá ser validado localmente e pela CI, incluindo checks e plano de migrações.
- O render.yaml versionado na main ainda aponta o serviço para a branch render; isso deverá ser corrigido na etapa de integração/publicação.
- Ao final da refatoração, a publicação será preparada a partir da main, reaproveitando o Blueprint e os recursos de infraestrutura que continuarem pertinentes. A branch render não é fonte de código para esta refatoração.
- O Dockerfile executa migrações na inicialização do container; o impacto operacional disso deve ser considerado antes do reset e da publicação.

## 8. Limites e validações pendentes

Este diagnóstico foi realizado por inspeção estática dos arquivos versionados na branch main. Não foram executados Django, pytest, comandos de migração, build Docker ou serviços. O grafo foi reconstruído a partir dos arquivos de migração e ainda não foi validado com showmigrations ou migrate --plan.

As validações de execução, testes, build, CI e infraestrutura deverão ocorrer durante a implementação e integração. Não afirmar que essas validações passaram até que sejam efetivamente executadas.

## 9. Relação com outras referências

- [Direção do produto e conceitos de domínio](product-direction.md): decisões funcionais aprovadas e questões abertas.
- [Arquitetura](architecture.md): visão da arquitetura atual e direção arquitetural durante a refatoração.
- [Autorização](authorization.md): regras atuais legadas e matriz familiar aprovada.
- [Recorrência](recurrence-rules.md): comportamento atual legado e regras-alvo ainda a detalhar.
- [Issue #78](https://github.com/CarolMaini/sistema-tarefas/issues/78): histórico do diagnóstico e das decisões; este documento contém o contexto consolidado.
