# Organizador

**Uma plataforma doméstica para organizar as rotinas da família, compartilhar responsabilidades e acompanhar o que precisa ser feito em cada espaço de trabalho.**

O Organizador é um projeto autoral em desenvolvimento, criado para ajudar famílias a planejar atividades da casa, distribuir tarefas entre adultos e crianças e acompanhar sua execução. As tarefas podem ser pontuais ou recorrentes, com geração de ordens de serviço em datas previstas e registro de quem ficou responsável e de quem efetivamente realizou a atividade.

O produto tem foco doméstico e familiar. Não pretende ser um sistema profissional/industrial de gestão de manutenção.

> **Direção atual do produto:** consulte [docs/product-direction.md](docs/product-direction.md) antes de propor ou implementar mudanças funcionais. O documento registra os conceitos e decisões aprovados em 30/11/2026, incluindo uma ordem de serviço por tarefa e data prevista, além das questões que ainda precisam ser definidas. O `spec.md` atual é uma especificação anterior e ainda precisa ser consolidado com essa direção; em caso de conflito conceitual, não o utilize isoladamente como fonte de requisitos.

🪧 **Vitrine.Dev** | 
--- | ---
✨ **Nome** | Organizador
🏷️ **Tecnologias** | Python, Django, PostgreSQL, SQLite, HTML, Tailwind CSS, JavaScript, Celery, Redis, Docker, pytest
🚀 **Demonstração** | [Acessar aplicação publicada no Render](https://organizador-demo.onrender.com) · [Código-fonte no GitHub](https://github.com/CarolMaini/sistema-tarefas)
🔥 **Desafio** | Projeto autoral

## 🔨 Funcionalidades do projeto

O projeto está em desenvolvimento incremental. Os itens abaixo distinguem funcionalidades já implementadas no código das que ainda estão em evolução ou planejamento.

| Funcionalidade | Estado atual |
|---|---|
| Cadastro, autenticação por e-mail e senha e redefinição de senha | Implementada |
| Login social com Google | Configurado; depende de credenciais OAuth e homologação |
| Espaços de trabalho, membros e papéis | Parcialmente implementada; o modelo familiar está em definição |
| Criação de tarefas e atribuição de responsáveis às ocorrências | Parcialmente implementada; o domínio de ordem de serviço será consolidado |
| Recorrências semanais, quinzenais e mensais | Implementada no código; regras finais de calendário fixo precisam ser confrontadas com a implementação |
| Geração de ordens de serviço e calendário mensal | Implementada no código; validação funcional em andamento |
| Registro de execução, horários, comentários e anexos | Parcialmente implementada |
| Auditoria de alterações | Parcialmente implementada |
| Central de notificações e envio assíncrono de e-mails | Planejada |

## 🚀 Demonstração pública

A aplicação está publicada no Render em [organizador-demo.onrender.com](https://organizador-demo.onrender.com). A publicação é mantida separadamente na branch `render`, que contém o Blueprint `render.yaml` e a configuração específica do ambiente demonstrativo.

A demonstração oferece acesso pelo botão **Entrar como visitante**, com dados compartilhados de exemplo e bloqueio de operações de escrita para proteger a experiência dos visitantes. A branch `main` permanece como linha principal de desenvolvimento.

> O ambiente publicado é destinado à demonstração e avaliação do projeto. Não utilize dados pessoais, confidenciais ou informações reais. A publicação pública não significa homologação para operação produtiva com usuários e dados reais.

## ✔️ Técnicas e tecnologias utilizadas

- **Python 3.12** — linguagem principal.
- **Django 6.1.3** — framework web e organização da aplicação.
- **PostgreSQL** — banco de dados principal previsto para produção.
- **SQLite** — banco utilizado no desenvolvimento local.
- **Django Templates, HTML e Tailwind CSS** — camada de apresentação.
- **JavaScript** — interações pontuais no front-end.
- **Django Allauth** — autenticação e integração com login social.
- **Celery e Redis** — infraestrutura preparada para processamento assíncrono e tarefas agendadas.
- **Docker Compose** — orquestração do ambiente local.
- **pytest e pytest-django** — testes automatizados.
- **Ruff** — análise estática e padronização do código.
- **GitHub Actions** — automação de verificações de qualidade.

A arquitetura segue o modelo de monólito modular Django, com separação de responsabilidades por aplicações:

- `accounts`: identidade e autenticação.
- `access`: permissões e controle de acesso.
- `workspaces`: espaços de trabalho.
- `tasks`: tarefas.
- `scheduling`: recorrências e geração de ordens de serviço (uma por tarefa e data prevista).
- `notifications`: notificações.
- `audit`: registros de auditoria.
- `dashboard`: visão geral e acompanhamento.

## 🧪 Destaques técnicos

Além das telas e dos fluxos de organização, o projeto inclui decisões de engenharia que podem ser exploradas no código e nos testes automatizados:

- **Recorrências idempotentes:** geração de ordens de serviço semanais, quinzenais e mensais, com proteção contra duplicidade e cobertura de limites de calendário, incluindo virada de ano e ano bissexto.
- **Regras de autorização por espaço:** validação de pertencimento e papel do usuário, com bloqueio de acesso e atribuições para contas inativas. Essas regras descrevem o modelo atual e serão revistas com a introdução da organização familiar.
- **Execução rastreável:** registro de execuções por responsável, preservação do histórico e eventos de auditoria em operações relevantes.
- **Validação de arquivos:** restrição de formatos e tamanho dos anexos, nomes de armazenamento aleatórios e download protegido por autenticação e autorização.
- **Validação no nível do modelo:** regras de integridade executadas também em gravações diretas pelo ORM, com testes para cenários inválidos e legados.
- **Integração contínua:** GitHub Actions executa Ruff, verificações do Django, validação das configurações de produção, conferência de migrações, testes automatizados, build Docker e smoke test do container.
- **Manutenção de dependências:** Dependabot configurado para verificações semanais de Python, Docker e GitHub Actions.

Consulte [docs/product-direction.md](docs/product-direction.md) para a direção funcional e [docs/architecture.md](docs/architecture.md), [docs/security.md](docs/security.md) e [docs/authorization.md](docs/authorization.md) para conhecer a arquitetura, os controles e as decisões técnicas atuais.

> Os itens acima descrevem mecanismos presentes no código e cobertos por verificações automatizadas; não significam que a aplicação esteja hospedada ou homologada como serviço de produção.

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

Com o arquivo `.env` configurado, execute:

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

Para habilitar o login com Google, configure `GOOGLE_OAUTH_CLIENT_ID` e `GOOGLE_OAUTH_CLIENT_SECRET` no arquivo `.env`, além da URL de callback `/accounts/google/login/callback/` no cliente OAuth. Sem essas credenciais, a autenticação por e-mail e senha continua disponível.

## 📚 Documentação e próximos passos

- [Direção do produto e conceitos de domínio](docs/product-direction.md): referência funcional atual, decisões aprovadas e questões em aberto.
- [Constitution do Spec Kit](.specify/memory/constitution.md): princípios obrigatórios de produto e engenharia.
- [Especificação anterior](spec.md): documento legado que será revisado e consolidado com a direção atual.
- A pasta `docs/` contém documentação técnica e operacional complementar.

A demonstração pública está disponível no Render, enquanto a preparação para uma operação de produção com dados reais continua sujeita a validações funcionais e operacionais, revisão de segurança, monitoramento e testes de restauração de backups. Funcionalidades identificadas como parciais ou planejadas não devem ser consideradas integralmente disponíveis.

---

#vitrinedev
