# AGENTS.md — CalcFin

Guia técnico para agentes de IA (OpenBot, Claude Code, Gemini, Codex, etc.) trabalhando neste repositório.

---

## 1. Visão Geral & Stack

- **Produto:** emulador da calculadora financeira **HP 17bII+ Silver** como PWA instalável, 100% offline após o primeiro acesso.
- **Stack:** HTML/CSS/JS puro, arquivo único (sem framework, sem build, sem `package.json`, sem testes automatizados).
- **Publicação:** GitHub Pages, repo `gbajovedi/CalcFin` → https://gbajovedi.github.io/CalcFin/ (atualiza a cada `git push`).
- **Ambiente / Shell:** Windows PowerShell. Não encadear comandos com `&&` (usar `;`).
- **Idioma:** interface e docs em pt-BR.

---

## 2. Mapa da Estrutura

- `index.html` — **app inteiro** (HTML + CSS + JS embutidos, ~640 KB). É o `start_url` do manifesto.
- `Calculadora Financeira 17bIi.html` — cópia do app com nome legado, também pré-cacheada pelo SW. Hoje difere de `index.html` por poucos bytes: **confirmar com o usuário qual é a fonte** antes de editar; não deixar os dois divergirem sem aviso.
- `sw.js` — Service Worker: pré-cache dos assets, HTML em Network-First (fallback no cache), estáticos em Stale-While-Revalidate, ignora não-GET.
- `manifest.webmanifest` — PWA (`scope: ./`, `display: standalone`, `lang: pt-BR`, ícones em `icons/`).
- `icons/` — `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`.
- `README.md` — instalação (Android, iOS, desktop, Firefox) e funcionalidades.
- `Fórmulas.jpg`, `Manual de uso hp 17bII.pdf` — referência da calculadora real.
- `scratch/` — ~106 scripts de histórico/experimentos. **Ignorada no git** (`.gitignore`). Não usar como fonte de verdade, não editar, não versionar.

---

## 3. Comandos

Não há build nem suíte de testes. Para validar:
- Servir localmente: `python -m http.server 8080` na raiz e abrir `http://localhost:8080/` (o SW exige `http://localhost` ou HTTPS; `file://` não registra SW).
- Validar o JS alterado no navegador (console sem erros) e testar offline (DevTools → Application → Service Workers → Offline).

---

## 4. Regra Crítica: `CACHE_NAME` do Service Worker

- Em `sw.js`, `CACHE_NAME` hoje é `'hp17bii-pwa-v1.0'`.
- **A cada mudança em `index.html` (ou na cópia `Calculadora Financeira 17bIi.html`), em `sw.js` ou em `manifest.webmanifest`/`icons/`, incremente `CACHE_NAME`** (ex.: `v1.0` → `v1.1`). O `activate` apaga caches com nome diferente; sem o incremento, usuários instalados podem continuar com assets antigos.
- Se criar um novo asset local, inclua-o em `PRECACHE_ASSETS`.

---

## 5. Invariantes & Armadilhas

- **Persistência em `localStorage`** (chaves existentes; não renomear sem migração): `hp17bii-active-tab`, `hp17bii-mobile-view`, `hp17bii-favorites`, `hp17bii-custom-formulas`, `hp17bii-workspace-state`, `hp17bii-theme`, `calcfin_mobile_feedback`, `calcfin_haptic_feedback`.
- **Funcionalidades a preservar** (ver `README.md`): modos RPN/ALG com pilha X/Y/Z/T e Last X; TVM (`N`, `I%YR`, `PV`, `PMT`, `FV`, `P/YR`, `BGN/END`); CFLO (NPV, IRR, NFV, Payback); HP SOLVE com catálogo e favoritas; BUS/SUM; fita contábil; tema claro/escuro.
- **Resultados financeiros:** ao alterar fórmulas, conferir contra `Fórmulas.jpg` e o manual em PDF; não "corrigir" arredondamentos sem comparar com a HP 17bII+ real.
- **Paths relativos:** manter `./` em manifesto e SW (o site roda em subpasta `/CalcFin/` no GitHub Pages).
- **Arquivo grande:** editar `index.html` por trechos (busca pontual), nunca reescrever o arquivo inteiro.
- **Encoding:** UTF-8. Se o terminal exibir `Ã§`/`Ã£`, é só leitura incorreta: leia com `-Encoding UTF8`; não regrave arquivos com outra codificação.

---

## 6. Fluxo de Trabalho & Git

- **Nunca execute `git commit` ou `git push` sem autorização explícita do usuário.**
- Não altere `README.md` ou outros arquivos fora do escopo pedido.
- Antes de concluir mudança no app: incrementar `CACHE_NAME`, testar localmente e offline.
