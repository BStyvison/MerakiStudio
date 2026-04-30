---
execution: subagent
agent: fabio-feed
model_tier: powerful
format: instagram-feed
inputFile: squads/producao-mensal-clientes/output/calendario-mensal.md
outputFile: squads/producao-mensal-clientes/output/posts-feed.md
---

# Step 05: Produção de Posts Estáticos (Feed)

Fabio Feed produz o copy completo de todos os posts estáticos do mês com base no calendário aprovado. Executa em paralelo com Carlos Carrossel, Sofia Stories, André Anúncio e Victor Video.

## Context Loading

- `squads/producao-mensal-clientes/output/calendario-mensal.md` — todas as pautas de [FEED] com hook, ângulo e CTA
- `squads/producao-mensal-clientes/output/briefing-cliente.md` — tom de voz, restrições e persona
- `squads/producao-mensal-clientes/pipeline/data/tone-of-voice.md` — guia de tons disponíveis
- `squads/producao-mensal-clientes/pipeline/data/anti-patterns.md` — erros a evitar
- `_opensquad/core/best-practices/instagram-feed.md` — regras de plataforma para feed

## Instructions

### Process

1. **Extrair todas as pautas de [FEED]** do calendário. Confirmar quantos posts serão criados.
2. **Para cada post**, ler pauta completa: hook, ângulo emocional, CTA e notas do planejador.
3. **Escrever o texto da imagem** — máx 20 palavras, baseado no hook da pauta, funciona standalone.
4. **Escrever a caption** — abertura com hook (diferente do texto da imagem), desenvolvimento em 2-3 parágrafos curtos, CTA específico no final.
5. **Selecionar 3-5 hashtags** específicas do nicho.
6. **Verificar cada post** — lowercase? primeira pessoa? CTA distinto dos outros posts do mês?

## Output Format

```markdown
## Posts Estáticos — [Cliente] | [Mês/Ano]

---

### [FEED NN] [Título da Pauta]

**TEXTO DA IMAGEM:**
[máx 20 palavras]

**CAPTION:**
[hook de abertura — 2-3 linhas]

[desenvolvimento — 2-3 linhas]

[CTA específico] [emoji]

[#hashtags]

---
```

## Output Example

```markdown
## Posts Estáticos — Dra. Carla Mendes | Maio 2026

---

### [FEED 01] Você NÃO precisa de 2h na cozinha

**TEXTO DA IMAGEM:**
você NÃO precisa de 2 horas na cozinha para comer bem.

**CAPTION:**
a maioria das pessoas acredita que comer saudável exige planejamento elaborado, ingredientes caros e tempo que não existe.

mas não é assim que funciona na prática.

em 20 minutos você consegue montar uma refeição equilibrada e satisfatória. o segredo não está no tempo — está em saber quais combinações funcionam para o seu corpo.

salva esse post — essa semana vou mostrar exatamente o que coloco no prato nos dias mais corridos. 🥗

#nutricao #alimentacaosaudavel #dicasdenutricao #saudenocotidiano
```

## Veto Conditions

Rejeitar e refazer se:
1. Caption em terceira pessoa — viola o tom de voz do cliente
2. Texto da imagem com mais de 20 palavras — não funciona como elemento visual standalone

## Quality Criteria

- [ ] Número de posts bate com as quantidades do calendário
- [ ] Texto da imagem: máx 20 palavras, funciona sem contexto
- [ ] Caption: 80-180 palavras, hook + desenvolvimento + CTA
- [ ] Hashtags: 3-5, específicas, nenhuma genérica
- [ ] Tom: lowercase, primeira pessoa, sem jargão corporativo
