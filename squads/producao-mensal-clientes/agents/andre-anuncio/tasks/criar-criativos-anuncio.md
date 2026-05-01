---
task: "Criar Criativos para Tráfego Pago"
order: 1
input: |
  - calendario_mensal: Calendário com todas as pautas do mês, incluindo as pautas de anúncio
  - briefing_cliente: Briefing com tom de voz, objetivo da campanha e persona do cliente
output: |
  - criativos_anuncio: Copy completo de todos os criativos de tráfego pago do mês (3 variações A/B/C por criativo)
---

# Criar Criativos para Tráfego Pago

Produz copies completos de criativos para campanhas de tráfego pago no Instagram e Facebook, com 3 variações A/B/C por criativo para testes de performance.

> Aplica os **Princípios Globais de Qualidade** definidos em `pipeline/data/principles-global.md`. As regras abaixo são específicas do formato anúncio de tráfego pago e complementam esses princípios sem substituí-los.

## Process

1. **Identificar as pautas de anúncio** — extrair do calendário todas as pautas marcadas como [ANÚNCIO]. Identificar o objetivo de cada um (conversão, captura de lead, tráfego para perfil/site).
2. **Para cada criativo, definir o público-alvo específico** — mais granular que a persona geral. Ex: não "mulheres 30-45", mas "mulheres 30-45 que já tentaram dieta sem sucesso".
3. **Escrever Variação A (ângulo Dor/Frustração)** — hook que toca em uma dor ativa do público. Texto da imagem provocativo, primary text com empatia + solução, CTA suave.
4. **Escrever Variação B (ângulo Transformação/Resultado)** — hook baseado em resultado concreto (número, tempo, caso). Primary text com prova social ou dado específico, CTA orientado à ação.
5. **Escrever Variação C (ângulo Curiosidade/Autoridade)** — hook que abre um loop de curiosidade. Primary text com dado de autoridade ou número de casos, CTA de descoberta.
6. **Verificar cada variação** — texto da imagem ≤10 palavras? Headline ≤40 chars? Primary text com hook nos primeiros 125 chars? Nenhuma promessa que viole políticas Meta?

## Output Format

```markdown
## Criativos de Tráfego Pago — [Nome do Cliente] | [Mês/Ano]

---

### [ANÚNCIO NN] [Objetivo da campanha]
**Público-alvo:** [descrição específica]
**Objetivo:** [conversão / lead / tráfego]

**VARIAÇÃO A — [Ângulo: Dor]**
- Texto da imagem: "[máx 10 palavras]"
- Headline: "[máx 40 chars]"
- Primary text: "[hook nos primeiros 125 chars] [restante do texto]"
- CTA button: [texto do botão]

**VARIAÇÃO B — [Ângulo: Transformação]**
- Texto da imagem: "[máx 10 palavras]"
- Headline: "[máx 40 chars]"
- Primary text: "[hook nos primeiros 125 chars] [restante]"
- CTA button: [texto do botão]

**VARIAÇÃO C — [Ângulo: Curiosidade]**
- Texto da imagem: "[máx 10 palavras]"
- Headline: "[máx 40 chars]"
- Primary text: "[hook nos primeiros 125 chars] [restante]"
- CTA button: [texto do botão]

---
[repetir para cada anúncio]
```

## Output Example

```markdown
## Criativos de Tráfego Pago — Nutri Carla Mendes | Maio 2026

---

### [ANÚNCIO 01] Captação de leads para consulta inicial
**Público-alvo:** Mulheres 28-45, região SP, que seguem perfis de saúde/emagrecimento
**Objetivo:** lead (consulta gratuita)

**VARIAÇÃO A — Ângulo: Dor**
- Texto da imagem: "Você faz tudo certo e não emagrece?"
- Headline: "Descubra o que está travando seus resultados"
- Primary text: "Depois de anos sem resultado, 94% das minhas pacientes atingem a meta em até 90 dias. Não é dieta — é estratégia personalizada para o seu corpo, rotina e objetivo."
- CTA button: Saiba mais

**VARIAÇÃO B — Ângulo: Transformação**
- Texto da imagem: "De 78kg para 62kg em 4 meses. Sem cortar tudo."
- Headline: "A nutrição que funciona para você, não para todo mundo"
- Primary text: "Maria perdeu 16kg em 4 meses sem jejum, sem cortar carboidrato, sem academia todo dia. O que mudou? A estratégia nutricional foi adaptada para a rotina real dela."
- CTA button: Quero saber como

**VARIAÇÃO C — Ângulo: Curiosidade**
- Texto da imagem: "78% dos casos de dieta que falha têm 1 erro em comum"
- Headline: "Você comete esse erro? Descubra agora"
- Primary text: "Depois de 500+ atendimentos, identifiquei o padrão que sabota quase todo mundo. Não é o que você está comendo — é como sua estratégia está montada para o seu metabolismo."
- CTA button: Descobrir agora
```

## Quality Criteria

- [ ] 3 variações A/B/C com ângulos emocionais distintos por criativo
- [ ] Texto da imagem: máx 10 palavras em todas as variações
- [ ] Headline: máx 40 caracteres em todas as variações
- [ ] Primary text: hook presente nos primeiros 125 chars de cada variação
- [ ] Nenhuma promessa que viole políticas Meta (sem "garantido", sem claims absolutos de saúde)

## Veto Conditions

Rejeitar e refazer se:
1. Variações com o mesmo ângulo emocional — anula o propósito do teste A/B
2. Primary text sem hook nos primeiros 125 chars — o Instagram trunca e o usuário não vê o benefício principal
