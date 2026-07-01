# Guia rápido — OpenSquad nesta máquina

## Onde abrir

1. **Cursor** — Abra esta pasta como workspace: `c:\1Repos\1 opensaquad\1. 0` (Arquivo → Abrir pasta).
2. **Chat da IDE** — É aqui que você usa o OpenSquad: digite `/` e escolha **opensquad**, ou escreva direto `/opensquad`.

Não há um “app” separado: o fluxo principal é **Cursor + chat com `/opensquad`**.

---

## Status do projeto

Já está **iniciado**: pastas `_opensquad/`, `skills/`, `squads/` e exemplo `squads/instagram-carrossel` estão no disco.

---

## Passo a passo (uso diário)

1. Abra o **Cursor** nesta pasta.
2. No **chat** (Agent ou Composer), digite **`/opensquad`** — abre o menu.
3. Para rodar o exemplo: **`/opensquad run instagram-carrossel`** (ou peça em português: *“rode o squad instagram-carrossel”*).
4. Ajuste a marca em **`_opensquad/_memory/company.md`** antes de gerar conteúdo sério.

---

## Escritório virtual (dashboard 2D) — opcional

1. No chat: **`/opensquad dashboard`** (gera/atualiza o dashboard do squad escolhido).
2. No **terminal** integrado do Cursor, na raiz do projeto:

   ```bash
   npx serve squads/<nome-do-squad>/dashboard
   ```

3. No navegador: **http://localhost:3000** (porta padrão do `serve`; se ocupada, o terminal mostra outra).

---

## Publicar no Instagram — opcional

1. Copie **`.env.example`** para **`.env`**.
2. Preencha token e ID conforme [Instagram Graph API](https://developers.facebook.com/docs/instagram-api/).

---

## Atualizar o framework

Na raiz do projeto, no terminal:

```bash
npx opensquad update
```

---

## Referências

- Repositório: [github.com/renatoasse/opensquad](https://github.com/renatoasse/opensquad)
- Artigo Sem Codar: [Opensquad — time de IA grátis e open source](https://blog.semcodar.com.br/blog/opensquad-agentes-de-ia-crie-um-time-de-ia-gratis-e-open-source/)
