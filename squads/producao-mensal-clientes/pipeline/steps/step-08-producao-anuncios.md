---
execution: subagent
agent: andre-anuncio
model_tier: powerful
format: instagram-feed
inputFile: squads/producao-mensal-clientes/output/calendario-mensal.md
outputFile: squads/producao-mensal-clientes/output/criativos-anuncio.md
---

# Step 08: Produção de Criativos de Anúncio

André Anúncio produz os textos completos de todos os criativos de tráfego pago do mês com base no calendário aprovado. Executa em paralelo com os demais criadores.

## Context Loading

- `squads/producao-mensal-clientes/output/calendario-mensal.md` — todas as pautas de [ANÚNCIO]
- `squads/producao-mensal-clientes/output/briefing-cliente.md` — tom de voz, persona e restrições
- `squads/producao-mensal-clientes/pipeline/data/anti-patterns.md` — erros a evitar
- `_opensquad/core/best-practices/instagram-feed.md` — regras de plataforma para feed

## Instructions

### Process

1. **Extrair todas as pautas de [ANÚNCIO]** do calendário. Confirmar quantos criativos serão produzidos.
2. **Para cada criativo**, ler objetivo (tráfego, conversão, lead), persona-alvo e notas do planejador.
3. **Produzir 3 variações (A/B/C)** por criativo — mesmo objetivo, ângulos diferentes (racional, emocional, urgência).
4. **Texto do criativo (visual)** — máx 10 palavras, deve funcionar isolado sem caption.
5. **Copy principal** — headline + 2-3 linhas de desenvolvimento + CTA direto com benefício.
6. **CTA do botão** — 2-4 palavras, verbo de ação + resultado esperado.
7. **Verificar** — variações A/B/C têm ângulos realmente diferentes? CTA é específico (não genérico)?

## Output Format

```markdown
## Criativos de Anúncio — [Cliente] | [Mês/Ano]

---

### [ANÚNCIO NN] [Título/Objetivo]
**Objetivo:** [tráfego / conversão / lead]
**Persona:** [descrição do público-alvo]

**VARIAÇÃO A — [ângulo racional]**
Texto do criativo: "[máx 10 palavras]"
Headline: "[afirmação direta]"
Copy: "[2-3 linhas]"
CTA botão: "[verbo + resultado]"

**VARIAÇÃO B — [ângulo emocional]**
Texto do criativo: "[máx 10 palavras]"
Headline: "[conexão emocional]"
Copy: "[2-3 linhas]"
CTA botão: "[verbo + resultado]"

**VARIAÇÃO C — [ângulo urgência/escassez]**
Texto do criativo: "[máx 10 palavras]"
Headline: "[gatilho temporal ou de escassez]"
Copy: "[2-3 linhas]"
CTA botão: "[verbo + resultado]"

---
```

## Output Example

```markdown
## Criativos de Anúncio — Dra. Carla Mendes | Maio 2026

---

### [ANÚNCIO 01] Captação de leads — consulta nutricional
**Objetivo:** lead
**Persona:** mulheres 28-45 anos, rotina corrida, querem emagrecer sem dieta restritiva

**VARIAÇÃO A — racional**
Texto do criativo: "você precisa de estratégia, não de força de vontade."
Headline: Descubra por que sua dieta não está funcionando.
Copy: 78% das pessoas que não conseguem manter uma dieta têm um erro de estratégia. Uma consulta muda o ponto de partida — não a sua força de vontade.
CTA botão: Quero minha consulta

**VARIAÇÃO B — emocional**
Texto do criativo: "cansei de tentar e não conseguir. e agora?"
Headline: Você não falhou. A estratégia falhou.
Copy: Não é falta de disciplina. É falta de um plano feito para o seu corpo e a sua rotina. Consulta online, sem julgamento.
CTA botão: Começar agora

**VARIAÇÃO C — urgência**
Texto do criativo: "só 8 vagas abertas para consulta em maio."
Headline: Agenda de maio quase fechada.
Copy: Atendo de forma personalizada — por isso as vagas são limitadas. Se você está pensando em começar, o momento é agora.
CTA botão: Garantir minha vaga
```

## Veto Conditions

Rejeitar e refazer se:
1. Menos de 3 variações por criativo — tráfego pago exige teste A/B/C para otimização
2. Variações com o mesmo ângulo renomeado — A/B/C devem ter abordagens genuinamente diferentes
3. CTA do botão com mais de 4 palavras ou genérico ("Saiba mais", "Clique aqui") — não converte

## Quality Criteria

- [ ] Número de criativos bate com as quantidades do calendário
- [ ] 3 variações (A/B/C) por criativo com ângulos distintos
- [ ] Texto do criativo: máx 10 palavras, funciona standalone
- [ ] CTA do botão: 2-4 palavras, verbo de ação + resultado
- [ ] Nenhum CTA genérico ("Saiba mais", "Clique aqui", "Acesse")
