---
task: "Criar Carrosséis Educativos"
order: 1
input: |
  - calendario_mensal: Calendário com todas as pautas do mês, incluindo as pautas de carrossel
  - briefing_cliente: Briefing com tom de voz, restrições e persona do cliente
output: |
  - carrosseis: Copy completo de todos os carrosséis do mês (texto por slide + caption + hashtags)
---

# Criar Carrosséis Educativos

Produz o copy completo de todos os carrosséis do mês para o Instagram, com base nas pautas do calendário aprovado. Cada carrossel entrega o texto de todos os slides, caption complementar e hashtags.

> Aplica os **Princípios Globais de Qualidade** definidos em `pipeline/data/principles-global.md`. As regras abaixo são específicas do formato carrossel e complementam esses princípios sem substituí-los.

## Process

1. **Identificar as pautas de carrossel** — extrair do calendário todas as pautas marcadas como [CARROSSEL]. Listar quantos serão criados.
2. **Identificar o modo de cada carrossel** — ler o modo definido por Eduardo nas notas da pauta:
   - **Suspense (2-3 slides):** gancho + revelação + CTA. Estrutura mínima com máximo impacto.
   - **Padrão (4-6 slides):** progressão com desenvolvimento. Mais usado para listas, processos e educativo.
   - **Necessário (até 8 slides):** quando o conteúdo exige mais etapas sem poder comprimir sem perder clareza.
3. **Para cada carrossel, ler a pauta completa** — hook, ângulo emocional, CTA, modo e orientação de retenção indicados por Eduardo.
4. **Escrever o Slide 1 (capa/hook)** — afirmação provocativa ou pergunta que funciona standalone. Máx 15 palavras. Sem explicação, sem contexto.
5. **Escrever os slides de desenvolvimento** — uma ideia por slide, máx 15 palavras. Aplicar a orientação de retenção da pauta: cada slide deve avançar a narrativa e deixar uma pequena lacuna ou tensão que puxa para o próximo. Nenhum slide repete o anterior. **A estrutura não pode ser percebida pelo leitor:** labels numerados ("Mudança 1", "Grupo 2") não devem ser o único fio condutor da narrativa — a progressão deve ser sentida como descoberta, não organização visível. Listas são ferramenta de compressão quando houver ganho narrativo claro (2-4 elementos por slide), não formato padrão.
6. **Posicionar o slide de prova** — estatística, caso real ou contraste antes/depois que valida o argumento. Posição livre: colocar onde tiver maior impacto narrativo, não necessariamente como penúltimo slide.
7. **Escrever o slide de CTA** — pergunta retórica + ação específica conforme pauta. Nunca "compre agora".
8. **Escrever a caption** — abertura com hook diferente do Slide 1 (mesmo ângulo, entrada diferente), desenvolvimento complementar (não repetição dos slides), CTA distinto do slide de CTA.
9. **Verificar regras de escrita** — sem hífens (-) ou travessões (—) nos textos gerados.

## Output Format

```markdown
## Carrosséis — [Nome do Cliente] | [Mês/Ano]

---

### [CARROSSEL NN] [Título da Pauta]

**SLIDE 1 (CAPA/HOOK):**
[máx 15 palavras — afirmação ou pergunta sem explicação]

**SLIDE 2:**
[título/label se for lista] [afirmação em máx 15 palavras]

**SLIDE 3:**
[próximo ponto]

[...slides até o 6]

**SLIDE 7 (DADO/PROVA):**
[estatística, caso ou contraste que valida o argumento]

**SLIDE 8 (CTA):**
[pergunta retórica]
[ação específica]

**CAPTION:**
[hook de abertura diferente do Slide 1]

[desenvolvimento complementar — 2-3 linhas]

[CTA final — diferente do Slide 8] [emoji]

[#hashtags]

---
[repetir para cada carrossel]
```

## Output Example

```markdown
## Carrosséis — Nutri Carla Mendes | Maio 2026

---

### [CARROSSEL 01] 5 erros que sabotam sua dieta

**SLIDE 1 (CAPA/HOOK):**
você faz tudo certo mas não emagrece? o erro pode ser um desses 5.

**SLIDE 2:**
Erro #1
comer "saudável" sem saber a quantidade certa para o seu corpo.

**SLIDE 3:**
Erro #2
pular refeições para compensar o excesso de ontem.

**SLIDE 4:**
Erro #3
tomar suplemento sem necessidade. o que não falta, sobra.

**SLIDE 5:**
Erro #4
seguir dieta de influencer sem a sua biometria ou rotina.

**SLIDE 6:**
Erro #5
achar que o problema é falta de disciplina.
(quase nunca é)

**SLIDE 7 (DADO/PROVA):**
levantamento 2025: 78% das pessoas que não conseguem manter uma dieta têm um erro de ESTRATÉGIA, não de força de vontade.

**SLIDE 8 (CTA):**
qual desses você se identificou?
me conta nos comentários — vou te responder. 🥗

**CAPTION:**
a maioria das pessoas que me procura já tentou de tudo.

e sabe o que quase sempre descobrimos juntas? o problema não era a dieta — era a estratégia.

esses 5 erros aparecem em 8 de cada 10 casos que eu vejo aqui. você se identificou com algum? ↓

#nutricao #alimentacaosaudavel #emagrecimento #estrategiaalimentar
```

## Quality Criteria

- [ ] Modo identificado e respeitado: suspense (2-3), padrão (4-6), necessário (até 8)
- [ ] Slide 1: hook com máx 15 palavras, sem explicação ou contexto
- [ ] Slides de desenvolvimento: máx 15 palavras cada, uma ideia por slide, progressão com micro-tensões
- [ ] Slide de prova: dado, estatística ou contraste presente, na posição de maior impacto
- [ ] Slide de CTA: pergunta + ação específica
- [ ] Progressão narrativa: slides avançam a narrativa, sem repetição, com lacunas de retenção
- [ ] Caption: não repete os slides, hook de abertura diferente, CTA distinto
- [ ] Sem hífens (-) ou travessões (—) nos textos gerados
- [ ] Estrutura não perceptível: labels numerados não são o único fio condutor da narrativa; a progressão é sentida, não anunciada

## Veto Conditions

Rejeitar e refazer se:
1. Slide 1 tem mais de 15 palavras ou inclui explicação — capa que explica antes de fisgar não converte
2. Caption resume os slides em vez de complementar — quem leu os slides já sabe o conteúdo
3. Slides sem progressão narrativa entre si — conteúdo formato aula sem condução não retém
4. Slides cujo único fio condutor é um label numerado ("Mudança 1", "Grupo 2") sem narrativa subjacente — estrutura visível elimina a experiência de descoberta
