# Organizador

**Uma plataforma doméstica para organizar as rotinas da família, compartilhar responsabilidades e acompanhar o que precisa ser feito em cada espaço de trabalho.**

O Organizador é um projeto autoral em desenvolvimento, criado para ajudar famílias a planejar atividades da casa, distribuir tarefas entre adultos e crianças e acompanhar sua execução. As tarefas podem ser pontuais ou recorrentes, com geração de ordens de serviço em datas previstas e registro de quem ficou responsável e de quem efetivamente realizou a atividade.

O produto tem foco doméstico e familiar. Não pretende ser um sistema profissional/industrial de gestão de manutenção.

> **Direção atual do produto:** consulte [docs/product-direction.md](docs/product-direction.md) antes de propor ou implementar mudanças funcionais. Para conhecer o estado técnico legado, as dependências afetadas e a estratégia de refatoração aprovada, consulte [docs/refactoring-assessment.md](docs/refactoring-assessment.md). A implementação está em transição para o domínio familiar; descrições de funcionalidades atuais não devem ser interpretadas automaticamente como requisitos do novo domínio.

🪧 **Vitrine.Dev** | 
--- | ---
✨ **Nome** | Organizador
🏷️ **Tecnologias** | Python, Django, PostgreSQL, SQLite, HTML, Tailwind CSS, JavaScript, Celery, Redis, Docker, pytest
🚀 **Demonstração** | [Acessar aplicação publicada no Render](https://organizador-demo.onrender.com) · [Código-fonte no GitHub](https://github.com/CarolMaini/sistema-tarefas)
🔥 **Desafio** | Projeto autoral

## 🔨 Funcionalidades e estado do projeto

O projeto está em refatoração do domínio. A implementação legada contém partes dos fluxos abaixo, mas eles serão adaptados ao modelo familiar antes de serem considerados a experiência funcional-alvo.

| Área | Estado |
|---|---|
| Cadastro e autenticação por e-mail/senha | Implementados na base atual; a fundação accounts.User será preservada |
| Login social com Google | Configurado; depende de credenciais OAuth e homologação |
| Família, membros, papéis e convites | Direção funcional aprovada; implementação pendente |
| Workspaces familiares | Implementação atual baseada em proprietário/membership local; será substituída |
| Tasks e recorrência | Implementação atual usa regras e frequências legadas; será adaptada |
| WorkOrders | Modelo-alvo aprovado; substituirá TaskOccurrence/TaskAssignment |
| Execução e anexos | Há implementação legada; precisa ser adaptada para separar responsável e executor |
| Calendário e distribuição familiar | Requisitos aprovados; interfaces consolidadas ainda pendentes |
| Auditoria | Implementada parcialmente e vinculada ao modelo legado; será adaptada |
| Notificações | Estrutura inicial; entrega ao usuário permanece planejada/incompleta |

## 🚀 Demonstração pública

A aplicação está publicada no Render em [organizador-demo.onrender.com](https://organizador-demo.onrender.com). A publicação existente é destinada à demonstração e não representa a versão-alvo da refatoração em andamento.

A demonstração oferece acesso pelo botão **Entrar como visitante**, com dados compartilhados de exemplo e bloqueio de operações de escrita para proteger a experiência dos visitantes. A branch main é a linha principal de desenvolvimento. Ao término da refatoração, a publicação será preparada novamente a partir da main, reaproveitando o Blueprint e os recursos de infraestrutura que continuarem pertinentes.

> O ambiente publicado é destinado à demonstração e avaliação do projeto. Não utilize dados pessoais, confidenciais ou informações reais. A publicação pública não significa homologação para operação produtiva com usuários e dados reais.

## ✔️ Técnicas e tecnologias utilizadas

- **Python 3.12** — linguagem principal.
- **Django 6.1.3** — framework web e organização da aplicação.
- **PostgreSQL** — banco de dados principal previsto para produção.
- **SQLite** — banco utilizado no desenvolvimento local/testes.
- **Django Templates, HTML e Tailwind CSS** — camada de apresentação.
- **JavaScript** — interações pontuais no front-end.
- **Django Allauth** — autenticação e integração com login social.
- **Celery e Redis** — infraestrutura preparada para processamento assíncrono e tarefas agendadas.
- **Docker Compose** — orquestração do ambiente local.
- **pytest e pytest-django** — testes automatizados.
- **Ruff** — análise estática e padronização do código.
- **GitHub Actions** — automação de verificações de qualidade.

A arquitetura segue o modelo de monólito modular Django. A estrutura atual e a direção arquitetural estão descritas em [docs/architecture.md](docs/architecture.md).

## 🧪 Engenharia e qualidade

A CI está configurada para executar Ruff, verificações do Django, validação das configurações de produção, conferência de migrações, testes automatizados, build Docker e smoke test do container. Isso descreve a configuração versionada; não significa que essas validações tenham sido executadas durante o diagnóstico da refatoração.

O diagnóstico técnico identificou dependências entre WorkspaceMembership, TaskOccurrence, TaskAssignment e TaskExecution em views, formulários, templates, dashboard, auditoria e demonstração. A estratégia aprovada é reconstruir as migrações dos domínios afetados, manter accounts.User como fundação e migrar para Família, WorkOrder e autorização por papel familiar. Nenhum reset de banco deve ocorrer antes de a nova estrutura estar pronta e aprovada.

Consulte [docs/refactoring-assessment.md](docs/refactoring-assessment.md) para o inventário e plano técnico, [docs/product-direction.md](docs/product-direction.md) para decisões funcionais, [docs/architecture.md](docs/architecture.md) para arquitetura, [docs/authorization.md](docs/authorization.md) para permissões e [docs/recurrence-rules.md](docs/recurrence-rules.md) para recorrência.

## 📁 Acesso ao projeto

O código-fonte está disponível publicamente no GitHub:

[CarolMaini/sistema-tarefas](https://github.com/CarolMaini/sistema-tarefas)

## 🛠️ Abrir e rodar o projeto

### Requisitos

- Python 3.12
- pip
- Docker e Docker Compose (opcionais para executar os serviços auxiliares)

### Execução local

1. Clone o repositório e entre na pasta do projeto:

   ```bash
   git clone https://github.com/CarolMaini/sistema-tarefas.git
   cd sistema-tarefas
   ```

2. Crie e ative um ambiente virtual:

   ```bash
   python -m venv .venv
   # Linux/macOS
   source .venv/bin/activate
   # Windows PowerShell
   .venv\Scripts\Activate.ps1
   ```

3. Instale as dependências:

   ```bash
   python -m pip install --upgrade pip
   python -m pip install -e ".[dev]"
   ```

4. Copie o arquivo de exemplo de ambiente e ajuste as variáveis necessárias:

   ```bash
   cp .env.example .env
   ```

   No Windows, utilize `copy .env.example .env`.

5. Aplique as migrações e inicie o servidor:

   ```bash
   python src/manage.py migrate
   python src/manage.py runserver
   ```

6. Acesse [http://127.0.0.1:8000](http://127.0.0.1:8000).

### Execução com Docker Compose

Com o arquivo .env configurado, execute:

```bash
docker compose up --build
```

O ambiente define serviços para Django, PostgreSQL, Redis, Celery Worker e Celery Beat.

### Testes e qualidade

Execute os testes automatizados:

```bash
pytest
```

Verifique a qualidade e a configuração do Django:

```bash
ruff check .
python src/manage.py check
```

### Configuração opcional do Google

Para habilitar o login com Google, configure GOOGLE_OAUTH_CLIENT_ID e GOOGLE_OAUTH_CLIENT_SECRET no arquivo .env, além da URL de callback /accounts/google/login/callback/ no cliente OAuth. Sem essas credenciais, a autenticação por e-mail e senha continua disponível.

## 📚 Documentação

- [Direção do produto e conceitos de domínio](docs/product-direction.md): decisões funcionais aprovadas e questões em aberto.
- [Diagnóstico técnico e estratégia de refatoração](docs/refactoring-assessment.md): inventário do legado, dependências, riscos e plano aprovado.
- [Arquitetura](docs/architecture.md): estrutura atual e direção arquitetural.
- [Autorização](docs/authorization.md): modelo legado e matriz de permissões familiares aprovada.
- [Recorrência](docs/recurrence-rules.md): implementação legada e regras-alvo.
- [Implantação](docs/deployment.md): configuração operacional.
- [Constitution do Spec Kit](.specify/memory/constitution.md): princípios obrigatórios de produto e engenharia.
- [Especificação anterior](spec.md): documento legado que será revisado e consolidado com a direção atual.

A demonstração pública continua sujeita a limitações funcionais e operacionais. A preparação para uma operação de produção com dados reais depende de validações funcionais, revisão de segurança, monitoramento e testes de restauração de backups.

---

#vitrinedev
