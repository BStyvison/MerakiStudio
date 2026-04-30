---
task: "Revisar Conteúdo Mensal"
order: 1
input: |
  - posts_feed: Copy dos posts estáticos
  - carrosseis: Copy dos carrosséis
  - stories: Roteiros dos stories
  - criativos_anuncio: Copies dos criativos de anúncio
  - roteiros_video: Roteiros dos reels
  - calendario_mensal: Calendário aprovado com pautas originais
  - briefing_cliente: Briefing com tom de voz e critérios do cliente
output: |
  - revisao_mensal: Relatório de revisão com veredicto por peça (score 1-10) e resumo executivo
---

# Revisar Conteúdo Mensal

Revisa todo o conteúdo produzido no mês, emitindo veredicto (APROVADO / CONDICIONAL / REJEITADO) com score de 1 a 10 por peça. Condicionais e rejeitadas recebem instrução de ajuste com referência exata.

## Process

1. **Ler o briefing e o calendário aprovado** — absorver: tom de voz do cliente, ângulo emocional de cada pauta, CTA esperado, restrições de conteúdo.
2. **Revisar cada peça individualmente** — para cada post/carrossel/stories/anúncio/roteiro: avaliar em 4 dimensões:
   - (a) **Aderência ao briefing**: o conteúdo serve ao objetivo e ao cliente especificado?
   - (b) **Qualidade do hook**: funciona standalone? usa padrão validado (confronto, negação, twist)?
   - (c) **Coerência de tom**: lowercase, primeira pessoa, sem jargão corporativo?
   - (d) **Eficácia do CTA**: específico, distinto, convida conversa e não venda direta?
3. **Atribuir score e veredicto** — APROVADO (7-10) / CONDICIONAL (5-6) / REJEITADO (≤4).
4. **Para condicionais e rejeitadas**: indicar o ajuste exato com referência (linha N da caption, Slide X, Frame Y). Nunca feedback vago.
5. **Consolidar** — contar aprovadas / condicionais / rejeitadas. Calcular score médio.
6. **Redigir resumo executivo** — forças do mês, padrão de problemas (se houver), recomendações de ajuste antes de enviar ao cliente.

## Output Format

```markdown
## Revisão de Conteúdo — [Nome do Cliente] | [Mês/Ano]

**Score médio: X.X/10**
**Aprovadas:** X | **Condicionais:** X | **Rejeitadas:** X

---

### APROVADAS

**[Tipo NN] [Título]** — Score: X/10
[Justificativa em 1-2 linhas: o que funcionou bem]

[...]

---

### CONDICIONAIS (ajuste necessário antes de enviar ao cliente)

**[Tipo NN] [Título]** — Score: X/10
AJUSTE: [instrução específica com referência exata — linha, slide ou frame]

[...]

---

### REJEITADAS (reescrever)

**[Tipo NN] [Título]** — Score: X/10
PROBLEMA: [o que está errado e por quê]
DIREÇÃO: [como reescrever]

---

### RESUMO EXECUTIVO
**Forças do mês:** [o que está consistentemente bom]
**Padrão de problema:** [se houver problema recorrente]
**Recomendação:** [próximos passos antes de enviar ao cliente]
```

## Output Example

```markdown
## Revisão de Conteúdo — Nutri Carla Mendes | Maio 2026

**Score médio: 8.2/10**
**Aprovadas:** 9 | **Condicionais:** 2 | **Rejeitadas:** 0

---

### APROVADAS

**[FEED 01] Você NÃO precisa de 2h na cozinha** — Score: 9/10
Hook forte e específico, tom perfeito (lowercase, primeira pessoa), CTA de save bem posicionado.

**[CARROSSEL 01] 5 erros que sabotam sua dieta** — Score: 9.5/10
Estrutura exemplar: Slide 1 funciona standalone, dado de impacto no Slide 7, CTA de comentário específico. Alto potencial de save rate.

**[REEL 01] O que acontece quando você pula o café** — Score: 8.5/10
Hook nos primeiros 2s, 3 pontos bem distribuídos, texto na tela indicado em todos. CTA com palavra-chave específica ("CAFÉ").

**[ANÚNCIO 01 — Var. A] Dor** — Score: 8/10
Primary text com hook nos primeiros 80 chars. Variação de ângulo bem distinta das outras.

[...]

---

### CONDICIONAIS (ajuste necessário antes de enviar ao cliente)

**[STORIES 01] Engajamento da semana** — Score: 6/10
AJUSTE: Frame 1 tem 4 linhas de texto — reduzir para máx 2 linhas. Frame 3 sem sticker interativo — adicionar enquete ou caixa de perguntas.

**[FEED 03] O erro que sabota quem come certo** — Score: 6.5/10
AJUSTE: Linha 4 da caption: "a Dra. Carla recomenda que..." — reescrever em primeira pessoa: "o que eu recomendo é...". Tom corporativo pontual que quebra a voz do perfil.

---

### RESUMO EXECUTIVO
**Forças do mês:** hooks variados e bem calibrados, carrosséis com estrutura excelente, roteiros de vídeo com texto na tela bem indicado.
**Padrão de problema:** 2 peças com quebra de tom (linguagem corporativa pontual + excesso de texto no stories).
**Recomendação:** ajustar os 2 condicionais antes de enviar ao cliente. Os 9 aprovados estão prontos para publicação.
```

## Quality Criteria

- [ ] Cada peça revisada com score 1-10 e justificativa baseada nas 4 dimensões
- [ ] Condicional e Rejeitada: instrução com referência exata (linha, slide ou frame)
- [ ] Score médio calculado e apresentado
- [ ] Resumo executivo com forças, padrão de problemas e recomendação

## Veto Conditions

Rejeitar e refazer se:
1. Alguma peça sem score numérico — veredicto sem número não é acionável
2. Condicional sem instrução de ajuste específica — "melhorar o tom" sem referência exata é inútil para o criador
