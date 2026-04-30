---
type: checkpoint
inputFiles:
  - squads/producao-mensal-clientes/output/posts-feed.md
  - squads/producao-mensal-clientes/output/carrosseis.md
  - squads/producao-mensal-clientes/output/stories.md
  - squads/producao-mensal-clientes/output/criativos-anuncio.md
  - squads/producao-mensal-clientes/output/roteiros-video.md
---

# Step 10: Aprovação do Conteúdo Produzido

O usuário revisa todos os conteúdos produzidos pelos criadores e decide se aprova, solicita ajustes ou rejeita para retrabalho.

## Context Loading

- `squads/producao-mensal-clientes/output/posts-feed.md` — posts estáticos
- `squads/producao-mensal-clientes/output/carrosseis.md` — carrosséis
- `squads/producao-mensal-clientes/output/stories.md` — sequências de stories
- `squads/producao-mensal-clientes/output/criativos-anuncio.md` — criativos de tráfego pago
- `squads/producao-mensal-clientes/output/roteiros-video.md` — roteiros de reels

## Instructions

### Process

1. **Informar ao usuário** que todos os conteúdos estão prontos para revisão.
2. **Apresentar o resumo da produção** — quantas peças de cada formato foram entregues.
3. **Indicar os arquivos** para o usuário abrir e revisar.
4. **Perguntar ao usuário** sobre cada categoria:
   - Há peças para ajustar, remover ou complementar?
   - Algum texto que precisa ser reescrito?
   - Alguma peça que está pronta sem ajustes?

5. **Se APROVADO TUDO** → prosseguir para Step 11 (design, se aplicável) ou Step 13 (revisão final).
6. **Se AJUSTES PONTUAIS** → registrar as peças a ajustar e quais criadores devem corrigir. Após correções, retornar ao checkpoint.
7. **Se REJEIÇÃO DE CATEGORIA** → o criador responsável refaz todas as peças daquela categoria do zero e retorna ao checkpoint.

**Nota:** Aprovação parcial é válida — o usuário pode aprovar feeds e carrosséis mas pedir ajuste nos stories, por exemplo.

## Output Format

Não gera arquivo de output — a aprovação é registrada pelo pipeline runner como confirmação para prosseguir.

## Output Example

```
Todo o conteúdo de [Mês/Ano] — [Cliente] está pronto para revisão.

Abra os arquivos para conferir:
- Posts estáticos: squads/producao-mensal-clientes/output/posts-feed.md
- Carrosséis: squads/producao-mensal-clientes/output/carrosseis.md
- Stories: squads/producao-mensal-clientes/output/stories.md
- Anúncios: squads/producao-mensal-clientes/output/criativos-anuncio.md
- Roteiros: squads/producao-mensal-clientes/output/roteiros-video.md

Produção entregue:
- [N] posts estáticos | [N] carrosséis | [N] sequências de stories | [N] criativos de anúncio | [N] roteiros de reel

O conteúdo está aprovado para seguir?
- Aprovado — seguir para revisão final
- Ajustes pontuais — me diga o que precisa mudar
- Refazer categoria — indique qual formato precisa recomeçar
```

## Veto Conditions

Não aplicável — este é um checkpoint de decisão do usuário.

## Quality Criteria

- [ ] Todos os arquivos de conteúdo apresentados ao usuário para revisão
- [ ] Resumo de quantidades entregues exibido
- [ ] Usuário confirmou aprovação (total ou parcial) antes de prosseguir
