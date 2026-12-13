# BioCultTermos Development Guidelines

Auto-generated from all feature plans. Last updated: 2026-01-06

## Integração com BioCultDB

**BioCultTermos** é um sistema integrado visualmente com o **BioCultDB**, compartilhando identidade visual, banco de dados e termos controlados.

### Banco de Dados Compartilhado
- **Database**: SQLite `unidade.sqlite` (arquivo compartilhado com BioCultDB, tabelas distintas, WAL, ADR-005)
- **Tabela**: `etnotermos` (separada das tabelas do BioCultDB no mesmo arquivo)
- **Connection**: Mesmo arquivo SQLite, via `better-sqlite3` (`SQLITE_DB_PATH`)

### Termos Gerenciados
O BioCultTermos gerencia vocabulário controlado para campos do BioCultDB (padrão SKOS-XL):
- **comunidades.tipo**: Tipos de comunidades tradicionais
- **comunidades.plantas.nomeVernacular**: Nomes vernaculares de plantas
- **comunidades.plantas.tipoUso**: Tipos de uso de plantas
- **comunidades.atividadesEconomicas**: Atividades econômicas

### Identidade Visual Unificada
**CRÍTICO**: Toda interface do BioCultTermos deve seguir exatamente o padrão visual do BioCultDB:
- **Cores**: Tema "forest" (verde florestal) do Tailwind CSS
  - Primary: forest-600 (#16a34a)
  - Hover: forest-700 (#15803d)
  - Backgrounds: forest-50/100/200
- **Fontes**: Mesmas famílias tipográficas do BioCultDB
- **Componentes**: Mesmos padrões de botões, cards, formulários
- **Layout**: Estrutura de páginas consistente com BioCultDB
- **Resultado**: Os dois sistemas devem parecer **um único sistema integrado**

## Active Technologies
- **Backend**: Node.js 20 LTS (Alpine Linux), Express.js, better-sqlite3 (SQLite + JSON1)
- **Frontend**: HTMX + Alpine.js + Tailwind CSS (mesma stack do BioCultDB)
- **Template Engine**: EJS (server-side rendering)
- **Database**: SQLite 3 com JSON1/FTS5 (arquivo compartilhado "unidade.sqlite")
- **Graph Visualization**: Cytoscape.js (para visualização de relacionamentos entre termos)
- **Testing**: Jest, Supertest, SQLite `:memory:`
- **Deployment**: Docker (Alpine Linux, compatível com BioCultDB)
- Node.js 20 LTS (ES2022+) + Express.js, better-sqlite3, HTMX 2.x, Alpine.js 3.x, Tailwind CSS 3.x (tema forest), EJS 3.x, multer, bcrypt (001-quero-refatorar-toda)
- SQLite 3 + JSON1/FTS5 — arquivo `unidade.sqlite`, tabelas `etnotermos`, `etnotermos_acquisition_log`, `etnotermos_audit_log` (001-quero-refatorar-toda)

## Architecture

**Dual-Port System** (integrado ao ecossistema BioCultDB):
- **Public Interface** (port 4000): Read-only interface for term browsing, search, and relationship visualization. No authentication required.
- **Admin Interface** (port 4001): Full CRUD interface for vocabulary management and term curation. Access control required.

**Database**: Tabela "etnotermos" dentro do arquivo SQLite `unidade.sqlite` (mesma instância usada pelo BioCultDB)

## Project Structure

```
backend/
├── src/
│   ├── contexts/
│   │   ├── public/          # Public context (port 4000, read-only)
│   │   │   ├── routes/      # Express routes
│   │   │   ├── views/       # EJS templates
│   │   │   └── server.js    # Public server
│   │   └── admin/           # Admin context (port 4001, full CRUD)
│   │       ├── routes/      # Express routes
│   │       ├── views/       # EJS templates
│   │       └── server.js    # Admin server
│   ├── models/              # Data models (Term, Note, Relationship, Source, Collection, AuditLog)
│   ├── services/            # Business logic (term, relationship, search, export services)
│   ├── lib/
│   │   ├── search/          # SQLite FTS5 text search utilities
│   │   ├── export/          # CSV/SKOS/RDF exporters
│   │   └── validation/      # Z39.19 compliance validators
│   ├── shared/              # Shared utilities and database connection
│   └── config/              # Configuration management
├── tests/
│   ├── integration/         # End-to-end tests
│   └── unit/                # Service/model unit tests
└── scripts/                 # Database initialization and seeding

frontend/
└── src/
    ├── public/              # Public interface assets
    │   └── styles/          # Tailwind CSS
    ├── admin/               # Admin interface assets
    │   └── styles/          # Tailwind CSS
    └── shared/              # Shared CSS and assets
        └── styles/          # Cores "forest" e componentes base

## Commands

### Development
```bash
# Backend (ambos os contextos)
cd backend
npm install
npm run dev:public    # Start public context (port 4000)
npm run dev:admin     # Start admin context (port 4001)
npm test

# Frontend (build CSS com Tailwind)
cd frontend
npm install
npm run build:css     # Build Tailwind CSS
npm run watch:css     # Watch mode para desenvolvimento
```

## Code Style

- **JavaScript**: ES2022+, Node.js 20 LTS
- **Linting**: ESLint with standard conventions
- **Formatting**: Prettier
- **Testing**: TDD approach - write tests before implementation
- **Templates**: EJS with semantic HTML
- **CSS**: Tailwind CSS utility classes (tema "forest" do BioCultDB)

## Key Principles

1. **ANSI/NISO Z39.19-2005 Compliance**: All term management follows controlled vocabulary standards
2. **Visual Integration with BioCultDB**: Identical UI/UX - colors, fonts, components, layouts
3. **Shared Database**: Table "etnotermos" in shared SQLite file "unidade.sqlite" (better-sqlite3)
4. **Controlled Vocabulary Source**: Manages terms used in BioCultDB fields (comunidades.tipo, plantas.tipoUso)
5. **Separation of Concerns**: Public read-only access vs admin full CRUD access
6. **No Authentication for Public**: Public interface is completely open
7. **Admin Access Control**: Admin interface protected (network-level or basic auth)
8. **CARE Principles**: Culturally sensitive data management for traditional knowledge
9. **Test-Driven Development**: Integration tests → Unit tests → Implementation
## Onde este código é mantido

Este repositório é o **Módulo Compartilhado** BioCultTermos: o lugar onde o código *reside*, não um lugar
onde se *trabalha*. Desde o ADR-007 F2 ele está congelado como produto standalone — não há Docker
próprio, não há como executá-lo nem testá-lo fora de uma Unidade Hospedeira.

**Clonar este repositório isoladamente é proibido pelo ADR-012 G2.** Um clone standalone não roda, não
testa, e a única coisa que faz de forma confiável é envelhecer até divergir.

Toda edição acontece dentro da Cópia de Trabalho de uma Unidade Hospedeira — `BioCultDB/bioculttermos/`
(única unidade hospedeira; BioCultRelatos, BioCultAcervos e BioCultNaturalistas são propostas, sem
implementação — ADR-021 da arquitetura), porque é lá que ela pode ser executada contra o SQLite real
antes de ser publicada.

Toda versão publicada aqui **deve** ser adotada pelas unidades hospedeiras (hoje só o BioCultDB) (ADR-012 G4, obrigatória e
assíncrona). Consequência direta: **todo commit precisa ser seguro para todas as unidades** — nenhum
comportamento específico de uma unidade pode entrar neste código (ADR-007 F5, ADR-012 G5).

Decisão: `Arquitetura-BioCultural/docs/tecnico/architecture-decisions/ADR-012-manutencao-codigo-bioculttermos.md`


## Recent Changes
- 2026-06-07: v2.0 — padrão SKOS-XL, integração BioCultDB, limpeza completa do repositório
- 2026-06-07: Suporte a ADMIN_USERNAME + ADMIN_PASSWORD como alternativa ao ADMIN_USERS
- 2026-06-07: Fix EACCES /data/audio no container Docker (não-root user)
- 001-quero-refatorar-toda: Refatoração completa — SKOS-XL, 3 contextos C4, 176/176 testes

<!-- MANUAL ADDITIONS START -->
<!-- MANUAL ADDITIONS END -->

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

When to use it:
- Use the graph for broad questions ("how does X work", "what depends on Y", "where is Z used across layers"). It links the Node backend in `backend/src` (routes, services, data) to its tests and `docs/`, which grep cannot.
- Skip it when you already know the file or symbol to change: read/grep directly.

Which command (cheapest first):
- `graphify def NAME` / `callers NAME` / `callees NAME` / `chain FROM TO`: terse file:line lookups.
- `graphify explain "X"` (one concept + neighbors), `graphify path "A" "B"` (how two things connect), `graphify affected "X"` (impact of a change).
- `graphify query "<question>"`: BFS, widest and noisiest. Defaults in `.graphifyrc` (budget 3000, depth 2). Use `--seed <node>` to start from a known node instead of keyword matches.
- `graphify-out/GRAPH_REPORT.md`: only for broad architecture review. Community names are auto-generated and may be imprecise.

Keeping it current:
- Git hooks (`graphify hook install`, per clone, lives in `.git/hooks/`) run the AST-only update on commit, checkout, merge and rewrite. For uncommitted code changes, run `graphify update .` (AST-only, free).
- Semantic (docs) re-extraction is rare and uses Gemini: `graphify extract . --token-budget 15000`. Keep the same backend between runs: switching models trips the shrink guard. Pass `--allow-partial` only after reviewing which nodes would be dropped.
- Required tool install: `uv tool install --force "graphifyy[sql,gemini]"` (`--force` drops any extra not listed).
- Scope is set by `.graphifyignore` (agent tooling and temp files are excluded). `graphify-out/` is not versioned.

Hooks:
- `.claude/hooks/graphify-hint.py` gives one hint per session on broad searches only. Do not run `graphify claude install`: it would overwrite this section and replace the hint hook with the noisier per-read hooks.

## Arquitetura v3.1 — Persistência
Persistência = SQLite com JSON (JSON1), **um arquivo por unidade federada** compartilhado pelas ferramentas (tabelas distintas), WAL, `SQLITE_DB_PATH`. Um container por unidade. Sem dependência de banco de dados de documentos externo.
Ref.: Arquitetura-BioCultural/docs/tecnico/architecture-decisions/ADR-005.

## Agent skills

### Issue tracker

Issues live as GitHub issues, managed via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Domain docs

Single-context layout (`CONTEXT.md` + `docs/adr/` at the repo root). See `docs/agents/domain.md`.
