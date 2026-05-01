---
task: "Criar Calendário Editorial Mensal"
order: 1
input: |
  - briefing_cliente: Briefing com nicho, persona, objetivos, tom de voz e quantidades definidas pelo usuário
  - tendencias_nicho: Output da pesquisa com tendências, notícias e evergreen ranqueados
output: |
  - calendario_mensal: Calendário editorial completo com todas as pautas por formato
---

# Criar Calendário Editorial Mensal

Transforma o briefing do cliente e a pesquisa de tendências em um calendário editorial mensal completo, respeitando as quantidades de cada formato definidas pelo usuário. Cada pauta tem informação suficiente para o criador executar sem precisar perguntar.

## Process

1. **Confirmar quantidades** — extrair do briefing o número exato de cada formato: feeds, carrosséis, stories, anúncios, roteiros de vídeo. Listar no topo do calendário antes de criar qualquer pauta.
2. **Selecionar tópicos prioritários** — da pesquisa de tendências, selecionar 1-2 tópicos principais (maior relevância para a persona) e até 2 evergreen para complementar.
3. **Definir o tema do mês** — criar um fio condutor com ângulo específico que conecte todos os posts. Não um assunto genérico ("nutrição"), mas uma perspectiva única ("por que comer bem não precisa ser complicado — para quem trabalha muito").
4. **Criar as pautas** nas quantidades exatas por formato. Para cada pauta: tema, formato, hook (usando padrão validado), ângulo emocional, CTA (distinto dos outros posts) e notas para o criador. **Para pautas de carrossel: incluir obrigatoriamente o modo (suspense/padrão/necessário) e a orientação de retenção** — sem esses dois campos, Carlos não pode executar.
5. **Distribuir por semana** — organizar as pautas ao longo do mês de forma equilibrada (variedade de formatos por semana, CTA variado).
6. **Verificar coerência** — nenhum hook duplicado; tema do mês presente em ≥60%; todos os CTAs distintos entre si.
7. **Redigir resumo executivo** — total de peças por formato, tema do mês, principais apostas de engajamento.

## Output Format

```markdown
## Calendário Editorial — [Nome do Cliente] | [Mês/Ano]

**Quantidades confirmadas:** [X] feeds | [X] carrosséis | [X] stories | [X] anúncios | [X] reels
**Tema do mês:** [tema com ângulo específico]

---

### Semana 1 ([datas])

**[[FORMATO] NN]** [Título da pauta]
- Hook: "[hook exato]"
- Ângulo emocional: [ex: negação de crença limitante / autoridade com dado / vulnerabilidade]
- CTA: "[CTA exato]"
- Notas para o criador: [contexto estratégico, tom, referência específica se houver]

[repetir para cada pauta da semana]

---
[repetir para semanas 2, 3, 4]

---

### Resumo Executivo
- Total: [X] feeds | [X] carrosséis | [X] stories | [X] anúncios | [X] reels = [total] peças
- Tema do mês: [tema]
- Principais apostas de alto engajamento: [2-3 pautas com maior potencial]
```

## Output Example

> Exemplo com quantidades hipotéticas (3 feeds, 2 carrosséis, 2 stories, 1 anúncio, 2 reels).

```markdown
## Calendário Editorial — Nutri Carla Mendes | Maio 2026

**Quantidades confirmadas:** 3 feeds | 2 carrosséis | 2 stories | 1 anúncio | 2 reels
**Tema do mês:** Alimentação prática para quem não tem tempo — desmontando o mito de que comer bem é complicado.

---

### Semana 1 (01-07/05)

**[FEED 01]** Você NÃO precisa de 2 horas na cozinha
- Hook: "você NÃO precisa de 2 horas na cozinha para comer bem."
- Ângulo emocional: negação de crença limitante
- CTA: "salva esse post — você vai querer relembrar."
- Notas: tom acolhedor, citar 1 exemplo concreto de refeição rápida. Não prometer resultado, focar no processo.

**[CARROSSEL 01]** 5 erros que sabotam sua dieta sem você perceber
- Hook: "você faz tudo certo mas não emagrece? o erro pode ser um desses 5."
- Ângulo emocional: verdades desconfortáveis (alto save rate)
- CTA: "qual desses você se identificou? me conta nos comentários."
- Modo: Padrão (4-6 slides)
- Orientação de retenção: cada erro revela uma consequência inesperada — o próximo slide resolve parcialmente o anterior. O conteúdo conduz, não apenas lista.
- Notas: 1 erro por slide (máx 15 palavras). Incluir slide de prova (dado de impacto) na posição de maior impacto narrativo. Slide CTA: pergunta + ação específica.

**[STORIES 01]** Engajamento + tráfego para o carrossel
- Objetivo: enquete rápida → dado curioso → CTA para o carrossel
- Notas: 3-4 frames. Frame 1: enquete "você pula alguma refeição?". Frame 2: dado. Frame 3: link para o carrossel.

---

### Semana 2 (08-14/05)

**[REEL 01]** O que acontece no corpo quando você pula o café
- Hook: "3 coisas que acontecem no seu corpo quando você pula o café da manhã." [TEXTO NA TELA]
- Ângulo emocional: educativo com dado de impacto
- CTA: "comenta CAFÉ aqui embaixo se você costumava pular."
- Notas: 35-45s. 3 pontos de 8-10s. Fala direta à câmera. Texto na tela em cada ponto.

[... continua para semanas 3 e 4 ...]

---

### Resumo Executivo
- Total: 3 feeds | 2 carrosséis | 2 stories | 1 anúncio | 2 reels = 10 peças
- Tema do mês: alimentação prática para quem não tem tempo
- Principais apostas: Carrossel 01 (alto save rate), Reel 01 (alto alcance potencial), Feed 02 (compartilhamento)
```

## Quality Criteria

- [ ] Quantidades confirmadas no topo batem exatamente com o briefing do usuário
- [ ] Cada pauta tem: hook, ângulo emocional, CTA e notas para o criador
- [ ] Pautas de carrossel têm modo (suspense/padrão/necessário) e orientação de retenção definidos
- [ ] Nenhum hook duplicado no calendário inteiro
- [ ] Tema do mês presente em pelo menos 60% das pautas
- [ ] CTAs variados: nenhum CTA idêntico em mais de 2 posts do mês

## Veto Conditions

Rejeitar e refazer se:
1. O número de pautas em qualquer formato não bate com o especificado pelo usuário — quantidade é instrução, não sugestão
2. Alguma pauta está sem hook ou sem CTA — informação incompleta bloqueia o criador
3. Pauta de carrossel sem modo ou sem orientação de retenção — Carlos não pode executar sem esses dados
