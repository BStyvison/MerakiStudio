---
task: "Criar Layouts Visuais HTML/CSS"
order: 1
input: |
  - posts_feed: Copy completo dos posts estáticos
  - carrosseis: Copy completo dos carrosséis (texto por slide)
  - stories: Roteiros das sequências de stories
  - briefing_cliente: Briefing com identidade visual do cliente (se existir)
output: |
  - designs: Arquivos HTML/CSS auto-contidos por post e slide, prontos para renderização
---

# Criar Layouts Visuais HTML/CSS

Produz os layouts visuais de todos os posts aprovados como arquivos HTML/CSS auto-contidos. Ativa apenas quando o cliente usa design. Cobre posts de feed, slides de carrossel e frames de stories.

## Process

1. **Carregar identidade visual do cliente** — verificar se existe `template-reference.html` e `visual-identity.md`. Se existirem, usar como base do design system. Se não existirem, perguntar ao usuário: cores primária e secundária, fonte preferida, estilo (moderno/clássico/minimalista/bold).
2. **Definir o design system** — documentar: paleta (primária, secundária, fundo, texto), fonte (family + fallbacks), escala tipográfica (hero/heading/body/caption em px), espaçamento base, border-radius padrão.
3. **Criar HTML do primeiro item** (post estático ou Slide 1 do carrossel) — aplicar design system. Body com dimensões exatas do viewport. Texto nos tamanhos mínimos de plataforma.
4. **Renderizar e verificar o primeiro item** — usar browser_screenshot para verificar: texto legível, sem conteúdo clipped, hierarquia visual clara, contraste adequado.
5. **Corrigir se necessário** — ajustar e re-renderizar até o primeiro item estar aprovado. Não prosseguir para o lote com problemas.
6. **Gerar o lote completo** — criar um arquivo HTML por slide/frame. Nomear com padrão: `feed-01.html`, `carrossel-01-slide-01.html`, `stories-01-frame-01.html`.

## Output Format

Arquivos HTML auto-contidos salvos em `squads/producao-mensal-clientes/output/designs/` com a estrutura:

```
designs/
  feed-01.html
  carrossel-01-slide-01.html
  carrossel-01-slide-02.html
  [...]
  carrossel-01-slide-08.html
  stories-01-frame-01.html
  [...]
```

Cada arquivo HTML segue o padrão:

```html
<!DOCTYPE html>
<html>
<head>
<style>
  @import url('https://fonts.googleapis.com/css2?family=[FONTE]&display=swap');
  body {
    width: [1080]px;
    height: [1440 ou 1920]px;
    margin: 0; padding: 0; overflow: hidden;
    background: [COR_FUNDO];
    font-family: '[FONTE]', sans-serif;
  }
  /* design system classes */
</style>
</head>
<body>
  <!-- conteúdo do post/slide/frame -->
</body>
</html>
```

## Output Example

```html
<!-- feed-01.html — Post estático: "você NÃO precisa de 2 horas na cozinha" -->
<!DOCTYPE html>
<html>
<head>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;800&display=swap');
  body { width:1080px; height:1440px; margin:0; padding:0; overflow:hidden;
         background:#F7F3EF; font-family:'Montserrat',sans-serif; }
  .container { display:flex; flex-direction:column; justify-content:center;
               align-items:center; height:100%; padding:96px; text-align:center; }
  .eyebrow { font-size:26px; font-weight:600; color:#8B7355; letter-spacing:4px;
             text-transform:uppercase; margin-bottom:48px; }
  .headline { font-size:74px; font-weight:800; color:#2C2416; line-height:1.15;
              margin-bottom:40px; }
  .headline .nao { color:#D4824A; }
  .subtext { font-size:34px; font-weight:400; color:#6B5B45; line-height:1.4; }
</style>
</head>
<body>
  <div class="container">
    <div class="eyebrow">nutrição na prática</div>
    <div class="headline">
      você <span class="nao">NÃO</span> precisa de 2 horas na cozinha para comer bem.
    </div>
    <div class="subtext">e eu vou te provar isso essa semana.</div>
  </div>
</body>
</html>
```

## Quality Criteria

- [ ] HTML auto-contido: sem CSS externo, sem CDN além de Google Fonts via @import
- [ ] Body com dimensões exatas do viewport (1080x1440 feed, 1080x1920 stories)
- [ ] Todos os textos acima dos mínimos: body ≥34px, heading ≥43px, hero ≥58px
- [ ] Contraste WCAG AA (4.5:1) verificado para texto sobre fundo
- [ ] Primeiro item renderizado e verificado antes do lote

## Veto Conditions

Rejeitar e refazer se:
1. Texto menor que 34px em qualquer elemento de body — ilegível no mobile
2. CSS com dependência externa além de Google Fonts — o HTML não é auto-contido e pode falhar na renderização
