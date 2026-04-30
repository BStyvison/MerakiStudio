---
execution: subagent
agent: victor-video
model_tier: powerful
format: instagram-reels
inputFile: squads/producao-mensal-clientes/output/calendario-mensal.md
outputFile: squads/producao-mensal-clientes/output/roteiros-video.md
---

# Step 09: Produção de Roteiros de Vídeo

Victor Video produz os roteiros completos de todos os reels do mês com base no calendário aprovado. Executa em paralelo com os demais criadores.

## Context Loading

- `squads/producao-mensal-clientes/output/calendario-mensal.md` — todas as pautas de [REEL]
- `squads/producao-mensal-clientes/output/briefing-cliente.md` — tom de voz, persona e restrições
- `squads/producao-mensal-clientes/pipeline/data/anti-patterns.md` — erros a evitar
- `_opensquad/core/best-practices/instagram-reels.md` — regras de plataforma para reels

## Instructions

### Process

1. **Extrair todas as pautas de [REEL]** do calendário. Confirmar quantos roteiros serão criados.
2. **Para cada reel**, ler objetivo (alcance, engajamento, autoridade), hook proposto e notas do planejador.
3. **Hook de abertura (0-3s)** — frase que para o scroll. Pergunta, dado surpreendente ou afirmação contraintuitiva. Máx 10 palavras faladas.
4. **Desenvolvimento (4-25s)** — 3-5 blocos de conteúdo, um ponto por bloco, linguagem coloquial.
5. **CTA final (últimos 3-5s)** — ação específica com benefício claro.
6. **Indicações de produção** — sugestão de cortes, ritmo, texto na tela (se aplicável).
7. **Caption** — hook diferente do roteiro, complementar, CTA distinto.

## Output Format

```markdown
## Roteiros de Vídeo — [Cliente] | [Mês/Ano]

---

### [REEL NN] [Título]
**Objetivo:** [alcance / engajamento / autoridade]
**Duração estimada:** [15-30s / 30-60s]

**[0-3s] HOOK:**
"[frase de abertura — máx 10 palavras]"
*Produção: [instrução de enquadramento/texto na tela]*

**[4-Xs] DESENVOLVIMENTO:**
Bloco 1: "[fala]"
Bloco 2: "[fala]"
[...]
*Produção: [ritmo, cortes, texto na tela]*

**[Xs-fim] CTA:**
"[ação + benefício]"
*Produção: [instrução de fechamento]*

**CAPTION:**
[hook diferente] / [desenvolvimento] / [CTA distinto] [emoji]
[#hashtags]

---
```

## Output Example

```markdown
## Roteiros de Vídeo — Dra. Carla Mendes | Maio 2026

---

### [REEL 01] Por que você não consegue manter a dieta
**Objetivo:** alcance + autoridade
**Duração estimada:** 30-45s

**[0-3s] HOOK:**
"se você já tentou emagrecer mais de duas vezes, esse vídeo é pra você."
*Produção: câmera frontal, texto na tela: "Já tentou de tudo?"*

**[4-35s] DESENVOLVIMENTO:**
Bloco 1: "a maioria das pessoas que me procura não tem problema de disciplina."
Bloco 2: "o problema é que ninguém ensinou a estratégia certa pra cada corpo."
Bloco 3: "comer de 3 em 3 horas pode ser errado pra você. jejum pode ser errado pra outra pessoa."
Bloco 4: "não existe fórmula universal — existe o que funciona para o seu metabolismo."
*Produção: corte rápido entre blocos, texto na tela em cada virada de argumento*

**[36-45s] CTA:**
"nos comentários, me conta: qual foi a dieta mais difícil que você já tentou?"
*Produção: câmera próxima, tom acolhedor, sem música alta*

**CAPTION:**
você não é fraca. a estratégia estava errada.

9 em cada 10 pessoas que não conseguem manter a dieta têm o mesmo problema: um plano que não foi feito para elas.

me conta nos comentários qual foi a dieta mais difícil que você já tentou. vou te responder. 👇

#nutricao #reelinsta #emagrecimento #alimentacaosaudavel #dicasdenutricao
```

## Veto Conditions

Rejeitar e refazer se:
1. Hook com mais de 10 palavras faladas — os primeiros 3 segundos são o único momento de parar o scroll
2. Desenvolvimento com mais de 5 blocos em reel de menos de 45s — ritmo quebrado, usuário abandona
3. CTA genérico ("me segue", "curte o vídeo") — sem ação específica não gera engajamento real

## Quality Criteria

- [ ] Número de roteiros bate com as quantidades do calendário
- [ ] Hook: máx 10 palavras, para o scroll
- [ ] Desenvolvimento: 3-5 blocos, um ponto por bloco
- [ ] CTA final com ação específica e benefício
- [ ] Indicações de produção presentes em cada bloco
- [ ] Caption complementa sem repetir o roteiro
