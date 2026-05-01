---
task: "Criar Roteiros de Vídeo e Reels"
order: 1
input: |
  - calendario_mensal: Calendário com todas as pautas do mês, incluindo as pautas de roteiro de vídeo
  - briefing_cliente: Briefing com tom de voz, persona e restrições do cliente
output: |
  - roteiros_video: Roteiros completos de todos os reels do mês (hook + desenvolvimento + CTA + notas de edição)
---

# Criar Roteiros de Vídeo e Reels

Produz roteiros completos de todos os Reels do mês para Instagram, com base nas pautas do calendário aprovado. Cada roteiro entrega estrutura cena a cena com fala, texto na tela e notas de edição.

> Aplica os **Princípios Globais de Qualidade** definidos em `pipeline/data/principles-global.md`. As regras abaixo são específicas do formato roteiro de vídeo. O modelo ARTE é a implementação dos princípios de retenção e progressão para este formato.

## Process

1. **Identificar as pautas de vídeo** — extrair do calendário todas as pautas marcadas como [REEL] ou [VÍDEO]. Listar quantos roteiros serão criados.
2. **Aplicar o modelo ARTE** — todo roteiro segue obrigatoriamente essa estrutura:
   - **Atenção (0-2s):** tensão, contradição ou provocação na abertura. Funciona sem som.
   - **Rapidez:** entrada direta, zero apresentação ou contexto introdutório. A primeira frase já é o gancho.
   - **Retenção:** lacunas criadas ao longo do desenvolvimento. Cada ponto abre uma pequena pergunta ou tensão antes de fechar — o vídeo conduz, não apenas informa.
   - **Transformação:** promessa do hook entregue claramente antes do CTA. O viewer sai com algo que não tinha.
   - **Engajamento:** CTA com palavra-chave específica e convite à interação. Nunca genérico.
3. **Para cada roteiro, definir o tipo e duração** — educativo (30-60s), emocional/pessoal (45-90s), trending format (15-30s). Indicar no topo do roteiro.
4. **Escrever o Hook (0-2s)** — texto na tela + fala de abertura. Deve funcionar sem som (texto na tela equivalente). Máx 10 palavras na fala. Deve provocar, intrigar ou surpreender. Sem apresentação antes do hook.
5. **Escrever o Desenvolvimento (3-5 pontos)** — cada ponto em 5-8 segundos, máx 3 frases. Ritmo: 130-150 palavras/min. Indicar texto na tela para cada ponto principal. Cada ponto deve criar micro-tensão que puxa para o próximo.
6. **Escrever o CTA (últimos 5s)** — gatilho de comentário com palavra-chave específica. Ex: "comenta CAFÉ aqui embaixo". Indicar texto na tela do CTA.
7. **Adicionar notas de edição** — indicar cortes, momentos de texto que aparecem/desaparecem, sugestão de música ou estilo visual quando relevante.

## Output Format

```markdown
## Roteiros de Vídeo — [Nome do Cliente] | [Mês/Ano]

---

### [REEL NN] [Título da Pauta]
**Tipo:** [educativo / emocional / trending]
**Duração alvo:** [X-Xs]
**Formato:** [fala à câmera / texto na tela / narrado]

**HOOK (0-2s)**
[TEXTO NA TELA]: [máx 10 palavras — funciona sem som]
[FALA]: "[fala de abertura]"
[EDIÇÃO]: [instrução se relevante]

**PONTO 1 ([Xs-Xs])**
[FALA]: "[desenvolvimento — máx 3 frases]"
[TEXTO NA TELA]: [resumo do ponto — 3-5 palavras em CAPS ou destaque]
[EDIÇÃO]: [instrução se relevante]

[...pontos 2-4]

**CTA ([últimos 5s])**
[FALA]: "[gatilho de comentário com palavra-chave]"
[TEXTO NA TELA]: COMENTA [PALAVRA-CHAVE] [emoji]
[EDIÇÃO]: [seta ou destaque apontando para comentários]

---
[repetir para cada roteiro]
```

## Output Example

```markdown
## Roteiros de Vídeo — Nutri Carla Mendes | Maio 2026

---

### [REEL 01] O que acontece quando você pula o café da manhã
**Tipo:** educativo
**Duração alvo:** 35-45s
**Formato:** fala direta à câmera

**HOOK (0-2s)**
[TEXTO NA TELA]: 3 coisas que acontecem no seu corpo quando você pula o café
[FALA]: "três coisas que acontecem no seu corpo quando você pula o café da manhã."
[EDIÇÃO]: corte limpo, texto aparece em destaque no centro da tela

**PONTO 1 (2-13s)**
[FALA]: "primeiro: seu nível de cortisol dispara. sem comida pela manhã, ele sobe ainda mais e aumenta o apetite no período da noite."
[TEXTO NA TELA]: CORTISOL ↑ = FOME À NOITE
[EDIÇÃO]: texto aparece ao falar "cortisol"

**PONTO 2 (13-23s)**
[FALA]: "segundo: metabolismo em modo economia. o corpo interpreta como escassez e passa a guardar mais gordura nas próximas refeições."
[TEXTO NA TELA]: MODO ECONOMIA 🔒
[EDIÇÃO]: ícone de cadeado aparece ao falar "modo economia"

**PONTO 3 (23-33s)**
[FALA]: "terceiro: você come 30% mais no jantar. não é falta de disciplina — é o corpo tentando reequilibrar o que perdeu de manhã."
[TEXTO NA TELA]: +30% NO JANTAR
[EDIÇÃO]: dado em destaque, fonte maior

**CTA (33-42s)**
[FALA]: "comenta 'CAFÉ' aqui embaixo se você costumava pular o café da manhã."
[TEXTO NA TELA]: COMENTA CAFÉ ☕
[EDIÇÃO]: seta animada apontando para área de comentários
```

## Quality Criteria

**ARTE — Checklist obrigatório:**
- [ ] **Atenção:** abertura com tensão, contradição ou provocação nos primeiros 2s
- [ ] **Rapidez:** entrada direta, sem apresentação ou contexto introdutório
- [ ] **Retenção:** lacunas criadas ao longo do desenvolvimento — pontos conduzem, não apenas informam
- [ ] **Transformação:** promessa do hook entregue claramente antes do CTA
- [ ] **Engajamento:** CTA com convite à interação e palavra-chave específica

**Técnico:**
- [ ] Hook nos primeiros 2 segundos, funciona sem som (texto na tela equivalente)
- [ ] 3-5 pontos de desenvolvimento com tempo estimado por ponto (5-8s cada)
- [ ] Texto na tela indicado para cada ponto principal
- [ ] CTA com palavra-chave específica ("comenta X")
- [ ] Duração total alvo definida e condizente com o tipo

## Veto Conditions

Rejeitar e refazer se:
1. Roteiro sem indicação de texto na tela — metade da audiência assiste sem som; conteúdo precisa funcionar visualmente
2. CTA com palavra-chave genérica ("comenta aqui") sem uma palavra específica — CTAs genéricos geram 3-5x menos comentários
3. Introdução antes do hook ("olá, tudo bem? hoje vou falar sobre...") — viola Rapidez do ARTE
4. Hook depois de 3 segundos de roteiro — a decisão de continuar já foi tomada
