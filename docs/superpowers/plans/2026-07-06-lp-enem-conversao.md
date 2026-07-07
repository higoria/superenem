# LP ENEM 2026 — Conversão: Plano de Implementação

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Tornar as ofertas da LP irresistíveis com cronômetro regressivo, value stack com preços individuais, barra sticky de urgência e melhorias de copy — mantendo o design visual 100% original.

**Architecture:** Arquivo único `index.html`. Todas as alterações são (1) CSS adicionado ao bloco `<style>` existente, (2) HTML inserido/modificado dentro das seções existentes e (3) um bloco `<script>` adicional antes de `</body>`. Nenhuma seção é adicionada nem removida.

**Tech Stack:** HTML puro, CSS inline, JavaScript vanilla (sem dependências externas). `sessionStorage` para persistir o tempo do cronômetro.

---

## Arquivo envolvido

- Modificar: `C:/Users/hiigo/Desktop/LPEnem/index.html`
  - Task 1: CSS (dentro do `<style>` existente, antes de `</style>`)
  - Task 2: Timer bar no `#planos` (antes de `<div class="plans">`)
  - Task 3: Plano Básico — value stack (substituir `<ul>` + adicionar `.value-total`)
  - Task 4: Plano Completo — ribbon, value stack, CTA, guarantee badge
  - Task 5: Sticky bar HTML (antes de `<footer>`)
  - Task 6: JavaScript — timer + sticky (novo `<script>` antes de `</body></html>`)
  - Task 7: Hero — CTA text + urgency note
  - Task 8: Testimoniais — cidade/estado
  - Task 9: Final CTA — texto + mini-timer

---

## Task 1: Adicionar CSS para os novos elementos

**Arquivo:** `index.html`
**Onde:** Logo antes de `</style>` (final do bloco de CSS, após `@media (max-width:380px){...}`)

- [ ] **Passo 1: Localizar o final do bloco CSS**

Abra `index.html` e encontre:
```
  @media (max-width:380px){
    .hero-head h1{ font-size:31px; }
    .video-frame{ max-width:230px; }
    .btn-primary{ font-size:15px; padding:14px 26px; }
  }
</style>
```

- [ ] **Passo 2: Adicionar CSS antes de `</style>`**

Substitua:
```
  @media (max-width:380px){
    .hero-head h1{ font-size:31px; }
    .video-frame{ max-width:230px; }
    .btn-primary{ font-size:15px; padding:14px 26px; }
  }
</style>
```

Por:
```
  @media (max-width:380px){
    .hero-head h1{ font-size:31px; }
    .video-frame{ max-width:230px; }
    .btn-primary{ font-size:15px; padding:14px 26px; }
  }

  /* ===== CONVERSÃO: NOVOS ELEMENTOS ===== */

  /* Timer bar dentro do #planos */
  .timer-bar{
    background:var(--navy); border-radius:18px; padding:22px 28px; text-align:center;
    margin-bottom:32px;
  }
  .timer-bar .timer-label{
    font-size:13.5px; font-weight:700; color:#c3cdee; margin-bottom:6px;
  }
  .timer-display{
    display:block; font-size:48px; font-weight:800; color:var(--yellow);
    font-family:'Baloo 2',sans-serif; letter-spacing:4px; line-height:1.1;
  }
  .timer-bar .timer-sub{
    font-size:12px; color:#c3cdee; margin-top:8px; font-weight:600;
  }

  /* Preço individual de cada item */
  .item-val{
    font-size:11px; color:var(--gray); font-weight:500;
    margin-left:auto; padding-left:8px; flex-shrink:0; white-space:nowrap;
  }
  .item-val s{ color:#c7cbdc; }

  /* Linha de total de valor */
  .value-total{
    border-radius:10px; padding:10px 14px; font-size:13px; font-weight:700;
    color:var(--navy); text-align:center; margin-bottom:20px;
    border:1px solid var(--line); background:#f4f2e9;
  }
  .value-total s{ color:#b3b9cf; font-weight:500; }
  .value-total strong{ color:var(--green); }
  .value-total.featured-total{ background:#fff8e1; border-color:#f5d77a; }

  /* Tag BÔNUS */
  .bonus-tag{
    display:inline-block; background:var(--yellow); color:var(--navy-deep);
    font-size:9px; font-weight:800; padding:2px 6px; border-radius:5px;
    letter-spacing:.5px; text-transform:uppercase; margin-right:3px;
    flex-shrink:0; vertical-align:middle;
  }
  .plan li.bonus-item{
    background:#fffdf0; border-radius:8px; padding:7px 10px; margin:2px 0;
  }

  /* Guarantee badge melhorado */
  .guarantee.guarantee-badge{
    background:#f0faf5; border:1px solid #b7e2cc; border-radius:10px;
    padding:10px 14px; color:var(--green) !important;
    font-weight:700 !important; font-size:12px !important; margin-top:12px;
  }

  /* Barra sticky de urgência */
  .sticky-urgency{
    position:fixed; bottom:0; left:0; right:0; z-index:100;
    background:var(--navy); color:#fff;
    padding:12px 24px;
    display:flex; align-items:center; justify-content:center; gap:16px; flex-wrap:wrap;
    box-shadow:0 -4px 20px rgba(10,20,50,.3);
    transform:translateY(100%); transition:transform .35s ease;
  }
  .sticky-urgency.visible{ transform:translateY(0); }
  .sticky-urgency .sticky-text{ font-size:14px; font-weight:700; color:#c3cdee; }
  .sticky-urgency .sticky-timer{
    font-size:22px; font-weight:800; color:var(--yellow);
    font-family:'Baloo 2',sans-serif;
  }
  .sticky-urgency .btn-sticky{
    background:linear-gradient(180deg,var(--yellow),var(--yellow-deep)); color:#5a3600;
    font-weight:800; font-size:14px; padding:10px 20px; border-radius:12px;
    border:none; cursor:pointer; box-shadow:0 4px 0 #c98600;
    text-decoration:none; font-family:'Inter',sans-serif;
    white-space:nowrap; display:inline-block;
  }
  .sticky-urgency .btn-dismiss{
    background:none; border:none; color:#8090b8;
    font-size:20px; cursor:pointer; padding:4px 8px; line-height:1;
  }
  @media(max-width:640px){
    .sticky-urgency{ padding:12px 20px; gap:8px; }
    .sticky-urgency .sticky-text{ font-size:12.5px; }
    .sticky-urgency .sticky-timer{ font-size:18px; }
    .sticky-urgency .btn-sticky{ font-size:13.5px; padding:10px 16px; }
  }

  /* Nota de urgência no hero */
  .hero-urgency{
    display:flex; align-items:center; justify-content:center;
    gap:6px; margin-top:12px; font-size:12.5px; font-weight:700;
    color:var(--yellow-deep); opacity:.9;
  }

  /* Mini-timer no CTA final */
  .mini-timer-wrap{
    font-size:13px; font-weight:700; color:#c3cdee;
    position:relative; margin-top:10px;
  }
  .mini-timer-wrap .js-timer{ color:var(--yellow); }
</style>
```

- [ ] **Passo 3: Verificar no browser**

Abra `index.html` no browser. Nenhuma mudança visual deve aparecer ainda (o CSS foi adicionado mas os elementos ainda não existem). Inspecione o `<style>` no DevTools para confirmar que o CSS novo está lá.

---

## Task 2: Urgency timer bar no `#planos`

**Arquivo:** `index.html`
**Onde:** Dentro da seção `#planos`, logo antes de `<div class="plans">`

- [ ] **Passo 1: Localizar o ponto de inserção**

Encontre no arquivo:
```
    <div class="plans">
      <div class="plan basic">
```

- [ ] **Passo 2: Inserir o timer bar**

Substitua:
```
    <div class="plans">
      <div class="plan basic">
```

Por:
```
    <div class="timer-bar">
      <div class="timer-label">🔥 Oferta de lançamento — preço sobe em breve. Garanta agora:</div>
      <span class="timer-display js-timer">30:00</span>
      <div class="timer-sub">Após o prazo, o Plano Completo volta para R$39,90</div>
    </div>

    <div class="plans">
      <div class="plan basic">
```

- [ ] **Passo 3: Verificar no browser**

Atualize o browser. Uma caixa azul navy com "30:00" em amarelo deve aparecer acima dos cards de plano. O timer não conta ainda (JS ainda não adicionado).

---

## Task 3: Plano Básico — value stack

**Arquivo:** `index.html`
**Onde:** Dentro de `.plan.basic`

- [ ] **Passo 1: Localizar a lista do Plano Básico**

Encontre:
```
        <ul>
          <li><span class="yes">✓</span> Apostila completa em PDF (4 áreas)</li>
          <li><span class="yes">✓</span> Plano de estudos de 30 dias</li>
          <li><span class="yes">✓</span> Acesso vitalício ao material</li>
          <li class="no"><span class="yes">✗</span> Guia de redação nota 1000</li>
          <li class="no"><span class="yes">✗</span> Banco extra de questões comentadas</li>
        </ul>
        <a href="https://go.perfectpay.com.br/PPU38CQDNLL" class="btn-plan" target="_blank" rel="noopener">Quero o Básico</a>
```

- [ ] **Passo 2: Substituir pela lista com value stack**

Substitua pelo seguinte (mantém link de checkout idêntico):
```
        <ul>
          <li><span class="yes">✓</span> Apostila ENEM 2026 em PDF (4 áreas)<span class="item-val">de <s>R$29,90</s></span></li>
          <li><span class="yes">✓</span> Cronograma inteligente de 30 dias<span class="item-val">de <s>R$9,90</s></span></li>
          <li><span class="yes">✓</span> Acesso vitalício ao material<span class="item-val">incluso</span></li>
        </ul>
        <div class="value-total">Total: <s>R$39,80</s> → <strong>hoje R$9,90</strong></div>
        <a href="https://go.perfectpay.com.br/PPU38CQDNLL" class="btn-plan" target="_blank" rel="noopener">Quero o Básico</a>
```

- [ ] **Passo 3: Verificar no browser**

Atualize o browser. O Plano Básico deve mostrar 3 itens com os preços individuais à direita e uma linha verde "hoje R$9,90" abaixo. Os botões ✗ (itens ausentes) sumiram — propositalmente para não criar contraste negativo. O link de checkout não mudou.

---

## Task 4: Plano Completo — ribbon, value stack, CTA, guarantee badge

**Arquivo:** `index.html`
**Onde:** Dentro de `.plan.featured` (4 sub-alterações separadas)

### 4a — Ribbon

- [ ] **Passo 1: Atualizar texto do ribbon**

Encontre:
```
        <div class="ribbon">Mais escolhido</div>
```

Substitua por:
```
        <div class="ribbon">⚡ Mais escolhido — 50% OFF</div>
```

### 4b — Value stack com bônus

- [ ] **Passo 2: Substituir a lista do Plano Completo**

Encontre:
```
        <ul>
          <li><span class="yes">✓</span> Apostila completa em PDF (4 áreas)</li>
          <li><span class="yes">✓</span> Plano de estudos de 30 dias</li>
          <li><span class="yes">✓</span> Acesso vitalício ao material</li>
          <li><span class="yes">✓</span> Guia completo de redação nota 1000</li>
          <li><span class="yes">✓</span> Banco extra de questões comentadas</li>
        </ul>
        <a href="https://go.perfectpay.com.br/PPU38CQDNLN" class="btn-plan" target="_blank" rel="noopener">Quero o Completo →</a>
```

Substitua por:
```
        <ul>
          <li><span class="yes">✓</span> Apostila ENEM 2026 em PDF (4 áreas)<span class="item-val">de <s>R$29,90</s></span></li>
          <li><span class="yes">✓</span> Cronograma inteligente de 30 dias<span class="item-val">de <s>R$9,90</s></span></li>
          <li><span class="yes">✓</span> Acesso vitalício ao material<span class="item-val">incluso</span></li>
          <li class="bonus-item"><span class="yes">✓</span> <span class="bonus-tag">bônus</span> Guia de Redação nota 1000<span class="item-val">de <s>R$19,90</s></span></li>
          <li class="bonus-item"><span class="yes">✓</span> <span class="bonus-tag">bônus</span> Banco extra de questões comentadas<span class="item-val">de <s>R$9,90</s></span></li>
        </ul>
        <div class="value-total featured-total">Total: <s>R$69,60</s> → <strong>hoje R$19,90</strong></div>
        <a href="https://go.perfectpay.com.br/PPU38CQDNLN" class="btn-plan" target="_blank" rel="noopener">Garantir 50% OFF agora →</a>
```

### 4c — Guarantee badge do Plano Completo

- [ ] **Passo 3: Melhorar a guarantee do Plano Completo**

O arquivo tem duas linhas `.guarantee` (uma no Básico, outra no Completo). Encontre a do Completo (segunda ocorrência, logo após o `btn-plan` do Completo):

```
        <div class="guarantee">🔄 Garantia de 7 dias · Compra segura via Perfect Pay</div>
      </div>
    </div>
  </div>
</section>
```

Substitua por:
```
        <div class="guarantee guarantee-badge">🔒 Garantia de 7 dias sem burocracia · Compra segura</div>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Passo 4: Verificar no browser**

Atualize. O Plano Completo deve mostrar:
- Ribbon com "⚡ Mais escolhido — 50% OFF"
- 5 itens com preços individuais, dois com tag amarela "bônus"
- Linha amarelada "Total: R$69,60 → hoje R$19,90"
- Botão "Garantir 50% OFF agora →"
- Badge verde de garantia no rodapé do card

---

## Task 5: Sticky bar HTML

**Arquivo:** `index.html`
**Onde:** Imediatamente antes de `<footer>`

- [ ] **Passo 1: Localizar o `<footer>`**

Encontre:
```
<footer>
  <div class="wrap">
    Apostila ENEM 2026 · Material digital em PDF · Compra processada por Perfect Pay<br>
```

- [ ] **Passo 2: Inserir a sticky bar antes do footer**

Substitua:
```
<footer>
  <div class="wrap">
    Apostila ENEM 2026 · Material digital em PDF · Compra processada por Perfect Pay<br>
```

Por:
```
<div class="sticky-urgency" id="sticky-bar">
  <span class="sticky-text">⚡ Oferta de lançamento — encerra em:</span>
  <span class="sticky-timer js-timer">30:00</span>
  <a href="#planos" class="btn-sticky">Garantir agora →</a>
  <button class="btn-dismiss" onclick="(function(){document.getElementById('sticky-bar').style.display='none';sessionStorage.setItem('sticky_dismissed','1');})()" aria-label="Fechar">×</button>
</div>

<footer>
  <div class="wrap">
    Apostila ENEM 2026 · Material digital em PDF · Compra processada por Perfect Pay<br>
```

- [ ] **Passo 3: Verificar no browser**

Atualize. A barra ainda não aparece (depende de scroll + JS). Inspecione o DOM e confirme que `#sticky-bar` existe. Rode no console: `document.getElementById('sticky-bar').classList.add('visible')` — a barra deve deslizar de baixo.

---

## Task 6: JavaScript — Timer + Sticky

**Arquivo:** `index.html`
**Onde:** Antes de `</body></html>` (final do arquivo, linha 863)

- [ ] **Passo 1: Localizar o final do arquivo**

Encontre (as três linhas em branco seguidas de `</body></html>`):
```



</body></html>
```

- [ ] **Passo 2: Adicionar o bloco de script**

Substitua:
```



</body></html>
```

Por:
```

<script>
(function(){
  /* Cronômetro regressivo compartilhado — 30 min, persiste por sessão */
  var KEY = 'enem_t_end';
  var end = parseInt(sessionStorage.getItem(KEY) || '0');
  if(!end || end < Date.now()){
    end = Date.now() + 30 * 60 * 1000;
    sessionStorage.setItem(KEY, String(end));
  }

  function tick(){
    var diff = Math.max(0, end - Date.now());
    var m = String(Math.floor(diff / 60000)).padStart(2, '0');
    var s = String(Math.floor((diff % 60000) / 1000)).padStart(2, '0');
    var txt = m + ':' + s;
    document.querySelectorAll('.js-timer').forEach(function(el){
      el.textContent = txt;
    });
  }
  tick();
  setInterval(tick, 500);

  /* Sticky bar — aparece após 500px de scroll, fecha ao clicar × */
  var bar = document.getElementById('sticky-bar');
  if(bar && sessionStorage.getItem('sticky_dismissed') !== '1'){
    var shown = false;
    window.addEventListener('scroll', function(){
      if(!shown && window.pageYOffset > 500){
        shown = true;
        bar.classList.add('visible');
      }
    }, { passive: true });
  }
})();
</script>
</body></html>
```

- [ ] **Passo 3: Verificar o timer no browser**

Atualize a página. Os displays `.js-timer` (no timer bar do #planos, na sticky bar e no final CTA — esse ainda não foi adicionado) devem todos mostrar o mesmo valor e contar regressivamente. Abra outra aba com o mesmo arquivo: o timer deve continuar do mesmo ponto (sessionStorage persiste dentro da sessão do browser).

- [ ] **Passo 4: Verificar a sticky bar**

Role a página 500px para baixo. A barra azul deve deslizar para cima a partir do rodapé. Clique no × — ela some. Atualize a página e role novamente — ela não deve reaparecer (sessionStorage `sticky_dismissed = '1'` está setado). Para resetar, rode no console: `sessionStorage.clear()` e recarregue.

---

## Task 7: Hero — CTA + nota de urgência

**Arquivo:** `index.html`

### 7a — CTA do hero

- [ ] **Passo 1: Atualizar o texto do CTA principal do hero**

Encontre:
```
        <a href="#planos" class="btn-primary">Quero minha apostila agora →</a>
```

Substitua por:
```
        <a href="#planos" class="btn-primary">Garantir acesso com desconto →</a>
```

### 7b — Nota de urgência após o trust-row

- [ ] **Passo 2: Adicionar badge de urgência abaixo do trust-row**

Encontre:
```
      <div class="trust-row">
        <div>✅ Baseado na matriz oficial do INEP</div>
        <div>⚡ Download instantâneo</div>
        <div>🔄 Garantia de 7 dias</div>
      </div>
    </div>
  </section>
```

Substitua por:
```
      <div class="trust-row">
        <div>✅ Baseado na matriz oficial do INEP</div>
        <div>⚡ Download instantâneo</div>
        <div>🔄 Garantia de 7 dias</div>
      </div>
      <div class="hero-urgency">⚡ Oferta de lançamento · preço sobe em breve</div>
    </div>
  </section>
```

- [ ] **Passo 3: Verificar no browser**

Atualize. O botão amarelo do hero deve dizer "Garantir acesso com desconto →" e abaixo dos ícones de confiança deve aparecer uma linha pequena dourada "⚡ Oferta de lançamento · preço sobe em breve".

---

## Task 8: Testimoniais — adicionar cidade/estado

**Arquivo:** `index.html`

- [ ] **Passo 1: Atualizar João V.**

Encontre:
```
<b>João V.</b><span>Candidato ENEM 2026</span>
```

Substitua por:
```
<b>João V.</b><span>São Paulo — SP · ENEM 2026</span>
```

- [ ] **Passo 2: Atualizar Mariana C.**

Encontre:
```
<b>Mariana C.</b><span>Candidata ENEM 2026</span>
```

Substitua por:
```
<b>Mariana C.</b><span>Belo Horizonte — MG · ENEM 2026</span>
```

- [ ] **Passo 3: Atualizar Rafael S.**

Encontre:
```
<b>Rafael S.</b><span>Candidato ENEM 2026</span>
```

Substitua por:
```
<b>Rafael S.</b><span>Curitiba — PR · ENEM 2026</span>
```

- [ ] **Passo 4: Verificar no browser**

Atualize. Os 3 cards de depoimento devem mostrar o nome + cidade sob cada foto.

---

## Task 9: CTA final — texto + mini-timer

**Arquivo:** `index.html`
**Onde:** Seção `brush-cta` final (linha ~841–852)

- [ ] **Passo 1: Atualizar CTA e adicionar mini-timer**

Encontre:
```
        <a href="#planos" class="btn-primary">Ver planos e começar agora →</a>
      </div>
```

Substitua por:
```
        <a href="#planos" class="btn-primary">Garantir meu acesso com desconto →</a>
      </div>
      <div class="mini-timer-wrap">⚡ Oferta encerra em: <span class="js-timer">30:00</span></div>
```

- [ ] **Passo 2: Verificar no browser**

Atualize. O botão final deve dizer "Garantir meu acesso com desconto →" e abaixo dele deve aparecer uma linha "⚡ Oferta encerra em: MM:SS" em cinza com o número em amarelo, sincronizado com os outros timers.

---

## Verificação final

- [ ] Abra a LP em browser desktop e mobile (DevTools → responsive)
- [ ] **Hero:** botão diz "Garantir acesso com desconto →", nota de urgência visível abaixo do trust-row
- [ ] **Planos:** timer bar azul contando regressivamente, Básico com value total "hoje R$9,90", Completo com bônus em amarelo, total "hoje R$19,90", ribbon com "50% OFF", CTA "Garantir 50% OFF agora →", guarantee badge verde
- [ ] **Sticky bar:** aparece após rolar 500px, timer sincronizado, botão leva ao #planos, × a dispensa
- [ ] **Testimoniais:** João V. (SP), Mariana C. (MG), Rafael S. (PR)
- [ ] **CTA final:** texto "Garantir meu acesso com desconto →", mini-timer sincronizado
- [ ] **Links de checkout:** ambos os planos ainda apontam para os URLs originais da PerfectPay
- [ ] **Responsivo:** sem quebras de layout em mobile (barra sticky empilha verticalmente)
