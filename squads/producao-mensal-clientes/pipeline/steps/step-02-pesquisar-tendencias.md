---
execution: subagent
agent: pedro-pesquisa
model_tier: fast
inputFile: squads/producao-mensal-clientes/output/briefing-cliente.md
outputFile: squads/producao-mensal-clientes/output/tendencias-nicho.md
---

# Step 02: Pesquisar Tendências do Nicho

Pedro Pesquisa investiga tendências atuais, notícias relevantes e tópicos evergreen para o nicho do cliente definido no briefing.

## Context Loading

- `squads/producao-mensal-clientes/output/briefing-cliente.md` — nicho, persona, objetivos e restrições do cliente
- `squads/producao-mensal-clientes/pipeline/data/research-brief.md` — framework de pesquisa e vocabulário de referência por nicho
- `clients/{slug}/references.md` — referências cadastradas do cliente (se existir) — usar para cruzar tendências com padrões dos perfis de referência e identificar gaps ou oportunidades
- `clients/{slug}/_memory/client-memories.md` — aprendizados de runs anteriores (se existir) — observar restrições descobertas em produção e preferências do cliente antes de definir o vocabulário do nicho

## Instructions

### Process

1. **Extrair do briefing** o nicho exato, a persona-alvo e palavras-chave relevantes. Identificar se há briefing específico (tema do mês) ou se a pesquisa é aberta (tendências gerais do nicho).
2. **Pesquisar tendências** — mínimo 5 tendências dos últimos 30 dias usando web_search. Queries específicas ao nicho: "{nicho} tendências {mês} {ano}", "{especialidade} novidades", "{nicho} temas mais buscados".
3. **Pesquisar notícias** — mínimo 2 notícias relevantes dos últimos 7 dias com potencial de conteúdo. Queries: "{nicho} notícias {mês}", "{especialidade} estudo pesquisa {ano}".
4. **Identificar evergreen** — mínimo 3 tópicos atemporais de alto save rate para o nicho. Queries: "{nicho} dúvidas frequentes", "{nicho} erros comuns", "{nicho} mitos".
5. **Compilar o output** em estrutura formatada com seções separadas, ranking de relevância para a persona e vocabulário do nicho.

## Output Format

```markdown
## Pesquisa de Tendências — [Cliente] | [Mês/Ano]

### Tendências em Alta (últimos 30 dias)
1. **[Tendência]** — [resumo em 1 linha] | Fonte: [url curto] | Data: [data]
[...]

### Notícias com Potencial de Conteúdo
- **[Título]** ([fonte], [data]) — [resumo em 1 linha]
[...]

### Tópicos Evergreen de Alto Engajamento
- **[Tópico]**: [por que tem alto potencial para este nicho]
[...]

### Vocabulário do Nicho
**Usar:** [termos técnicos que o público confia]
**Evitar:** [expressões que sinalizam baixa qualidade ou que o cliente não usa]
```

## Output Example

```markdown
## Pesquisa de Tendências — Dra. Carla Mendes (Nutricionista) | Maio 2026

### Tendências em Alta (últimos 30 dias)
1. **Alimentação anti-inflamatória para mulheres 35+** — correlação com menopausa e qualidade de vida em alta | Fonte: vejasamude.com | Data: 22 Abr 2026
2. **Nutrição prática para mães** — crescimento de busca em torno do Dia das Mães | Fonte: healthline.com.br | Data: 19 Abr 2026
3. **Corte de ultraprocessados** — nova resolução ANVISA potencializa o tema | Fonte: g1.globo.com | Data: 15 Abr 2026
4. **Refeições rápidas e saudáveis** — "meal prep" em alta para o público executivo | Fonte: exame.com | Data: 12 Abr 2026
5. **Mitos alimentares desmontados** — formato de alto save rate, funcionando como série | Fonte: drpraticante.com | Data: 08 Abr 2026

### Notícias com Potencial de Conteúdo
- **ANVISA publica novos critérios de rotulagem** (G1 Saúde, 15 Abr 2026) — oportunidade para educar sobre leitura de rótulos
- **Estudo: dieta mediterrânea reduz ansiedade em 40%** (Folha Saúde, 20 Abr 2026) — dado concreto para carrossel de autoridade

### Tópicos Evergreen de Alto Engajamento
- **Como montar prato saudável em 20 minutos**: alta identificação com mães e profissionais ocupados, potencial de save alto
- **5 erros comuns em dietas**: universal, funciona independente de mês, alto save rate comprovado
- **Diferença entre emagrecer e ser saudável**: posicionamento filosófico, alto compartilhamento

### Vocabulário do Nicho
**Usar:** "evidência científica", "estratégia nutricional", "na prática", "estudo recente", "adaptado para você"
**Evitar:** "dieta milagrosa", "detox", "queima gordura", "fórmula secreta", "emagreça rápido"
```

## Veto Conditions

Rejeitar e refazer se:
1. Alguma tendência ou notícia não tem fonte identificável — dado sem fonte não entra no calendário
2. Todas as tendências têm mais de 30 dias — output de pesquisa velha bloqueia o planejamento atual

## Quality Criteria

- [ ] Mínimo 5 tendências com fonte e data
- [ ] Mínimo 2 notícias dos últimos 7 dias
- [ ] Mínimo 3 tópicos evergreen com justificativa
- [ ] Vocabulário do nicho: mínimo 3 termos para usar e 3 para evitar
