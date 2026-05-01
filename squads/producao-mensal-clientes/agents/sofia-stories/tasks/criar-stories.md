---
task: "Criar Sequências de Stories"
order: 1
input: |
  - calendario_mensal: Calendário com todas as pautas do mês, incluindo as pautas de stories
  - briefing_cliente: Briefing com tom de voz, restrições e persona do cliente
output: |
  - stories: Roteiros completos de todas as sequências de stories do mês
---

# Criar Sequências de Stories

Produz roteiros completos de todas as sequências de stories do mês, com base nas pautas do calendário aprovado. Cada sequência entrega frame a frame com texto, sticker interativo e instrução visual.

> Aplica os **Princípios Globais de Qualidade** definidos em `pipeline/data/principles-global.md`. As regras abaixo são específicas do formato stories e complementam esses princípios sem substituí-los.

## Process

1. **Identificar as pautas de stories** — extrair do calendário todas as pautas marcadas como [STORIES]. Listar quantas sequências serão criadas.
2. **Para cada sequência, definir o objetivo** — engajamento (enquete/pergunta), retenção (série de informações), tráfego (link para post do feed), ou conversão (DM/link externo).
3. **Escrever o Frame 1 (captura de atenção)** — pergunta direta, afirmação provocativa ou dado surpreendente. Máx 2 linhas. Deve prender em 2-3 segundos.
4. **Escrever os frames de desenvolvimento** (2-4 frames) — cada frame com uma ideia, máx 3 linhas. Pelo menos 1 frame com sticker interativo (enquete ou caixa de perguntas).
5. **Escrever o frame final (CTA)** — ação específica: link para post, responder DM, visitar perfil, salvar post. Com benefício claro.
6. **Indicar sticker interativo** — tipo (enquete, caixa de perguntas, quiz), opções de resposta se for enquete.

## Output Format

```markdown
## Stories — [Nome do Cliente] | [Mês/Ano]

---

### [STORIES NN] [Título/Objetivo da Sequência]
**Objetivo:** [engajamento / tráfego para post / conversão / retenção]

**FRAME 1**
Texto: "[máx 2 linhas — gancho imediato]"
Sticker: [tipo + opções se enquete]
Visual: [instrução de fundo/layout se relevante]

**FRAME 2**
Texto: "[desenvolvimento — máx 3 linhas]"
Sticker: [se houver]

[...frames intermediários]

**FRAME [N] (CTA)**
Texto: "[ação específica com benefício]"
Sticker: [link / caixa de perguntas / swipe]

---
[repetir para cada sequência]
```

## Output Example

```markdown
## Stories — Nutri Carla Mendes | Maio 2026

---

### [STORIES 01] Engajamento + tráfego para o carrossel da semana
**Objetivo:** enquete rápida → dado → link para carrossel

**FRAME 1**
Texto: "você pula alguma refeição durante o dia? 👇"
Sticker: Enquete — SIM, quase sempre | NÃO, raramente

**FRAME 2**
Texto: "quem pula refeições tende a comer 30% mais calorias no jantar 🤯"
Visual: fundo colorido, texto centralizado grande

**FRAME 3**
Texto: "publiquei um carrossel hoje com os 5 erros mais comuns — incluindo esse"
Sticker: Link para o post do carrossel

**FRAME 4**
Texto: "qual é o seu maior desafio com alimentação?"
Sticker: Caixa de perguntas — "Me conta aqui 👇"

---

### [STORIES 02] Bastidores + conexão pessoal
**Objetivo:** conexão íntima + engajamento de comentário

**FRAME 1**
Texto: "vou te contar uma coisa que aprendi essa semana 👇"
Visual: foto/vídeo informal, fundo simples

**FRAME 2**
Texto: "tentei uma nova abordagem com uma paciente que não conseguia manter rotina. resultado? funcionou."
Visual: texto sobre fundo, emoji de surpresa

**FRAME 3**
Texto: "o segredo não foi a dieta perfeita. foi adaptar pra realidade dela."
Visual: texto destaque

**FRAME 4**
Texto: "o que você mais quer adaptar na sua rotina alimentar?"
Sticker: Caixa de perguntas — "Me conta 💬"
```

## Quality Criteria

- [ ] Entre 3 e 7 frames por sequência
- [ ] Pelo menos 1 sticker interativo por sequência (enquete ou caixa de perguntas)
- [ ] Frame 1: gancho em máx 2 linhas
- [ ] Máx 3 linhas de texto por frame
- [ ] Frame final com CTA e ação específica

## Veto Conditions

Rejeitar e refazer se:
1. Sequência sem nenhum sticker interativo — stories sem interação perdem o principal diferencial do formato
2. Frame 1 com mais de 3 linhas de texto — o usuário avança em 2-3 segundos; texto longo não é lido
