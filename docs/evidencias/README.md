# Evidências de Qualidade, CI/CD e Monitoramento — COTU (ArchiFlow)

Este diretório reúne as evidências e artefatos de comprovação dos requisitos técnicos e de qualidade do projeto **COTU** (ArchiFlow), conforme as diretrizes do Portfólio / Demo Day da Católica SC.

---

## 8. Link para Prints ou Evidências da Cobertura de Testes

### Backend (.NET 8 / xUnit + Cobertura com `test.runsettings`)
- **Métricas Oficiais Aferidas:**
  - **Line Coverage:** **97,2%** (1.361 linhas cobertas de 1.399 linhas no escopo da aplicação)
  - **Branch Coverage:** **78,7%** (356 de 452 branches)
  - **Suítes de Teste:** 84 arquivos de teste cobrindo Services, Facades, Políticas de Segurança, Validações e Casos de Uso.
  - **Configuração de Exclusão:** Conforme `test.runsettings`, o escopo foca na camada de aplicação e regras de negócio (`ArchiFlow.Application` e handlers críticos), excluindo DTOs anêmicos, Commands, Migrations do EF Core e infraestrutura externa gerada.

![Cobertura Backend xUnit](08_cobertura_backend_xunit.png)

### Frontend (Angular 17 / Karma + Jasmine + ChromeHeadless)
- **Métricas Oficiais Aferidas:**
  - **Line Coverage:** **63,91%** (meta mínima da disciplina para Web Apps: 25% — **Aprovado com ampla margem**)
  - **Statements Coverage:** **62,94%**
  - **Specs Automatizadas:** 103 testes unitários cobrindo componentes, serviços HTTP, guards de autenticação, pipes e interceptors.

![Cobertura Frontend Karma](08_cobertura_frontend_karma.png)

---

## 9. Link para Prints ou Evidências de CI/CD

O projeto conta com pipelines de Integração Contínua e Entrega Contínua (CI/CD) automatizadas via **GitHub Actions** (`.github/workflows/ci.yml`), disparadas a cada `push` e `pull_request` na branch `main`.

### Pipeline do Frontend (Angular)
- Instalação determinística de dependências (`npm ci`)
- Build de produção (`npm run build:prod`)
- Execução de testes automatizados com relatório de cobertura (`npm run test:ci`)
- Deploy contínuo automatizado em VPS Hostinger (Docker Compose)

![CI/CD GitHub Actions - Frontend](09_cicd_github_actions_frontend.png)

### Pipeline do Backend (.NET 8)
- Container PostgreSQL 16 para testes reais de integração
- Análise estática e qualidade de código via SonarCloud (Quality Gate Passed)
- Compilação em modo Release e execução das 84 suítes xUnit com `test.runsettings`
- Deploy contínuo automatizado em VPS Hostinger com validação de `/health`

![CI/CD GitHub Actions - Backend](09_cicd_github_actions_backend.png)

---

## 10. Link para Prints ou Evidências da Estratégia de Monitoramento

A estratégia de observabilidade e monitoramento em tempo real do ecossistema COTU é composta por camadas complementares:

1. **Health Check Ativo da Aplicação & Banco de Dados (`/health`):**
   - Endpoint nativo do ASP.NET Core (`https://api.cotu.com.br/health`) monitorando continuamente a conectividade com o banco de dados PostgreSQL (`DatabaseHealthCheck`) e o tempo de resposta da API.
   - Status verificado: `Healthy`.

![Monitoramento API Health Check](10_monitoramento_health_api.png)

2. **Auditoria e Logs Estruturados (Serilog):**
   - Configurado no `Program.cs` com `UseSerilogRequestLogging()`, registrando requisições HTTP com rota, código de status e tempo de execução.
3. **Proxy Reverso & TLS Automático (Caddy 2):**
   - Roteamento e terminação HTTPS/TLS automática com Let's Encrypt para os domínios `cotu.com.br`, `api.cotu.com.br` e `tcc.cotu.com.br`.
