# Design: LP ENEM 2026 — Melhoria de Conversão

**Data:** 2026-07-06  
**Escopo:** Abordagem 2 — Conversão completa  
**Restrição:** Design visual 100% original (cores, tipografia, layout, estrutura de seções inalterados)

---

## Objetivo

Tornar as ofertas mais irresistíveis sem alterar o design original da página, usando:
- Value stack com preços individuais por item
- Cronômetro regressivo real (JavaScript)
- Barra sticky de urgência
- Melhorias de copy nas CTAs
- Depoimentos com credibilidade

---

## Alterações por seção

### 1. Seção `#planos` — Urgency bar + Value stack

**Urgency bar** (novo elemento dentro da seção, acima dos cards):
- Fundo `--navy`, texto branco
- Texto: "🔥 Oferta de lançamento — preço sobe em breve. Garanta agora:"
- Cronômetro grande regressivo de 30 min em `MM:SS`
- Subtexto: "Após o prazo, o Plano Completo volta para R$39,90"
- Implementação: `<div id="plans-timer-bar">` com JS `setInterval`

**Plano Básico (R$9,90):**
```
✓ Apostila ENEM 2026 em PDF (4 áreas)   — de R$29,90
✓ Cronograma inteligente de 30 dias     — de R$9,90
✓ Acesso vitalício ao material          — incluso
───────────────────────────────────────
Valor total: de R$39,80  → hoje R$9,90
```

**Plano Completo (R$19,90):**
- Ribbon: `⚡ Mais escolhido — 50% OFF`
```
✓ Apostila ENEM 2026 em PDF (4 áreas)        — de R$29,90
✓ Cronograma inteligente de 30 dias          — de R$9,90
✓ Acesso vitalício ao material               — incluso
[BÔNUS] ✓ Guia completo de Redação nota 1000 — de R$19,90
[BÔNUS] ✓ Banco extra de questões comentadas — de R$9,90
───────────────────────────────────────────────────────────
Valor total: de R$69,60  → hoje R$19,90
```
- CTA: "Garantir 50% OFF agora →"
- Garantia: badge visual com ícone de escudo 🔒 em vez de texto pequeno

### 2. Barra Sticky (novo elemento global)

- `position: fixed; bottom: 0; left: 0; right: 0; z-index: 100`
- Fundo `--navy`, texto branco, botão amarelo (mesmo estilo `btn-primary`)
- Conteúdo: `⚡ Oferta de lançamento — encerra em: [MM:SS] | [Garantir agora →] [×]`
- Aparece após 500px de scroll via `window.addEventListener('scroll', ...)`
- Fade-in com CSS `transition: opacity`
- Botão × fecha via `display: none` com `localStorage` para não reaparecer na sessão
- Cronômetro sincronizado com o do `#planos` (mesma variável JS)
- Mobile: empilha verticalmente, padding adequado

### 3. Hero — Copy

- CTA `"Quero minha apostila agora →"` → `"Garantir acesso com desconto →"`
- Adicionar após `.trust-row`: badge de urgência
  `⚡ Oferta de lançamento · preço sobe em breve`
  (estilo inline, pequeno, `color: --yellow-deep`, `font-size: 12.5px`)

### 4. Depoimentos — Credibilidade

Adicionar identificação abaixo de cada quote no `.who`:
- Card 1: `— M. S., São Paulo — SP`
- Card 2: `— L. A., Belo Horizonte — MG`
- Card 3: `— C. F., Recife — PE`

(Os nomes ficam no `<span>` dentro de `.who`, estilo existente)

### 5. CTA Final (`brush-cta`)

- CTA `"Ver planos e começar agora →"` → `"Garantir meu acesso com desconto →"`
- Adicionar mini-timer abaixo do botão:
  `⚡ Oferta encerra em: [MM:SS]`
  (sincronizado com mesmo timer JS)

---

## Implementação JavaScript — Timer

```js
// Cronômetro regressivo — 30 minutos, reseta por sessão
function initTimer() {
  const KEY = 'enem_timer_end';
  let end = parseInt(sessionStorage.getItem(KEY) || '0');
  if (!end || end < Date.now()) {
    end = Date.now() + 30 * 60 * 1000;
    sessionStorage.setItem(KEY, end);
  }
  
  const displays = document.querySelectorAll('.js-timer');
  
  setInterval(() => {
    const diff = Math.max(0, end - Date.now());
    const m = String(Math.floor(diff / 60000)).padStart(2, '0');
    const s = String(Math.floor((diff % 60000) / 1000)).padStart(2, '0');
    displays.forEach(el => el.textContent = m + ':' + s);
  }, 500);
}
```

Todos os cronômetros usam a classe `.js-timer` e são atualizados pelo mesmo `setInterval`.

---

## Arquivos alterados

- `index.html` — único arquivo. Mudanças: CSS inline additions, HTML dentro de seções existentes, JS no final do `<body>`

---

## Scope confirmado

- ✅ Design visual inalterado (cores, fontes, cards, layout)
- ✅ Estrutura de seções preservada (nenhuma seção adicionada ou removida)
- ✅ Barra sticky: novo overlay, não interfere no fluxo do documento
- ✅ Garantia: mantida em 7 dias
- ✅ Preços: mantidos (R$9,90 e R$19,90)
- ✅ Links de checkout: inalterados
