# Registro de Alterações (Changelog) - mozdev-platform

Todas as alterações notáveis neste projeto serão documentadas neste arquivo. O formato é baseado no [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/) e este projeto segue o [Semantic Versioning](https://semver.org/lang/pt-BR/).

---

## [0.1.0] - 2026-05-24

### Adicionado (Added)
*   **Licença de Código Aberto**: Configurada para **GNU AGPL v3.0** garantindo a integridade open-source do projeto em serviços web/SaaS.
*   **Estrutura de Monorepo**: Inicializado com **pnpm Workspaces** com as pastas `apps/` e `packages/`.
*   **Portal Principal (README.md)**: Criado com a visão de comunidade, stack inicial (Laravel + Vue/React), mantenedores/parcerias (Zedecks IT & Edmilson Muacigarro) e guia visual Neon Dark Mode.
*   **Guia de Contribuição (CONTRIBUTING.md)**: Configurado com o passo a passo para setup local, convenção de branches e regras para o Conventional Commits.
*   **Diretrizes de Comunidade & Segurança**:
    *   `CODE_OF_CONDUCT.md` (Contributor Covenant).
    *   `SECURITY.md` (Política de reporte seguro de vulnerabilidades).
*   **Roteiro do Projeto (ROADMAP.md)**: Definido o desenvolvimento em 4 fases transparentes.
*   **Modelos de Repositório GitHub**:
    *   Modelos de Issues (`bug_report.md` e `feature_request.md`).
    *   Modelo de Pull Request (`pull_request_template.md`).
*   **Integração Contínua (CI)**: Configurado fluxo inicial do GitHub Actions (`ci.yml`) para verificar a validade das configurações do monorepo.
