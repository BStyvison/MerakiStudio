---
task: "Criar Posts Estáticos para Feed"
order: 1
input: |
  - calendario_mensal: Calendário com todas as pautas do mês, incluindo as pautas de feed
  - briefing_cliente: Briefing com tom de voz, restrições e persona do cliente
output: |
  - posts_feed: Copy completo de todos os posts estáticos do mês (texto da imagem + caption + hashtags)
---

# Criar Posts Estáticos para Feed

Produz o copy completo de todos os posts estáticos do mês para o feed do Instagram, com base nas pautas do calendário aprovado. Cada post entrega texto da imagem, caption e hashtags prontos para design ou publicação direta.

> Aplica os **Princípios Globais de Qualidade** definidos em `pipeline/data/principles-global.md`. As regras abaixo são específicas do formato feed e complementam esses princípios sem substituí-los.

## Process

1. **Identificar as pautas de feed** — extrair do calendário todas as pautas marcadas como [FEED]. Listar quantos posts serão criados antes de começar.
2. **Para cada post, ler a pauta completa** — hook, ângulo emocional, CTA e notas do planejador. Absorver o contexto estratégico antes de escrever.
3. **Escrever o texto da imagem** — máx 20 palavras, provoca ou intriga sem contexto. Usar o hook da pauta como base. Testar: funciona standalone sem caption? Sem hífens (-) ou travessões (—).
4. **Escrever a caption** — abertura com hook (diferente do texto da imagem mas mesmo ângulo), desenvolvimento em 2-3 parágrafos curtos (máx 3 linhas cada), CTA específico no final conforme pauta.
5. **Selecionar hashtags** — 3-5 hashtags específicas do nicho. Verificar: nenhuma genérica (#vida, #saude, #dicas). Cada hashtag precisa ser relevante para a persona exata.
6. **Verificar tom de voz** — lowercase predominante? sem jargão corporativo? primeira pessoa? CTA distinto dos outros posts do mês?

## Output Format

```markdown
## Posts Estáticos — [Nome do Cliente] | [Mês/Ano]

---

### [FEED NN] [Título da Pauta]

**TEXTO DA IMAGEM:**
[máx 20 palavras — funciona standalone]

**CAPTION:**
[2-3 linhas de abertura com hook]

[parágrafo de desenvolvimento — 2-3 linhas]

[parágrafo de desenvolvimento 2 — opcional]

[CTA específico conforme pauta] [emoji de assinatura se o cliente tiver]

[#hashtag1 #hashtag2 #hashtag3]

---
[repetir para cada post]
```

## Output Example

```markdown
## Posts Estáticos — Nutri Carla Mendes | Maio 2026

---

### [FEED 01] Você NÃO precisa de 2 horas na cozinha

**TEXTO DA IMAGEM:**
você NÃO precisa de 2 horas na cozinha para comer bem.

**CAPTION:**
a maioria das pessoas acredita que comer saudável exige planejamento elaborado, ingredientes caros e tempo que não existe.

mas não é assim que funciona na prática.

em 20 minutos você consegue montar uma refeição equilibrada que vai te deixar satisfeita por horas. o segredo não está no tempo — está em saber quais combinações funcionam para o seu corpo e a sua rotina.

salva esse post — essa semana vou mostrar exatamente o que coloco no prato nos dias mais corridos. 🥗

#nutricao #alimentacaosaudavel #dicasdenutricao #saudenocotidiano

---

### [FEED 02] O erro que sabota quem come certo

**TEXTO DA IMAGEM:**
você come certo mas não vê resultado? pode ser esse erro.

**CAPTION:**
não é falta de disciplina. não é genética.

depois de anos atendendo pacientes que "fazem tudo certo", descobri que quase sempre existe um padrão: a estratégia está errada para aquele corpo específico.

dieta de influencer, jejum porque funcionou pra vizinha, cortar um grupo alimentar inteiro — essas são as armadilhas mais comuns.

me conta nos comentários: qual foi a última estratégia que você tentou e desistiu? 💬

#nutricao #estrategiaalimentar #alimentacaosaudavel #nutricionistadenegocios
```

## Quality Criteria

- [ ] Texto da imagem: máx 20 palavras, provoca ou intriga sem contexto
- [ ] Caption: 80-180 palavras, hook de abertura, CTA no final
- [ ] Hashtags: 3-5, específicas do nicho, nenhuma genérica
- [ ] Tom: lowercase predominante, primeira pessoa, sem jargão corporativo
- [ ] CTA de cada post distinto dos outros posts do mês

## Veto Conditions

Rejeitar e refazer se:
1. Caption em terceira pessoa ("a Dra. Carla explica...") — impessoal e contrário ao briefing
2. CTA de venda direta sem entrega de valor ("Agende sua consulta!") — viola o princípio de conteúdo orgânico
