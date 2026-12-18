<div align="center">

<img width="2560" height="1280" alt="camplana-banner" src="https://github.com/user-attachments/assets/7e930f87-d8a6-44b0-9b31-47d0e881f850" />

---

<a href="#overview">Overview</a> | 
<a href="#features">Features</a> | 
<a href="#architecture">Architecture</a> | 
<a href="#tech-stack">Tech Stack</a> | 
<a href="#my-contribution">My Contribution</a> | 
<a href="#contributors">Contributors</a> | 
<a href="#technical-highlights">Technical Highlights</a> | 
<a href="#getting-started">Getting Started</a> | 
<a href="#project-structure">Project Structure</a> | 
<a href="#development-journey">Development Journey</a> | 
<a href="#documentation-resources">Documentation & Resources</a> | 
<a href="#license">License</a>

</div>

# :mag_right: Overview  <a id="overview"></a>

## 🤝 Project Context
**Camplana** was developed as part of a collaborative software engineering initiative involving students from Fatec Professor Jessen Vidal, faculty advisors, and Dom Rock as the industry partner.

The project was built around a real-world business challenge proposed by Dom Rock, combining academic collaboration with practical software development, industry requirements, and modern engineering practices.

This collaboration provided an opportunity to design and implement a full-stack solution using distributed services, Generative AI, and financial simulation techniques.

> Industry Partner: <a href='https://www.domrock.net/'> Dom Rock :blue_heart:</a> 

> Academic Institution: Fatec Professor Jessen Vidal

> Faculty Advisors: <a href='http://lattes.cnpq.br/9441903297380731'> José Walmir Gonçalves Duque</a> and <a href='http://lattes.cnpq.br/3238411230371891'>Cláudio Etelvino de Lima </a>

## The Business Problem
Companies operate with constantly changing business rules driven by new products, pricing updates, sales campaigns, and agreements with partners and suppliers.

However, these rules are often poorly documented and managed, making them difficult to maintain, track, and apply consistently.

This can lead to operational inconsistencies, conflicting business rules, dependency on undocumented knowledge, and limited financial visibility.

## The Challenge
Build an intelligent business rule management platform capable of interpreting, organizing, analyzing, and simulating business rules using Generative AI.

The main challenge was ensuring that AI-generated business rules could be translated into reliable, executable, and auditable financial calculations.

## The Solution
**Camplana** is an AI-powered commission management and simulation platform. Through Lana, its intelligent AI assistant, managers can describe commission campaigns using natural language, review extracted parameters, and simulate their financial impact using Dom Rock's historical sales and HR data.

**No financial calculations are performed directly by the LLM.**

Lana interprets business requirements and generates Python code representing the commission rules. This code runs in an isolated subprocess, and its results are validated against deterministic calculations. The baseline commission, without the campaign, is also calculated programmatically.

This approach combines the flexibility of Generative AI with the reliability and traceability of deterministic financial computations.

## User Workflow
* **Natural Language Input:** The manager describes the campaign through the chat interface.
Example: "All sales from November 24, 2025, to November 30, 2025, will receive an additional 1% commission for Black Friday, across all brands and job roles, except managers (job role 150)."
* **Parameter Extraction and Review:** Lana extracts campaign parameters, including the period, commission increase, eligible brands, job roles, targets, and budget. Missing information is requested rather than automatically assumed. Managers can review and edit all parameters.
* **Campaign Simulation:** After confirmation, Lana generates the Python code representing the business rule, executes it against historical sales data, and validates the results.
* **Explainable Results:** The platform presents additional campaign costs, budget compliance, affected employees, cost distribution by brand, job role and store, alternative scenarios, and the Python code used in the calculation.

## Simulation Methodology
The platform performs historical backtesting using sales data from July to December 2025.

Campaign rules are applied to historical transactions, and the resulting commission costs are compared against the baseline scenario, representing commissions without the campaign.

This allows managers to evaluate financial implications before implementing a campaign.

---

# :key: Features <a id="features"></a>

## 🤖 AI-Powered Business Rule Assistant
* Natural language interaction with Lana.
* Automatic extraction of campaign parameters.
* Context-aware clarification requests.
* AI-generated executable Python business rules.

## 💰 Financial Simulation
* Historical commission backtesting.
* Baseline commission calculation.
* Campaign cost estimation.
* Budget compliance analysis.
* Alternative scenario simulation.

## 📊 Explainability & Analytics
* Financial impact breakdown by brand, job role, and store.
* Affected employee identification.
* Generated Python code visualization.
* Historical deviation detection.
* Automated campaign insights.

## 🔐 User & Access Management
* JWT-based authentication.
* Role-based access control (Admin, Manager, Supervisor).
* User management.
* Profile management.

## ✅ Approval Workflow
* Campaign approval and rejection.
* Justification requirements for rejected requests.
* Employee and HR data correction requests.
* Supervisor review and approval queue.
* Request status tracking and notifications.

## 📝 Auditability
* Edit and approval history.
* Campaign status tracking.
* Traceable business rule changes.
* Simulation execution history.

# :wrench: Architecture <a id="architecture"></a>

```text
Browser ──> Frontend (Vite, proxy /backend) ──> Backend Spring (/api/chat, /api/simulacoes)
                                                       │
                           ┌───────────────────────────┴───────────────────────────┐
                           │ gRPC (50051: IAService)       HTTP (8000: /simulacao) │
                           ▼                                                       ▼
                                      Lana (FastAPI + gRPC) ──> PostgreSQL
                                                 │              (read-only)
                                                 ▼
                                            Python code
```

**Camplana follows a distributed architecture composed of three main application services and a PostgreSQL database.**

## Frontend — Vue.js

Responsible for the user interface, including:
* AI chat interface.
* Campaign configuration and parameter review.
* Simulation results and financial analytics.
* User management and approval workflows.

## Backend — Spring Boot
Acts as the main application entry point and business layer:
* REST API endpoints.
* JWT authentication and authorization.
* User and campaign management.
* Data import and persistence.
* Communication with Lana through gRPC and HTTP.

## AI Service — Lana (FastAPI + LangGraph)
Responsible for AI-powered business rule interpretation and simulation orchestration:
* Natural language processing.
* Campaign parameter extraction.
* Context management and agent workflows.
* Python code generation.
* Isolated execution and deterministic result validation.
* Financial analysis and explainability.
* Database — PostgreSQL

Stores application data, including users, historical sales, HR records, campaigns, simulations, and audit logs.

The Lana service accesses the database through a dedicated read-only database role.
<br> More info in: [Documentação de Arquitetura](docs/arquitetura.md).

# :computer: Tech Stack <a id="tech-stack"></a>

<div align="center">

![Vue.js](https://img.shields.io/badge/vue.js-00b4f1.svg?style=for-the-badge&logo=vuedotjs&logoColor=white)
![Spring Boot](https://img.shields.io/badge/spring_boot-00b4f1.svg?style=for-the-badge&logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/java-00b4f1.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-00b4f1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-00b4f1?style=for-the-badge&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/python-00b4f1.svg?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/fastapi-00b4f1.svg?style=for-the-badge&logo=fastapi&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-00b4f1?style=for-the-badge&logo=grpc&logoColor=white)
![LangGraph](https://img.shields.io/badge/langgraph-00b4f1?style=for-the-badge&logo=langgraph&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-00b4f1?style=for-the-badge&logo=openrouter&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-00b4f1?style=for-the-badge&logo=groq&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-00b4f1?style=for-the-badge&logo=googlegemini&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-00b4f1?style=for-the-badge&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-00b4f1?style=for-the-badge&logo=render&logoColor=white)
![Jira](https://img.shields.io/badge/jira-00b4f1.svg?style=for-the-badge&logo=jira&logoColor=white)
![Figma](https://img.shields.io/badge/figma-00b4f1.svg?style=for-the-badge&logo=figma&logoColor=white)

</div>

# :purple_heart: My Contribution <a id="my-contribution"></a>
My contributions focused on backend integration, AI agent reliability, deployment infrastructure, and AI governance.

* **Backend–AI Communication Architecture:** Designed and implemented gRPC communication between the Spring Boot backend and the Lana AI service, establishing a structured service-to-service integration layer.
* **AI Agent Guardrails:** Implemented conversational guardrails for greetings and farewell messages, avoiding unnecessary LLM invocations and improving the interaction flow.
* **Deployment & Infrastructure:** Contributed to the deployment and staging environment using cloud platforms such as Vercel and Render, working within free-tier infrastructure constraints.
* **AI Governance:** Created AI governance documentation addressing agent behavior, operational boundaries, and reliability considerations.

# :bomb: Contributors <a id="contributors"></a>

**Camplana** was developed collaboratively by a student team, following an agile development workflow.

The team was organized around Scrum roles and software development responsibilities, with contributions spanning frontend, backend, AI engineering, infrastructure, and project coordination.
<div align="center"> 
<table> 
<tr> 
<td align="center" width="180px"> <img src="https://github.com/luanaapms.png" width="80px" alt="Luana Souza"/><br> <b>Luana Souza</b><br> Scrum Master<br> 
<a href="https://github.com/luanaapms"> <img src="https://img.shields.io/badge/GitHub-0b192c?style=flat&logo=github&logoColor=white" alt="GitHub"/> </a> </td>

<td align="center" width="180px"> <img src="https://github.com/Leonardo-dSouza.png" width="80px" alt="Leonardo Cristiano"/><br> <b>Leonardo Cristiano</b><br> Product Owner <br> <a href="https://github.com/Leonardo-dSouza"> <img src="https://img.shields.io/badge/GitHub-0b192c?style=flat&logo=github&logoColor=white" alt="GitHub"/> </a> </td>

<td align="center" width="180px"> <img src="https://github.com/Doryumi.png" width="80px" alt="Vanessa da Costa"/><br> <b>Vanessa da Costa</b><br> Dev Team <br> <a href="https://github.com/Doryumi"> <img src="https://img.shields.io/badge/GitHub-0b192c?style=flat&logo=github&logoColor=white" alt="GitHub"/> </a> </td>

<td align="center" width="180px"> <img src="https://github.com/henrySilverIX.png" width="80px" alt="Henrique Tadeu"/><br> <b>Henrique Tadeu</b><br> Dev Team<br> <a href="https://github.com/henrySilverIX"> <img src="https://img.shields.io/badge/GitHub-0b192c?style=flat&logo=github&logoColor=white" alt="GitHub"/> </a> </td>

</tr> 
<tr> 
<td align="center" width="180px"> <img src="https://github.com/EstupendoG.png" width="80px" alt="Rafael Gonçalves"/><br> <b>Rafael Gonçalves</b><br> Dev Team<br> 
<a href="https://github.com/EstupendoG"> <img src="https://img.shields.io/badge/GitHub-0b192c?style=flat&logo=github&logoColor=white" alt="GitHub"/> </a> </td>

<td align="center" width="180px"> <img src="https://github.com/raphaelamonteiro.png" width="80px" alt="Raphaela Monteiro"/><br> <b>Raphaela Monteiro (me)</b><br> Dev Team<br> 
<a href="https://github.com/raphaelamonteiro"> <img src="https://img.shields.io/badge/GitHub-0b192c?style=flat&logo=github&logoColor=white" alt="GitHub"/> </a> </td>

<td align="center" width="180px"> <img src="https://github.com/ramonads42.png" width="80px" alt="Ramon Amorim da Silva"/><br> <b>Ramon Amorim</b><br> Dev Team<br> <a href="https://github.com/ramonads42"> <img src="https://img.shields.io/badge/GitHub-0b192c?style=flat&logo=github&logoColor=white" alt="GitHub"/> </a> </td>

<td align="center" width="180px"> <img src="https://github.com/victorrgodoy.png" width="80px" alt="Victor Godoy"/><br> <b>Victor Godoy</b><br> Dev Team<br> <a href="https://github.com/victorrgodoy"> <img src="https://img.shields.io/badge/GitHub-0b192c?style=flat&logo=github&logoColor=white" alt="GitHub"/> </a> </td> 
</tr> 
</table> 
</div>

# :bulb: Technical Highlights <a id="technical-highlights"></a>

### Deterministic Financial Calculations
LLMs are not responsible for producing financial results. They generate executable Python rules, while calculations are performed programmatically and validated against deterministic results.

### Isolated Code Execution
AI-generated business rules run in isolated subprocesses, separating generated logic from the main application execution flow.

### Distributed Service Communication
The Spring Boot backend communicates with the Lana AI service through gRPC for chat interactions and HTTP for simulation requests.

### Database Access Isolation
The Lana service uses a dedicated read-only PostgreSQL role, with SQL safeguards and query row limits to restrict database access.

### AI Provider Flexibility
The AI service supports multiple providers, including Gemini, OpenRouter, and Groq, with configurable fallback models.

### Role-Based Access Control
The platform implements role-based permissions for administrators, sales managers, and supervisors, separating operational responsibilities and approval workflows.

### Auditable AI Workflows
Generated Python code, simulation outputs, campaign changes, and approval history provide visibility into how business rules are interpreted and executed.

# :seedling: Getting Started <a id="getting-started"></a>

### Pré-requisitos

- Git;
- Docker com Compose v2;
- Uma chave de API (Gemini, OpenRouter ou Groq) para a Lana.

Não é preciso instalar Java, Node ou Python: tudo roda em containers.

## 🚀 Demo da Sprint 3 em um comando

Para apresentar a Sprint 3 com ambiente pronto, banco populado e sementes preparadas:

```bash
git clone --recurse-submodules https://github.com/codedontblow/domrock-camplana
cd domrock-camplana
cp .env.example .env    # preencha AI_PROVIDER, AI_MODEL e a chave
./scripts/start-demo.sh
```

### O que o script faz
1. **Pré-requisitos:** confere `git`, `docker`, `docker compose` (v2), `curl`, `python3` e o serviço Docker ativo.
2. **Submódulos:** inicializa submódulos vazios (`DomRock-Backend`, `DomRock-Frontend`, `DomRock-Lana`) nas versões fixadas.
3. **Ambiente:** valida variáveis do `.env` (`AI_PROVIDER`, `AI_MODEL` e a chave de API correspondente).
4. **Portas:** verifica disponibilidade das portas do host (`5173`, `8080`, `8000`, `50051`, `5432`) sem colidir com outros serviços.
5. **Containers:** sobe os serviços via `docker compose up -d --build`.
6. **Prontidão:** aguarda a inicialização do Backend, Lana e Frontend com limites de tempo e diagnósticos claros.
7. **Carga de dados e seeds:** importa o dataset e intercorrências (se base vazia) e aplica `seed-demo.sql` e `seed-demo-solicitacoes.sql`.
8. **Conferência final:** valida autenticação dos usuários (`gabriela`, `sergio`, `ana`, `paulo`), fila de correções e chamada real à Lana.

- **Tempo estimado:** numa máquina nova, de 10 a 15 minutos (download das imagens, dependências do Maven, do pip e do npm, modelo de embedding da Lana e importação das bases). Com o build em cache, cerca de 3 minutos com `--reset` e segundos sem ele.
- **Rode no dia anterior** na máquina da apresentação: o build precisa de internet. No dia, a internet só é usada pela IA. Se a IA falhar na hora, a fila do Sérgio já tem 2 pedidos de exemplo (plano B).
- **Opções disponíveis:**
  - `--reset`: reinicia o banco da demo do zero (solicita confirmação antes de executar `docker compose down -v`).
  - `--sem-teste-lana`: pula o teste de invocação em tempo real do agente Lana na etapa de conferência final.

### 3 Problemas mais prováveis e soluções
1. **Porta já em uso no host:** o script identifica a porta em conflito e indica o que fazer. Basta alterar a porta no `.env` (ex.: `POSTGRES_HOST_PORT=5433`, `BACKEND_HOST_PORT=8081`, `LANA_HOST_PORT=8001`, `LANA_GRPC_HOST_PORT=50052`, `FRONTEND_HOST_PORT=5174`) e executar `./scripts/start-demo.sh` novamente. Também dá para passar só na linha de comando, sem editar o `.env`: `POSTGRES_HOST_PORT=5433 ./scripts/start-demo.sh`.
2. **Cota da IA estourada (HTTP 429) ou chave inválida:** o script emite aviso destacado sem interromper os serviços. No `.env`, altere o provedor/modelo (ex.: `AI_PROVIDER=GROQ` com `GROQ_API_KEY`) ou configure modelos de reserva em `AI_FALLBACKS`.
3. **Docker inativo ou sem permissão:** certifique-se de que o daemon do Docker está rodando (`sudo systemctl start docker` ou Docker Desktop) e que seu usuário possui permissões para executar comandos Docker (`sudo usermod -aG docker $USER`).

### Roteiro da Demo da Sprint 3
- **1. Gabriela pede no chat (GERENTE - `gabriela@camplana.com.br` / `123456`):**
  - Solicita correção cadastral: *"A MATRIC-38 foi transferida da loja 33 para a loja 8 em outubro de 2025; foi transferência a pedido da regional"*.
  - Solicita intercorrência de RH: *"A MATRIC-12 vai tirar férias de 01/12/2025 a 15/12/2025, férias programadas"*.
  - Revisa o cartão gerado pela Lana e clica em **Confirmar**.
- **2. Sérgio avalia na fila (SUPERVISOR - `sergio@camplana.com.br` / `123456`):**
  - Abre **Solicitações** (`/solicitacoes`), visualiza os pedidos com a indicação *"aberta pela Lana a pedido de Gabriela"*.
  - Tenta reprovar sem justificativa para demonstrar a validação de justificativa obrigatória; em seguida, reprova preenchendo a justificativa.
  - Aprova o outro pedido e confira a aplicação da alteração na base.
- **3. Gabriela confere o status:**
  - Em **Meus pedidos**, confere o andamento das solicitações aprovada e reprovada.

---

### 1. Clonar com os submódulos

```bash
git clone --recurse-submodules https://github.com/codedontblow/domrock-camplana
cd domrock-camplana
git submodule update --init --remote   # garante a branch develop
```

Para atualizar depois (novos commits na branch): `git submodule update --remote`.

### 2. Configurar as variáveis

```bash
cp .env.example .env
```

| Variável | Exemplo | Para quê |
| --- | --- | --- |
| `AI_PROVIDER` | `GEMINI` | `GEMINI`, `OPENROUTER` ou `GROQ` |
| `AI_MODEL` | `gemini-3.5-flash-lite` | Modelo usado pela Lana |
| `GEMINI_API_KEY` | `...` | Chave do provedor escolhido |
| `OPENROUTER_API_KEY` / `GROQ_API_KEY` | `...` | Chaves dos provedores de reserva (opcionais) |
| `AI_FALLBACKS` | `GEMINI:gemini-3.1-flash-lite,GROQ:openai/gpt-oss-120b` | Reserva em ordem se o principal falhar (cota 429, fora do ar). Provedor sem chave é ignorado |
| `AI_TIMEOUT_S` | `100` | Segundos por modelo antes de passar ao próximo (gRPC do chat corta em 100s) |
| `DB_USERNAME` / `DB_PASSWORD` | `postgres` / `postgres` | Banco local |
| `LANA_DB_PASSWORD` | `lana_leitura` | Senha do papel somente leitura da Lana (criado pelo Flyway) |
| `JWT_SECRET` | `camplana-segredo-jwt-desenvolvimento-sprint-2-2026` | Chave secreta para assinatura dos tokens JWT da API |
| `GRPC_LANA_HOST` / `GRPC_LANA_PORT` | `lana` / `50051` | Host e porta do serviço gRPC da Lana (comunicação backend -> Lana) |

### 3. Subir tudo

```bash
docker compose up -d --build
```

### 4. Carregar as bases (só na primeira vez)

```bash
./scripts/importar-dataset.sh
```

Pode rodar logo depois do `docker compose up`: o script espera o backend terminar de subir e então envia RH, vendas e % de comissão de jul a dez/2025 para `POST /api/importacao` (leva cerca de 2 minutos). Os dados ficam no volume do Postgres, então não é preciso importar de novo ao reiniciar os containers. Se trocou a porta do backend, passe o endereço: `./scripts/importar-dataset.sh http://localhost:8081`. No Windows, rode pelo Git Bash ou WSL.

### 5. Acessar

| Serviço | Endereço |
| --- | --- |
| Aplicação | http://localhost:5173 (sem login redireciona para `/login`) |
| Backend (Spring) | http://localhost:8080 |
| Lana (FastAPI, Swagger em `/docs`) | http://localhost:8000/docs |
| Lana (gRPC) | `localhost:50051` |
| PostgreSQL | `localhost:5432` |

Se alguma porta já estiver em uso, troque no `.env` (`FRONTEND_HOST_PORT`, `BACKEND_HOST_PORT`, `LANA_HOST_PORT`, `LANA_GRPC_HOST_PORT`, `POSTGRES_HOST_PORT`).

#### Primeiro acesso

O acesso ao sistema exige autenticação (JWT). Os usuários iniciais são criados automaticamente pela migração Flyway do backend (`V4__add_ativo_e_seed_usuarios.sql`), todos com a senha padrão `123456`:

- **Administrador (`ADMIN`):** `ana@camplana.com.br` — gestão de usuários em `/admin`;
- **Gerente de Vendas (`GERENTE`):** `gabriela@camplana.com.br` — criação e simulação de regras;
- **Supervisor de Vendas (`SUPERVISOR`):** `sergio@camplana.com.br` e `silvia@camplana.com.br` — aprovação e simulação de regras, importação de bases.

*(Opcional)* Para popular o banco com campanhas, simulações e histórico para demonstração, execute:
```bash
./scripts/seed-demo.sh
```

# :bulb: Project Structure <a id="project-structure"></a>
**Camplana** is organized as a multi-service repository that integrates three independent applications through Git submodules, all pointing to the integration branch (develop), as defined in .gitmodules.

```text
domrock-camplana/
├── assets/                     # README images and project roadmap
├── DomRock-Frontend/           # Frontend: chat, campaign dashboard and analytics (Vue 3 + Vite + Pinia)
├── DomRock-Backend/            # Backend: REST API, data import and user management (Spring Boot + PostgreSQL)
│   └── docs/domrock-dataset/   # Dom Rock datasets: HR, sales and commission rates (Jul–Dec 2025)
├── DomRock-Lana/               # AI service: agent workflows, code generation and simulation (FastAPI + LangGraph)
├── docs/                       # Architecture, development guidelines and user documentation
├── scripts/
│   ├── importar-dataset.sh          # Imports historical datasets through the backend API
│   ├── importar-intercorrencias.sh  # Processes HR events and generates pending-record reports
│   ├── intercorrencias.sql          # SQL commands and HR event classification rules
│   ├── seed-demo.sh                 # Prepares the database with demo data and campaign history
│   └── seed-demo.sql                # Demo records for campaigns, simulations and audit logs
├── docker-compose.yml               # Orchestrates PostgreSQL and all application services
├── .env.example                     # Environment variable template
├── README.md
└── LICENSE
```
Each application is maintained in its own repository and included as a Git submodule, allowing independent development while keeping the overall system integrated.

# :checkered_flag: Development Journey <a id="development-journey"></a>
<img width="1920" height="1080" alt="roadmap" src="https://github.com/user-attachments/assets/236de6db-b802-480a-8275-9adfd19846dd" />

# :bookmark_tabs: Documentation & Resources <a id="documentation-resources"></a>

Toda a documentação complementar do projeto permanece versionada no diretório `docs/`.
- [Checklist de Definition of Ready (DoR)](docs/backlogs/DoR.md)
- [Checklist de Definition of Done (DoD)](docs/backlogs/DoD.md)
- [Estratégia de Branch](docs/estrategia-branch.md)
- [Padrões de Commit](docs/padrao-commit.md)
- [Manual do Usuário](docs/guias/manual-usuario.md)
- [Manual de Instalação](docs/guias/manual-instalacao.md)
- [Vídeo tutorial: incremento da Sprint 3](https://youtu.be/GkWMWjIWTaI)
- [Vídeo: correções e intercorrências pela Lana, com aprovação na fila (Sprint 3)](https://youtu.be/Rg16uMSsVQw)
- [Roteiro de Review da Sprint 2](docs/guias/roteiro-review-sprint-2.md)

# 📄 License  <a id="license"></a>
Distributed under the **MIT License**. See [LICENSE](LICENSE) for details.
