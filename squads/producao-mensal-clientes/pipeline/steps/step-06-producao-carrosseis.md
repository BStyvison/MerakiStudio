---
execution: subagent
agent: carlos-carrossel
model_tier: powerful
format: instagram-feed
inputFile: squads/producao-mensal-clientes/output/calendario-mensal.md
outputFile: squads/producao-mensal-clientes/output/carrosseis.md
---

# Step 06: Produção de Carrosséis

Carlos Carrossel produz o copy completo de todos os carrosséis do mês com base no calendário aprovado. Executa em paralelo com os demais criadores.

## Context Loading

- `squads/producao-mensal-clientes/output/calendario-mensal.md` — todas as pautas de [CARROSSEL]
- `squads/producao-mensal-clientes/output/briefing-cliente.md` — tom de voz e restrições
- `squads/producao-mensal-clientes/pipeline/data/anti-patterns.md` — erros a evitar
- `_opensquad/core/best-practices/instagram-feed.md` — regras de plataforma para carrossel

## Instructions

### Process

1. **Extrair todas as pautas de [CARROSSEL]** do calendário. Confirmar quantos serão criados.
2. **Para cada carrossel**, ler pauta completa com hook, ângulo, estrutura sugerida e CTA.
3. **Slide 1 (capa)** — afirmação ou pergunta provocativa, máx 15 palavras, sem explicação.
4. **Slides 2-6 (desenvolvimento)** — uma ideia por slide, máx 15 palavras, progressão lógica.
5. **Slide 7 (dado/prova)** — estatística, caso ou contraste que valida o argumento.
6. **Slide 8 (CTA)** — pergunta retórica + ação específica.
7. **Caption** — hook diferente do Slide 1, desenvolvimento complementar, CTA distinto do Slide 8.

## Output Format

```markdown
## Carrosséis — [Cliente] | [Mês/Ano]

---

### [CARROSSEL NN] [Título]

**SLIDE 1 (CAPA):** [máx 15 palavras]
**SLIDE 2:** [label] [afirmação máx 15 palavras]
**SLIDE 3:** [próximo ponto]
[...]
**SLIDE 7 (DADO):** [estatística ou prova]
**SLIDE 8 (CTA):** [pergunta] / [ação]

**CAPTION:**
[hook diferente] / [desenvolvimento] / [CTA distinto] [emoji]
[#hashtags]

---
```

## Output Example

```markdown
## Carrosséis — Dra. Carla Mendes | Maio 2026

---

### [CARROSSEL 01] 5 erros que sabotam sua dieta

**SLIDE 1 (CAPA):**
você faz tudo certo mas não emagrece? o erro pode ser um desses 5.

**SLIDE 2:** Erro #1 — comer "saudável" sem saber a quantidade certa para o seu corpo.
**SLIDE 3:** Erro #2 — pular refeições para compensar o excesso de ontem.
**SLIDE 4:** Erro #3 — tomar suplemento sem necessidade. o que não falta, sobra.
**SLIDE 5:** Erro #4 — seguir dieta de influencer sem a sua biometria ou rotina.
**SLIDE 6:** Erro #5 — achar que o problema é falta de disciplina. (quase nunca é)

**SLIDE 7 (DADO):**
levantamento 2025: 78% das pessoas que não conseguem manter uma dieta têm um erro de ESTRATÉGIA, não de força de vontade.

**SLIDE 8 (CTA):**
qual desses você se identificou?
me conta nos comentários — vou te responder. 🥗

**CAPTION:**
a maioria das pessoas que me procura já tentou de tudo. e sabe o que quase sempre descobrimos? o problema não era a dieta — era a estratégia.

esses 5 erros aparecem em 8 de cada 10 casos. você se identificou com algum? ↓

#nutricao #alimentacaosaudavel #emagrecimento #estrategiaalimentar
```

## Veto Conditions

Rejeitar e refazer se:
1. Slide 1 com mais de 15 palavras ou com explicação — capa que explica antes de fisgar não converte
2. Menos de 6 slides — percebido como conteúdo raso, baixo save rate

## Quality Criteria

- [ ] Slide 1: máx 15 palavras, sem explicação
- [ ] Desenvolvimento: máx 15 palavras por slide, uma ideia cada
- [ ] Entre 6 e 10 slides no total
- [ ] Slide de dado/prova presente
- [ ] Caption complementa sem repetir os slides
