---
execution: subagent
agent: sofia-stories
model_tier: powerful
format: instagram-stories
inputFile: squads/producao-mensal-clientes/output/calendario-mensal.md
outputFile: squads/producao-mensal-clientes/output/stories.md
---

# Step 07: Produção de Stories

Sofia Stories produz os roteiros de todas as sequências de stories do mês com base no calendário aprovado. Executa em paralelo com os demais criadores.

## Context Loading

- `squads/producao-mensal-clientes/output/calendario-mensal.md` — todas as pautas de [STORIES]
- `squads/producao-mensal-clientes/output/briefing-cliente.md` — tom de voz e restrições
- `_opensquad/core/best-practices/instagram-stories.md` — regras de plataforma para stories

## Instructions

### Process

1. **Extrair todas as pautas de [STORIES]** do calendário. Confirmar quantas sequências serão criadas.
2. **Para cada sequência**, ler objetivo (engajamento, tráfego, conversão) e notas do planejador.
3. **Frame 1** — gancho em máx 2 linhas. Pergunta, afirmação ou dado surpreendente.
4. **Frames intermediários** — desenvolvimento, máx 3 linhas por frame. Pelo menos 1 com sticker interativo.
5. **Frame final** — CTA com ação específica e benefício claro.
6. **Indicar sticker interativo** (tipo + opções se enquete) em pelo menos 1 frame por sequência.

## Output Format

```markdown
## Stories — [Cliente] | [Mês/Ano]

---

### [STORIES NN] [Objetivo/Título]
**Objetivo:** [engajamento / tráfego / conversão]

**FRAME 1**
Texto: "[gancho — máx 2 linhas]"
Sticker: [tipo e opções se aplicável]

**FRAME [N]**
Texto: "[máx 3 linhas]"
Sticker: [se houver]

**FRAME [FINAL] (CTA)**
Texto: "[ação + benefício]"
Sticker: [link / caixa de perguntas]

---
```

## Output Example

```markdown
## Stories — Dra. Carla Mendes | Maio 2026

---

### [STORIES 01] Engajamento + tráfego para carrossel
**Objetivo:** enquete → dado → link para carrossel

**FRAME 1**
Texto: "você pula alguma refeição durante o dia? 👇"
Sticker: Enquete — SIM, quase sempre | NÃO, raramente

**FRAME 2**
Texto: "quem pula refeições come 30% mais calorias no jantar 🤯"

**FRAME 3**
Texto: "publiquei um carrossel com os 5 erros mais comuns na alimentação — incluindo esse"
Sticker: Link para o post do carrossel

**FRAME 4 (CTA)**
Texto: "qual é o seu maior desafio com alimentação?"
Sticker: Caixa de perguntas — "Me conta aqui 👇"
```

## Veto Conditions

Rejeitar e refazer se:
1. Sequência sem nenhum sticker interativo — stories sem interação perdem o diferencial do formato
2. Frame 1 com mais de 3 linhas — usuário avança em 2-3 segundos; texto longo não é lido

## Quality Criteria

- [ ] Número de sequências bate com as quantidades do calendário
- [ ] Entre 3 e 7 frames por sequência
- [ ] Pelo menos 1 sticker interativo por sequência
- [ ] Frame 1: gancho em máx 2 linhas
- [ ] Frame final com CTA e ação específica
