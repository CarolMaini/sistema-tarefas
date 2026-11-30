# Autorização

**Status:** as regras descritas na primeira seção representam a implementação legada identificada na análise de 2026-11-30. A matriz familiar aprovada é a direção-alvo para a refatoração. Não implementar novas funcionalidades tomando os papéis locais antigos como referência.

## 1. Implementação atual (legada)

O código atual exige usuário autenticado e membership ativo no Workspace, salvo quando o usuário é proprietário. Workspaces e memberships inativos não concedem acesso.

Os papéis locais existentes são Owner, Manager, Collaborator e Reader. As verificações são concentradas em métodos de Workspace, como can_view(), can_manage_space() e can_create_tasks().

A implementação atual permite que Owner/Manager gerenciem membros, e que Owner/Manager/Collaborator criem tarefas e atribuam ocorrências. A execução é vinculada à própria atribuição: o usuário registra e conclui sua própria atribuição após registrar execução.

Essas regras são incompatíveis com o modelo familiar aprovado e serão substituídas. O detalhamento técnico legado está no [diagnóstico técnico](refactoring-assessment.md).

## 2. Modelo familiar aprovado

- A Família é a referência de pertencimento e autorização.
- Todos os membros visualizam todos os Workspaces da família.
- Não haverá membership nem restrição de visibilidade individual por Workspace como regra padrão.
- Ações são determinadas pelo papel familiar: Administrador, Adulto ou Criança.
- Permissões não definidas permanecem restritas por padrão.
- A autorização deve ser validada no servidor em todos os endpoints, inclusive POST e download de anexos.

### Matriz de permissões aprovada

| Ação | Administrador | Adulto | Criança |
|---|---:|---:|---:|
| Administrar membros | Sim | Não | Não |
| Visualizar membros | Sim | Sim | Sim |
| Criar espaços | Sim | Sim | Não |
| Editar espaços | Sim | Sim | Não |
| Excluir espaços | Sim | Não | Não |
| Visualizar espaços e tarefas | Sim | Sim | Sim |
| Criar tarefas | Sim | Sim | Não |
| Editar tarefas | Sim | Sim | Não |
| Excluir tarefas | Sim | Não | Não |
| Atribuir tarefas/ordens | Sim | Sim | Não |
| Reivindicar ordem disponível | Sim | Sim | Sim |
| Registrar conclusão | Qualquer ordem | Qualquer ordem | Apenas ordem atribuída/reivindicada pela própria criança |

A distinção entre responsável atual e executor deve ser preservada. A permissão para registrar conclusão não significa que a pessoa precise ser o responsável atual, exceto a restrição explicitamente aprovada para Criança.

## 3. Regras de participação familiar

- Quem cria uma Família torna-se seu primeiro Administrador.
- Administradores podem adicionar membros e definir seus papéis por convite.
- Toda Família deve manter pelo menos um Administrador.
- Uma conta pode participar de várias famílias, com papel independente em cada uma.
- Crianças precisam de conta/e-mail próprio.
- Convites devem permitir criação de conta ou associação de conta existente, possuir validade e poder ser cancelados ou reenviados por Administradores.

A duração exata do convite e alguns detalhes do ciclo de convite ainda precisam ser definidos antes da implementação correspondente.

## 4. Requisitos de segurança para a implementação

- Validar autenticação, participação na família e papel no servidor em cada operação.
- Não confiar em opções de formulário, botões ocultos ou dados enviados pelo cliente como controle de acesso.
- Validar downloads de anexos com a mesma fronteira de autorização.
- Cobrir cenários permitidos e negados com testes por papel.
- Preservar a regra de pelo menos um Administrador em operações concorrentes e transacionais.

Para a visão funcional completa, consulte [Direção do produto](product-direction.md). Para a fotografia técnica do modelo antigo e o plano de substituição, consulte [Diagnóstico técnico](refactoring-assessment.md).
