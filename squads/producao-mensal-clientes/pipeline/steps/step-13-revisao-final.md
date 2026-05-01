---
execution: inline
agent: renata-revisao
model_tier: powerful
on_reject: 5
inputFiles:
  - squads/producao-mensal-clientes/output/briefing-cliente.md
  - squads/producao-mensal-clientes/output/posts-feed.md
  - squads/producao-mensal-clientes/output/carrosseis.md
  - squads/producao-mensal-clientes/output/stories.md
  - squads/producao-mensal-clientes/output/criativos-anuncio.md
  - squads/producao-mensal-clientes/output/roteiros-video.md
outputFile: squads/producao-mensal-clientes/output/relatorio-revisao.md
---

# Step 13: Revisão Final

Renata Revisão faz a auditoria completa de todos os conteúdos do mês — avalia coerência de tom, qualidade técnica por formato, aderência ao briefing e consistência entre peças. Entrega um relatório detalhado com score e recomendações.

## Context Loading

- `squads/producao-mensal-clientes/output/briefing-cliente.md` — parâmetros do cliente, tom e restrições
- `squads/producao-mensal-clientes/output/posts-feed.md` — todos os posts estáticos
- `squads/producao-mensal-clientes/output/carrosseis.md` — todos os carrosséis
- `squads/producao-mensal-clientes/output/stories.md` — todas as sequências de stories
- `squads/producao-mensal-clientes/output/criativos-anuncio.md` — todos os criativos de anúncio
- `squads/producao-mensal-clientes/output/roteiros-video.md` — todos os roteiros de reel
- `squads/producao-mensal-clientes/pipeline/data/quality-criteria.md` — rubrica de avaliação 1-10
- `squads/producao-mensal-clientes/pipeline/data/anti-patterns.md` — padrões a identificar
- `squads/producao-mensal-clientes/pipeline/data/tone-of-voice.md` — referência de tom
- `clients/{slug}/_memory/client-memories.md` — aprendizados de runs anteriores (se existir) — padrões rejeitados por este cliente são veto automático, independente do score geral

## Instructions

### Process

1. **Carregar briefing** — confirmar cliente, tom de voz definido e restrições absolutas.
2. **Revisar cada formato** separadamente — feed, carrossel, stories, anúncio, reel.
3. **Para cada peça**, aplicar rubrica de qualidade (1-10) nos critérios: gancho, desenvolvimento, CTA, tom, aderência ao briefing.
4. **Calcular score geral** por formato e score médio do mês.
5. **Identificar violações de veto** — qualquer anti-padrão de severidade crítica ou alta.
6. **Emitir veredicto**:
   - **APROVADO** (score ≥ 8.0, sem vetos críticos) → conteúdo segue para aprovação final
   - **CONDICIONAL** (score 6.5-7.9, sem vetos críticos) → ajustes pontuais antes da entrega
   - **REJEITADO** (score < 6.5 ou veto crítico identificado) → retorna ao Step 5 para retrabalho
7. **Detalhar problemas específicos** com indicação exata da peça e da correção necessária.

## Output Format

```markdown
# Relatório de Revisão — [Cliente] | [Mês/Ano]

**Veredicto:** [APROVADO / CONDICIONAL / REJEITADO]
**Score geral:** [X.X]/10
**Data da revisão:** [data]

---

## Scores por Formato

| Formato | Score | Status |
|---------|-------|--------|
| Posts estáticos | X.X | ✅ / ⚠️ / ❌ |
| Carrosséis | X.X | ✅ / ⚠️ / ❌ |
| Stories | X.X | ✅ / ⚠️ / ❌ |
| Anúncios | X.X | ✅ / ⚠️ / ❌ |
| Roteiros | X.X | ✅ / ⚠️ / ❌ |

---

## Pontos Fortes

- [destaque 1]
- [destaque 2]

## Problemas Identificados

### [Peça — ex: FEED 02]
- **Problema:** [descrição]
- **Severidade:** [crítico / alto / médio]
- **Correção sugerida:** [instrução direta]

---

## Recomendações para Próxima Run

- [aprendizado 1]
- [aprendizado 2]
```

## Output Example

```markdown
# Relatório de Revisão — Dra. Carla Mendes | Maio 2026

**Veredicto:** CONDICIONAL
**Score geral:** 7.4/10
**Data da revisão:** 29/04/2026

---

## Scores por Formato

| Formato | Score | Status |
|---------|-------|--------|
| Posts estáticos | 8.2 | ✅ |
| Carrosséis | 7.8 | ✅ |
| Stories | 6.5 | ⚠️ |
| Anúncios | 7.9 | ✅ |
| Roteiros | 6.6 | ⚠️ |

---

## Pontos Fortes

- Carrosséis com progressão lógica sólida e slides de dado com estatísticas reais
- Posts com ganchos variados — nenhum hook duplicado no mês

## Problemas Identificados

### STORIES 03
- **Problema:** Frame 1 com 4 linhas — viola o limite de 2 linhas para gancho
- **Severidade:** alto
- **Correção sugerida:** comprimir frame 1 para uma afirmação ou pergunta única de até 2 linhas

### REEL 02
- **Problema:** Hook de abertura com 14 palavras faladas — excede o limite de 10 palavras para os primeiros 3s
- **Severidade:** alto
- **Correção sugerida:** reformular o hook para uma pergunta direta de no máximo 8 palavras

---

## Recomendações para Próxima Run

- Pedir a Sofia Stories que mantenha o Frame 1 abaixo de 2 linhas desde o início
- Revisar hooks de reel antes de fechar o roteiro — limite de 10 palavras é inegociável
```

## Veto Conditions

Rejeitar e refazer se:
1. Veredicto APROVADO com veto crítico ativo — um anti-padrão crítico invalida o aprovado
2. Relatório sem indicação da peça específica e da correção necessária — feedback genérico não permite retrabalho

## Quality Criteria

- [ ] Todas as peças do mês revisadas (nenhum formato omitido)
- [ ] Score calculado para cada formato individualmente
- [ ] Problemas identificados com peça específica e correção direta
- [ ] Veredicto consistente com os scores: APROVADO ≥ 8.0 | CONDICIONAL 6.5-7.9 | REJEITADO < 6.5
- [ ] Recomendações para a próxima run presentes
