---
task: "Pesquisar Tendências do Nicho"
order: 1
input: |
  - briefing_cliente: Briefing completo do cliente com nicho, persona, objetivos e palavras-chave
output: |
  - tendencias_nicho: Documento com tendências, notícias e evergreen ranqueados por relevância
---

# Pesquisar Tendências do Nicho

Investiga tendências atuais, notícias relevantes e tópicos evergreen do nicho do cliente para alimentar o planejamento editorial do mês. Entrega material concreto, ranqueado e verificado para uso imediato pelo planejador.

## Process

1. **Ler o briefing do cliente** — extrair: nicho exato, persona-alvo, objetivos do mês, palavras-chave relevantes e restrições.
2. **Pesquisar tendências recentes** — usar web_search com queries específicas: "{nicho} tendências {mês} {ano}", "{especialidade} dicas mais buscadas", "{nicho} novidades". Coletar 5-8 resultados, filtrar pelos mais recentes (máx 30 dias).
3. **Pesquisar notícias com potencial de conteúdo** — queries: "{nicho} notícias {mês}", "{especialidade} estudo pesquisa {ano}". Filtrar máx 7 dias para notícias de impacto.
4. **Identificar tópicos evergreen** — queries: "{nicho} dúvidas frequentes", "{nicho} erros comuns", "{nicho} mitos". Selecionar os 3 com maior potencial de save.
5. **Extrair vocabulário do nicho** — a partir de todos os resultados, listar: 3-5 termos técnicos que o público usa e confia; 3-5 expressões que sinalizam conteúdo de baixa qualidade no nicho.
6. **Compilar e rankear** — ordenar tendências por relevância para a persona específica (não por volume geral). Formatar output em seções separadas: Tendências / Notícias / Evergreen / Vocabulário.

## Output Format

```markdown
## Pesquisa de Tendências — [Nome do Cliente] | [Mês/Ano]

### Tendências em Alta (últimos 30 dias)
1. **[Tendência]** — [resumo em 1 linha] | Fonte: [url] | Data: [data]
2. **[Tendência]** — [resumo] | Fonte: [url] | Data: [data]
[...]

### Notícias com Potencial de Conteúdo
- **[Título da notícia]** ([fonte], [data]) — [resumo em 1 linha]
[...]

### Tópicos Evergreen de Alto Engajamento
- [Tópico]: [por que tem alto potencial de save para este nicho]
[...]

### Vocabulário do Nicho
**Usar:** [termo1], [termo2], [termo3]
**Evitar:** [termo1], [termo2], [termo3]
```

## Output Example

> Use como referência de qualidade e estrutura esperada.

```markdown
## Pesquisa de Tendências — Nutri Carla Mendes | Maio 2026

### Tendências em Alta (últimos 30 dias)
1. **Alimentação anti-inflamatória para mulheres 35+** — alto volume de busca, correlação com menopausa e qualidade de vida | Fonte: vejasamude.com | Data: 22 Abr 2026
2. **Desjejum proteico × jejum intermitente** — debate ativo com polarização, alto engajamento em comentários | Fonte: drpraticante.com | Data: 18 Abr 2026
3. **Corte de ultraprocessados na prática** — potencializado pela nova resolução ANVISA 2026 | Fonte: g1.globo.com/saude | Data: 15 Abr 2026
4. **Nutrição para performance no trabalho** — público executivo emergente no Instagram, baixa concorrência | Fonte: exame.com | Data: 10 Abr 2026
5. **Mitos alimentares desmontados** — formato de alta taxa de saves, funciona como série | Fonte: correiobraziliense | Data: 08 Abr 2026

### Notícias com Potencial de Conteúdo
- **ANVISA publica novos critérios de rotulagem** (G1 Saúde, 15 Abr 2026) — oportunidade de educar sobre como ler rótulos corretamente
- **Estudo FAPESP: dieta mediterrânea reduz ansiedade em 40%** (Folha, 20 Abr 2026) — dado concreto para carrossel de autoridade

### Tópicos Evergreen de Alto Engajamento
- **Como montar um prato saudável sem cozinhar 2 horas**: alta identificação com mães e profissionais ocupados
- **5 erros comuns em dietas que sabotam resultados**: alto save rate universal, funciona em qualquer mês
- **Diferença entre emagrecer e ser saudável**: posicionamento filosófico de alto save + compartilhamento

### Vocabulário do Nicho
**Usar:** "evidência científica", "estratégia nutricional", "na prática", "no dia a dia", "estudo recente"
**Evitar:** "dieta milagrosa", "detox", "fórmula secreta", "emagreça rápido", "queima gordura"
```

## Quality Criteria

- [ ] Mínimo 5 tendências com fonte e data identificados
- [ ] Mínimo 2 notícias com data de no máximo 7 dias
- [ ] Pelo menos 3 tópicos evergreen com justificativa de engajamento
- [ ] Vocabulário do nicho: mínimo 3 termos para usar e 3 para evitar

## Veto Conditions

Rejeitar e refazer se:
1. Alguma tendência ou notícia não tem fonte identificável — dados sem fonte não são confiáveis
2. Todas as tendências têm mais de 30 dias — o output serve para planejamento atual, não histórico
