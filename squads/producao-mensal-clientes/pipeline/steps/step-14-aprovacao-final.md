---
type: checkpoint
inputFile: squads/producao-mensal-clientes/output/relatorio-revisao.md
---

# Step 14: Aprovação Final e Entrega

O usuário lê o relatório de revisão de Renata Revisão e decide se aprova a entrega final do mês, solicita os ajustes indicados ou rejeita para retrabalho completo.

## Context Loading

- `squads/producao-mensal-clientes/output/relatorio-revisao.md` — relatório completo com scores, problemas e veredicto
- `squads/producao-mensal-clientes/output/posts-feed.md` — versão final dos posts
- `squads/producao-mensal-clientes/output/carrosseis.md` — versão final dos carrosséis
- `squads/producao-mensal-clientes/output/stories.md` — versão final dos stories
- `squads/producao-mensal-clientes/output/criativos-anuncio.md` — versão final dos anúncios
- `squads/producao-mensal-clientes/output/roteiros-video.md` — versão final dos roteiros

## Instructions

### Process

1. **Apresentar o veredicto de Renata** — score geral, status por formato e problemas identificados.
2. **Indicar os arquivos** para o usuário revisar se quiser verificar o conteúdo final.
3. **Perguntar ao usuário**:
   - Aprova a entrega conforme o veredicto de Renata?
   - Quer aplicar os ajustes indicados no relatório?
   - Quer enviar o conteúdo ao cliente ou exportar?

4. **Se APROVADO** → pipeline concluído. Atualizar `_memory/memories.md` com aprendizados do mês.
5. **Se AJUSTES** → aplicar correções indicadas por Renata e retornar ao checkpoint para aprovação.
6. **Se REPROVADO** → registrar razão e retornar ao Step 5 para retrabalho completo.

**Após aprovação:** Atualizar a memória do squad com:
- O que funcionou bem neste cliente/mês
- Padrões de conteúdo com melhor desempenho estimado
- Ajustes de tom ou formato para próximas runs

## Output Format

Não gera arquivo de conteúdo — a aprovação fecha o pipeline. O pipeline runner registra o status e atualiza a memória do squad.

## Output Example

```
Revisão final concluída por Renata Revisão.

Veredicto: CONDICIONAL | Score: 7.4/10

Destaques:
- Posts estáticos: 8.2 ✅
- Carrosséis: 7.8 ✅
- Stories: 6.5 ⚠️ (2 ajustes indicados)
- Anúncios: 7.9 ✅
- Roteiros: 6.6 ⚠️ (1 ajuste indicado)

Problemas identificados: 3 (2 alto, 1 médio)
Ver detalhes: squads/producao-mensal-clientes/output/relatorio-revisao.md

Como quer prosseguir?
- Aprovar e entregar — conteúdo vai para o cliente
- Aplicar os ajustes do relatório primeiro
- Retrabalhar do zero — indicar qual formato
```

## Veto Conditions

Não aplicável — este é o checkpoint final de decisão do usuário.

## Quality Criteria

- [ ] Veredicto de Renata apresentado ao usuário com scores por formato
- [ ] Problemas identificados listados de forma clara
- [ ] Usuário confirmou decisão final antes de encerrar o pipeline
- [ ] Memória do squad atualizada após aprovação com aprendizados do mês
