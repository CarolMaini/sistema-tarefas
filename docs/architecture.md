# Arquitetura

**Status:** arquitetura atual em transição para o domínio familiar aprovado.

## Visão geral

O Organizador utiliza um monólito modular Django. As aplicações compartilham o mesmo banco de dados e separam responsabilidades por domínio; não há microsserviços nem frontend SPA.

A implementação existente ainda contém conceitos legados de Workspace proprietário, WorkspaceMembership, TaskOccurrence e TaskAssignment. Eles não devem ser tratados como a arquitetura-alvo. A análise e a estratégia de transição estão em [diagnóstico técnico e estratégia de refatoração](refactoring-assessment.md).

## Stack identificada

- Python 3.12 e Django 6.1.3.
- PostgreSQL configurado para produção e SQLite na configuração local/testes.
- Django Templates, HTML, Tailwind CSS e JavaScript.
- django-allauth para autenticação.
- Celery, Redis e Celery Beat configurados na infraestrutura.
- Gunicorn e WhiteNoise no container de produção.
- Docker Compose para ambiente local.
- pytest/pytest-django, Ruff e GitHub Actions.

## Aplicações Django encontradas

| Aplicação | Responsabilidade atual / observação |
|---|---|
| accounts | Usuário customizado, autenticação e demonstração |
| workspaces | Workspace, proprietário, membros e papéis locais legados |
| tasks | Tarefas, atribuições e execução/anexos |
| scheduling | Regras de recorrência e ocorrências datadas legadas |
| audit | Eventos de auditoria e histórico |
| dashboard | Visão geral |
| access | Estrutura inicial; não estava em INSTALLED_APPS na análise |
| notifications | Estrutura inicial; não estava em INSTALLED_APPS na análise |

A presença de uma aplicação ou infraestrutura não significa que a capacidade esteja integralmente implementada. Em particular, Celery/Redis/Beat estão configurados, mas não foi identificada tarefa periódica de geração de recorrências.

## Direção arquitetural aprovada

A arquitetura de domínio deverá seguir dependências unidirecionais:

**accounts.User → Family → Workspace → Task → ScheduleRule/WorkOrder → Execution → Audit**

- Família será a organização principal e a referência de participação/autorização.
- Workspace pertencerá à Família; não haverá membership ou papéis locais como mecanismo padrão.
- Task representa o planejamento da atividade.
- WorkOrder será a unidade datada de execução, diretamente ligada à Task e única por tarefa/data prevista.
- A execução registrará separadamente o executor, que poderá ser diferente do responsável atual.
- Auditoria ficará na ponta final e não deverá criar ciclos entre os domínios.

A modelagem exata de ScheduleRule e Execution será definida nas etapas próprias, respeitando essa direção de dependências e as decisões em [product-direction.md](product-direction.md).

## Qualidade e CI

A GitHub Actions está configurada para executar Ruff, checks Django, validações de settings de produção, verificações de migrações, pytest, build Docker e smoke test do container. A configuração identificada utiliza Python 3.12.

A análise da Issue #78 foi estática; não representa confirmação de que esses comandos foram executados ou passaram nesta etapa.

## Referências

- [Diagnóstico técnico e estratégia de refatoração](refactoring-assessment.md)
- [Direção do produto e conceitos de domínio](product-direction.md)
- [Autorização](authorization.md)
- [Implantação](deployment.md)
