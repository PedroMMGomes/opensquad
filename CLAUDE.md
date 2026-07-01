# Opensquad — Instruções do projeto

Este projeto usa **Opensquad**, framework de orquestração multi-agente.

## Início rápido

No chat da IDE, use `/opensquad` para o menu principal, ou:

- `/opensquad create` — Criar um novo squad
- `/opensquad run <nome>` — Executar um squad
- `/opensquad help` — Ver todos os comandos

## Estrutura

- `_opensquad/` — Núcleo do Opensquad (evite editar manualmente o core)
- `_opensquad/_memory/` — Memória persistente (`company.md`, `preferences.md`)
- `skills/` — Skills instaladas
- `squads/` — Squads criados (ex.: `squads/instagram-carrossel`)

## Regras

- Prefira comandos `/opensquad` em vez de editar `_opensquad/core/` sem necessidade
- Contexto da empresa: `_opensquad/_memory/company.md`

## Browser (Playwright)

Sessões persistentes ficam em `_opensquad/_browser_profile/` (gitignored). O servidor MCP Playwright está em `.cursor/mcp.json`.
