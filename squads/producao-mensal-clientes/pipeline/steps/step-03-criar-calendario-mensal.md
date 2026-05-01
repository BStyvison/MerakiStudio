---
execution: inline
agent: eduardo-estrategia
model_tier: powerful
inputFile: squads/producao-mensal-clientes/output/tendencias-nicho.md
outputFile: squads/producao-mensal-clientes/output/calendario-mensal.md
---

# Step 03: Criar Calendário Mensal

Eduardo Estratégia transforma o briefing e a pesquisa de tendências em um calendário editorial mensal completo, com as quantidades exatas de cada formato definidas pelo usuário.

## Context Loading

- `squads/producao-mensal-clientes/output/briefing-cliente.md` — cliente, quantidades por formato, briefing do mês e restrições
- `squads/producao-mensal-clientes/output/tendencias-nicho.md` — tendências, notícias e evergreen ranqueados
- `squads/producao-mensal-clientes/pipeline/data/domain-framework.md` — framework editorial e estrutura de hooks validados
- `squads/producao-mensal-clientes/pipeline/data/tone-of-voice.md` — 6 tons disponíveis para recomendar
- `squads/producao-mensal-clientes/_memory/memories.md` — aprendizados de runs anteriores
- `clients/{slug}/references.md` — referências cadastradas do cliente (se existir) — usar para informar o ângulo das pautas e incluir insights relevantes nas notas para os criadores
- `clients/{slug}/_memory/client-memories.md` — aprendizados de runs anteriores (se existir) — aplicar preferências e evitar padrões rejeitados antes de criar qualquer pauta
- `clients/{slug}/_memory/runs/` — ler o run-log do mês anterior (se existir) — considerar tema anterior para garantir variedade e continuidade

## Instructions

### Process

1. **Confirmar quantidades** do briefing — listar no topo do calendário o número exato de cada formato antes de criar qualquer pauta.
2. **Selecionar tópicos** — da pesquisa, escolher 1-2 tópicos prioritários (mais relevantes para a persona) + até 2 evergreen para preencher o mês com variedade.
3. **Definir o tema do mês** — criar um fio condutor específico com ângulo único que conecte todos os posts.
4. **Criar todas as pautas** nas quantidades confirmadas. Para cada pauta: tema, formato, hook (padrão validado), ângulo emocional, CTA (distinto entre posts), notas para o criador.
5. **Distribuir por semana** — equilibrar formatos e CTAs ao longo do mês.
6. **Verificar e apresentar** — nenhum hook duplicado, CTAs variados, tema presente em ≥60% das pautas. Apresentar com resumo executivo.

## Output Format

```markdown
# Calendário Editorial — [Cliente] | [Mês/Ano]

**Quantidades confirmadas:** [N] feeds | [N] carrosséis | [N] stories | [N] anúncios | [N] reels
**Tema do mês:** [tema com ângulo específico]

---

## Semana 1 ([datas])

**[FEED NN]** [Título]
- Hook: "[hook]"
- Ângulo: [tipo de ângulo]
- CTA: "[CTA]"
- Notas: [contexto para o criador]

[... todas as pautas da semana]

---

[Semanas 2, 3, 4]

---

## Resumo Executivo
- Total: [N] feeds | [N] carrosséis | [N] stories | [N] anúncios | [N] reels = [total] peças
- Tema do mês: [tema]
- Maiores apostas de engajamento: [2-3 pautas]
```

## Output Example

```markdown
# Calendário Editorial — Dra. Carla Mendes (Nutricionista) | Maio 2026

**Quantidades confirmadas:** 4 feeds | 3 carrosséis | 4 stories | 1 anúncio | 2 reels
**Tema do mês:** Alimentação prática para mães que trabalham — comer bem sem complicar.

---

## Semana 1 (01-07/05)

**[FEED 01]** Você NÃO precisa de 2h na cozinha
- Hook: "você NÃO precisa de 2 horas na cozinha para comer bem."
- Ângulo: negação de crença limitante
- CTA: "salva esse post — você vai querer relembrar."
- Notas: tom acolhedor, citar 1 exemplo concreto. Não mencionar jejum intermitente.

**[CARROSSEL 01]** 5 erros que sabotam sua dieta
- Hook: "você faz tudo certo mas não emagrece? o erro pode ser um desses 5."
- Ângulo: verdades desconfortáveis — alto save rate
- CTA: "qual desses você se identificou? me conta nos comentários."
- Notas: 8 slides. Erro #1: comer saudável sem saber a quantidade. Erro #2: pular refeições. Slide 7: dado de impacto.

**[STORIES 01]** Enquete + tráfego para o carrossel
- Objetivo: engajamento rápido → tráfego para o carrossel da semana
- Notas: 3-4 frames. Enquete no frame 1 ("você pula refeições?"), dado curioso no frame 2, link para o carrossel no frame 3.

---

## Resumo Executivo
- Total: 4 feeds | 3 carrosséis | 4 stories | 1 anúncio | 2 reels = 14 peças
- Tema do mês: alimentação prática para mães que trabalham
- Maiores apostas: Carrossel 01 (alto save rate), Reel 01 (alcance), Feed 01 (compartilhamento)
```

## Veto Conditions

Rejeitar e refazer se:
1. Número de pautas em qualquer formato não bate com as quantidades do briefing — quantidade é instrução, não sugestão
2. Alguma pauta sem hook ou sem CTA — informação incompleta bloqueia o criador

## Quality Criteria

- [ ] Quantidades no topo batem exatamente com o briefing do usuário
- [ ] Cada pauta com hook, ângulo emocional, CTA e notas
- [ ] Nenhum hook duplicado no calendário
- [ ] Tema do mês presente em ≥60% das pautas
- [ ] Resumo executivo presente
