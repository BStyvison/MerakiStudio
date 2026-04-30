---
client: leila-fonseca
type: brand-kit
version: "1.0"
updated: "2026-04"
---

# Brand Kit — Leila Fonseca Silva

> Documento de referência visual para Diana Design (Step 11). Carregue este arquivo antes de criar qualquer layout para este cliente.

---

## 1. Paleta de Cores

| Nome | Hex | RGB | Uso |
|------|-----|-----|-----|
| Verde institucional | `#4F672E` | rgb(79, 103, 46) | Cor primária — fundos principais, bordas, elementos estruturais, textos sobre fundo claro |
| Off-white quente | `#F6F5F0` | rgb(246, 245, 240) | Fundo neutro padrão — nunca substituir por branco puro (#FFFFFF) |
| Dourado claro | `#D4AF37` | rgb(212, 175, 55) | Início do degradê dourado — destaques, títulos em destaque, elementos do logo |
| Dourado escuro | `#8B6914` | rgb(139, 105, 20) | Fim do degradê dourado — sombras, bordas douradas, contrastes suaves |
| Texto principal | `#1A1A1A` | rgb(26, 26, 26) | Quase-preto para leitura — nunca preto puro |

### Regras de combinação
- **Fundo verde + texto off-white:** leitura principal em fundos escuros
- **Fundo off-white + texto verde:** leitura principal em fundos claros
- **Dourado:** sempre como acento — títulos especiais, bordas decorativas, elementos do logo. Nunca como cor de fundo de texto
- **Degradê dourado:** linear de #D4AF37 para #8B6914, direção: vertical (topo → baixo) ou diagonal (↘)

---

## 2. Tipografia

### Sistema tipográfico
| Papel | Fonte | Peso | Uso |
|-------|-------|------|-----|
| Títulos / hooks | Playfair Display | Bold / SemiBold | Slide 1 de carrossel, texto da imagem em feed, títulos de stories |
| Subtítulos | Playfair Display | Regular | Subtítulos de slide, números de lista destacados |
| Corpo / desenvolvimento | Montserrat | Light / Regular | Texto de slides 2+, captions, textos corridos |
| Labels / destaques pequenos | Montserrat | SemiBold | Tags, labels, CTAs em botão |

### Fallbacks (caso as fontes não estejam disponíveis)
- Playfair Display → Georgia → serif
- Montserrat → Open Sans → Helvetica Neue → sans-serif

### Tamanhos de referência (1080×1080px)
- Título principal: 52-64px
- Subtítulo: 36-42px
- Corpo: 28-32px
- Label/tag: 22-26px

---

## 3. Logo

### Descrição
Monograma "LF" com coroa de louros, degradê dourado (#D4AF37 → #8B6914), sobre fundo branco ou off-white.

### Versões disponíveis (pasta `assets/logo/`)
| Arquivo | Descrição | Uso recomendado |
|---------|-----------|----------------|
| `logo-principal.png` | Versão completa — dourado degradê, fundo transparente | Posts com fundo off-white ou verde |
| `logo-monocromatico-verde.png` | Versão monocromática em #4F672E | Posts com fundo claro |
| `logo-monocromatico-branco.png` | Versão monocromática em branco | Posts com fundo verde ou escuro |

> ⚠️ Arquivos ainda não enviados pelo cliente — estrutura documentada para quando forem disponibilizados.

### Regras de uso
- Posição padrão: canto inferior direito (feed) ou superior esquerdo (stories)
- Tamanho: não ultrapassar 12% da área total do layout
- Nunca sobreposto sobre texto ou elemento de destaque
- Nunca distorcido ou recolorido fora das versões aprovadas
- Área de respiro mínima ao redor do logo: 20px em todos os lados

---

## 4. Fotos e Mídia Real

### Política de uso de mídia
**Prioridade 1 — Fotos reais da Dra. Leila:** ensaios profissionais, ambiente do escritório, cotidiano
**Prioridade 2 — Imagens contextuais neutras:** documentos, ambientes jurídicos sem identificação de pessoa
**Proibido:** banco de imagens genérico com pessoas (rostos que não são a cliente)

### Acervo disponível (pasta `assets/fotos/`)
| Subpasta | Conteúdo | Status |
|----------|----------|--------|
| `ensaio-profissional/` | Fotos formais de ensaio — posadas, ambiente de escritório | ⚠️ Aguardando envio |
| `ambiente/` | Fotos do escritório, mesa de trabalho, livros, elementos jurídicos | ⚠️ Aguardando envio |
| `informal/` | Fotos mais próximas, expressão acessível, bastidores | ⚠️ Aguardando envio |

### Diretrizes de tratamento de foto
- Temperatura de cor: ligeiramente quente (combina com o off-white e o dourado da marca)
- Filtro: leve — não saturar, manter naturalidade
- Sem filtros pesados ou visuais de app — a autenticidade é o diferencial

---

## 5. Elementos Visuais Recorrentes

### Bordas e molduras
- **Borda fina dourada:** 1-2px, cor #D4AF37, usada para separar elementos ou enriquecer layouts de carrossel
- **Linha divisória verde:** 1px, cor #4F672E, usada para separar seções dentro de um slide
- **Moldura com coroa:** reservada para posts especiais (datas comemorativas, marcos importantes) — não usar rotineiramente

### Degradês
- **Dourado:** linear #D4AF37 → #8B6914 (vertical ou diagonal ↘)
- **Verde suave:** #4F672E com 80% opacidade sobre foto — para textos legíveis sobre imagem
- **Off-white → transparente:** para transições suaves entre seção de texto e área vazia

### Destaques e tags
- Tags de label: fundo verde #4F672E + texto off-white, cantos arredondados (4px)
- Números de lista em carrossel: Playfair Display Bold em dourado degradê, grande, como elemento visual

### Ícones
- Estilo: linha fina (outline), não preenchidos
- Cor: verde #4F672E ou dourado — nunca cores fora da paleta
- Uso: complementar, nunca substitui o texto

---

## 6. Padrões por Formato de Conteúdo

### Feed Estático (1080×1080px)
- Fundo: off-white #F6F5F0 ou verde #4F672E
- Texto da imagem: Playfair Display Bold, máx 3 linhas, centralizado ou alinhado à esquerda
- Logo: canto inferior direito, discreto
- Foto da Dra. Leila (quando disponível): ocupa 40-60% do layout, sem corte forçado
- Elemento dourado: borda fina ou tag de área no topo

### Carrossel — Capa (Slide 1) (1080×1080px)
- Impacto visual alto — o hook deve saltar aos olhos
- Título em Playfair Display Bold, grande (52-64px), cor off-white sobre verde ou verde sobre off-white
- Número ou elemento dourado como âncora visual
- Logo discreto no canto

### Carrossel — Slides intermediários (1080×1080px)
- Fundo off-white, texto verde — leve e legível
- Número do slide em dourado degradê, grande, no canto superior
- Texto em Montserrat Regular, máx 4 linhas por slide
- Linha divisória sutil entre número e conteúdo

### Carrossel — Slide final / CTA (1080×1080px)
- Fundo verde #4F672E
- Texto CTA em off-white, Playfair Display
- Logo em branco monocromático
- Tag ou elemento dourado como destaque

### Stories (1080×1920px)
- Zona segura: manter conteúdo nos 80% centrais (evitar cortes em 20% superior e inferior)
- Frame 1 (gancho): tipografia grande, impacto
- Frames intermediários: layout clean, uma ideia por frame
- Stickers: integrar visualmente (não sobrepor sobre o texto)
- Paleta: mesma do feed — não criar linguagem visual separada para stories

### Criativos de Anúncio (1080×1080px e 1080×1350px)
- Texto do criativo: máx 3 linhas, Playfair Display Bold
- Hierarquia clara: problema → solução → CTA
- CTA visual com fundo verde ou dourado, texto off-white
- Sem poluição visual — anúncio deve parar o scroll em 1 segundo

---

## 7. Checklist de Consistência

Antes de finalizar qualquer layout para este cliente, verificar:

- [ ] Cores dentro da paleta aprovada (#4F672E, #F6F5F0, dourado degradê)
- [ ] Fontes: Playfair Display em títulos, Montserrat em corpo
- [ ] Logo presente e dentro das regras de posição e tamanho
- [ ] Nenhum banco de imagem genérico com rostos de pessoas
- [ ] Dourado usado como acento, nunca como cor dominante
- [ ] Fundo nunca em branco puro (#FFFFFF) — usar sempre o off-white #F6F5F0
- [ ] Tom visual: sóbrio e acolhedor — nem frio demais, nem informal
