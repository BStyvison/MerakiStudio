---
type: checkpoint
condition: "cliente_usa_design == true"
inputFile: squads/producao-mensal-clientes/output/layouts-design.md
---

# Step 12: Aprovação do Design (Condicional)

O usuário revisa os layouts visuais criados por Diana Design e decide se aprova, solicita ajustes ou rejeita para redesign. Este step só é executado quando o cliente usa design (`cliente_usa_design == true`).

## Context Loading

- `squads/producao-mensal-clientes/output/layouts-design.md` — todos os layouts criados por Diana Design

## Instructions

### Process

1. **Informar ao usuário** que os layouts estão prontos para revisão.
2. **Apresentar o resumo** — quantos layouts de feed e quantas capas de carrossel foram criados.
3. **Indicar o arquivo** para o usuário abrir e revisar.
4. **Perguntar ao usuário**:
   - Os layouts estão aprovados?
   - Há ajustes de cor, tipografia ou elemento visual?
   - Algum layout que precisa ser refeito do zero?

5. **Se APROVADO** → prosseguir para Step 13 (revisão final).
6. **Se AJUSTES PONTUAIS** → Diana Design corrige os layouts específicos e retorna ao checkpoint.
7. **Se REPROVADO** → Diana Design refaz os layouts do zero com nova direção e retorna ao checkpoint.

## Output Format

Não gera arquivo de output — a aprovação é registrada pelo pipeline runner como confirmação para prosseguir.

## Output Example

```
Os layouts visuais de [Mês/Ano] — [Cliente] estão prontos para revisão.

Abra o arquivo para conferir: squads/producao-mensal-clientes/output/layouts-design.md

Resumo:
- [N] layouts de post estático
- [N] capas de carrossel

Os layouts estão aprovados para seguir para a revisão final?
```

## Veto Conditions

Não aplicável — este é um checkpoint de decisão do usuário.

## Quality Criteria

- [ ] Layouts apresentados ao usuário para revisão
- [ ] Usuário confirmou aprovação antes de prosseguir para revisão final
