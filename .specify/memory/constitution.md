<!--
Sync Impact Report
- Version change: 2.1.0 -> 2.2.0 (MINOR: define family roles, membership, invitations, cascade policy, WorkOrder states and recurrence frequencies)
- Modified principles: product scope, family organization, task/occurrence lifecycle, recurrence semantics
- Sections added: domestic/family-first product principle; inclusive participation and fair distribution
- Sections removed: none; previous task-centric assumptions are superseded where they conflict with the approved product direction
- Follow-up TODO: confirm the original ratification date
-->
# Organizador Constitution

## Core Principles

### I. Produto doméstico e centrado na família
- O produto MUST atender à organização das rotinas domésticas e familiares; MUST NOT evoluir para um sistema profissional/industrial de gestão de manutenção sem aprovação explícita.
- A experiência MUST ser simples, acessível e adequada a adultos e crianças, respeitando os papéis e permissões de cada membro.
- O objetivo MUST ser facilitar o planejamento, a participação e a distribuição mais justa das responsabilidades domésticas.
- Funcionalidades MUST ter propósito claro para o cotidiano familiar. Complexidade, burocracia, gamificação competitiva e abstrações sem necessidade comprovada MUST ser evitadas.

### II. Domínio e evolução incremental
- A Família MUST ser tratada como organização principal, reunindo membros e espaços de trabalho.
- O conceito de Espaço de trabalho (Workspace) MUST ser mantido; um workspace representa um contexto doméstico e MUST NOT ser renomeado para Ativo.
- O conceito de Tarefa (Task) MUST ser mantido. Uma tarefa recorrente já representa o planejamento da atividade; MUST NOT ser criada uma entidade separada de Plano de manutenção sem requisito aprovado.
- A Ordem de serviço MUST ser gerada diretamente a partir da tarefa, uma ordem por tarefa e data prevista; MUST NOT haver entidade Occurrence intermediária.
- Cada ordem MUST ter seu próprio responsável atual e registrar separadamente quem efetivamente concluiu.
- A ordem MUST preservar uma cópia dos dados descritivos relevantes da tarefa no momento da geração, para que edições posteriores não alterem ordens já geradas.
- Como o projeto ainda não possui uso real nem dados de produção, modelos e migrações antigas MAY ser substituídos ou removidos durante a reestruturação, sem obrigação de preservar dados de desenvolvimento. O esquema e as migrações resultantes MUST permanecer consistentes.

### III. Recorrência e integridade
- O planejamento MUST suportar visões semanais e mensais.
- Recorrências MUST suportar frequências diárias, semanais, mensais e anuais na primeira versão, conforme regras funcionais aprovadas.
- A recorrência MUST seguir calendário fixo ancorado na programação original; a conclusão atrasada de uma ordem MUST NOT deslocar a próxima data prevista.
- A geração de ordens de serviço MUST ser idempotente e evitar duplicidades; uma tarefa MUST gerar no máximo uma ordem para cada data prevista.
- Operações que dependam de múltiplas alterações MUST preservar a integridade dos dados e utilizar transações.
- A reivindicação de uma ordem sem responsável MUST ser atômica, impedindo que duas pessoas a assumam simultaneamente.
- O ciclo inicial de uma ordem MUST utilizar os estados Disponível, Atribuída, Concluída e Cancelada. Um estado separado de Em andamento MUST NOT ser introduzido sem necessidade aprovada.

### IV. Família, participação e autorização
- A Família MUST ser a referência principal de pertencimento e autorização para seus espaços de trabalho e tarefas.
- Todos os membros da família MUST ter acesso e visibilidade a todos os workspaces da família (modelo: uma família, vários espaços compartilhados). MUST NOT haver associação ou restrição de visibilidade por workspace como regra padrão. As ações permitidas em cada workspace MUST ser determinadas pelo papel do membro na família. A matriz exata de papéis e permissões MUST ser especificada antes de implementação.
- A família MUST ter os papéis Administrador, Adulto e Criança. As permissões aprovadas MUST ser respeitadas; permissões ainda não definidas MUST permanecer restritas por padrão.
- O usuário que criar uma família MUST tornar-se seu primeiro Administrador. Administradores MUST poder adicionar membros e atribuir papéis. Toda família MUST manter pelo menos um Administrador.
- Uma conta MUST poder participar de várias famílias, com papel independente em cada participação.
- Crianças MUST possuir e-mail e conta própria para acessar o sistema, com permissões limitadas pelo papel Criança.
- Convites MUST ser enviados por e-mail, permitir criação de conta ou associação de conta existente, possuir prazo de validade e poder ser cancelados ou reenviados por Administradores.
- A exclusão de uma família MUST remover em cascata os dados pertencentes exclusivamente a ela nesta fase inicial; MUST NOT excluir a conta global de um usuário que possa participar de outras famílias. Essa política é provisória e poderá ser reavaliada antes do uso real.
- A participação de crianças MUST ser suportada com permissões adequadas e supervisão compatível com as decisões de produto.
- Autenticação e autorização MUST ser verificadas no servidor, sob o princípio do menor privilégio.
- O sistema MUST usar um modelo de usuário próprio baseado em `AbstractUser`.
- Senhas, tokens e credenciais MUST NOT ser versionados. Informações sensíveis MUST vir de variáveis de ambiente.
- As funcionalidades MUST aplicar proteções contra CSRF, XSS e acessos indevidos.

### V. Arquitetura e simplicidade técnica
- O projeto MUST utilizar Python 3.12 (>=3.12,<3.13), Django 6.1.3, PostgreSQL, Django Templates, HTML e Tailwind CSS, salvo decisão arquitetural aprovada.
- A aplicação MUST adotar arquitetura monolítica modular, separada em aplicações Django.
- As views MUST priorizar Class-Based Views; exceções MUST ter justificativa técnica.
- O projeto MUST utilizar Docker Compose para orquestrar os serviços locais. Celery e Redis poderão ser utilizados para processamento assíncrono quando houver necessidade funcional comprovada.
- Dependências e abstrações MUST ter propósito claro; microsserviços, frontend SPA ou infraestrutura distribuída MUST NOT ser introduzidos sem justificativa e aprovação.

### VI. Qualidade, segurança e proteção de dados
- O código MUST seguir boas práticas de Python e Django, separar regras de negócio da apresentação e evitar duplicação.
- As configurações MUST separar desenvolvimento e produção, e decisões arquiteturais relevantes MUST ser documentadas.
- Ações importantes MUST ser registradas sem incluir informações sensíveis nos logs.
- Arquivos enviados MUST ser validados e seu acesso MUST ser restrito a usuários autorizados.
- Os testes MUST usar pytest e pytest-django; Ruff MUST ser usado para qualidade e padronização.
- A suíte MUST cobrir regras de negócio, permissões, concorrência e integridade dos dados.
- Uma funcionalidade MUST NOT ser considerada concluída sem testes e validações adequados.

## Desenvolvimento assistido por IA e conclusão
- Antes de alterar o sistema, agentes e colaboradores MUST analisar o código existente e compreender o propósito do código que pretendem substituir.
- O trabalho MUST respeitar esta Constitution, a direção do produto e as especificações aprovadas; MUST NOT implementar funcionalidades fora do escopo solicitado.
- Questões marcadas como abertas na documentação MUST ser esclarecidas antes de decisões irreversíveis ou mudanças de modelo.
- Dependências novas MUST ter justificativa. Decisões técnicas relevantes e alterações importantes MUST ser apresentadas e documentadas.
- Ninguém MUST afirmar que testes foram executados sem tê-los executado.
- Uma funcionalidade só estará concluída quando atender aos requisitos aprovados, respeitar esta Constitution, passar pelos testes relevantes e não apresentar regressões conhecidas.

## Governance
Esta Constitution define os princípios obrigatórios do projeto. Alterações MUST ser justificadas, documentadas e revisadas antes da aprovação; devem preservar o propósito doméstico, segurança, qualidade e manutenibilidade.

As versões MUST seguir SemVer: MAJOR para redefinições incompatíveis de princípios; MINOR para novos princípios ou expansão material; PATCH para esclarecimentos sem alteração semântica. Alterações incompatíveis MUST registrar seus impactos e a migração necessária.

**Versão**: 2.2.0 | **Ratificada**: TODO(RATIFICATION_DATE): confirmar a data original de adoção | **Última alteração**: 2026-11-30
