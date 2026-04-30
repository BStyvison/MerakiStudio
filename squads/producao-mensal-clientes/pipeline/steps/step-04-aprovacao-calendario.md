---
type: checkpoint
inputFile: squads/producao-mensal-clientes/output/calendario-mensal.md
---

# Step 04: Aprovação do Calendário

O usuário revisa o calendário editorial completo criado por Eduardo Estratégia e decide se aprova, solicita ajustes ou rejeita para replanejamento.

## Context Loading

- `squads/producao-mensal-clientes/output/calendario-mensal.md` — calendário completo com todas as pautas

## Instructions

### Process

1. **Apresentar o resumo do calendário** ao usuário:
   > "Eduardo Estratégia criou o calendário de [Mês/Ano] para [Cliente]. Confira o arquivo [calendario-mensal.md] e me diga:"

2. **Perguntar ao usuário**:
   - O calendário está aprovado?
   - Há pautas para ajustar, remover ou adicionar?
   - Algum hook ou CTA que precisa ser alterado?

3. **Se APROVADO** → prosseguir para os steps de produção (Steps 5-9).
4. **Se AJUSTES SOLICITADOS** → Eduardo Estratégia corrige as pautas específicas e retorna ao checkpoint.
5. **Se REPROVADO** → Eduardo Estratégia recria o calendário do zero com nova direção informada pelo usuário.

**Nota importante:** A produção (feeds, carrosséis, stories, anúncios, reels) só começa após a aprovação do calendário. Todos os criadores usam o calendário aprovado como base.

## Output Format

Não gera arquivo de output — a aprovação é registrada pelo pipeline runner como confirmação do usuário para prosseguir.

## Output Example

> Apresentar ao usuário:

```
Calendário de [Mês/Ano] — [Cliente] está pronto para revisão.

Abra o arquivo para conferir: squads/producao-mensal-clientes/output/[run_id]/v1/calendario-mensal.md

Resumo:
- [N] feeds | [N] carrosséis | [N] stories | [N] anúncios | [N] reels = [total] peças
- Tema do mês: [tema]

O calendário está aprovado para produção?
```

## Veto Conditions

Não aplicável — este é um checkpoint de decisão do usuário.

## Quality Criteria

- [ ] Calendário apresentado ao usuário para revisão
- [ ] Usuário confirmou aprovação antes de prosseguir para produção
