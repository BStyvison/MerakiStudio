---
type: checkpoint
inputFile: squads/producao-mensal-clientes/output/relatorio-revisao.md
outputFiles:
  - squads/producao-mensal-clientes/output/relatorio-revisao.md
  - clients/{slug}/_memory/runs/YYYY-MM-run-log.md
---

# Step 14: Aprovação Final e Entrega

O usuário lê o relatório de revisão, aprova a entrega e o sistema registra o run-log do mês. Ao final, o usuário é orientado a preencher o corrections.md após a entrega ao cliente.

## Context Loading

- `squads/producao-mensal-clientes/output/relatorio-revisao.md` — relatório completo com scores e veredicto
- `squads/producao-mensal-clientes/output/briefing-cliente.md` — tema e configuração da run (para o run-log)
- `clients/{slug}/_memory/client-memories.md` — memória do cliente (para verificar se os aprendizados anteriores foram aplicados)

## Instructions

### Process

1. **Apresentar o veredicto de Renata** — score geral, status por formato e problemas identificados.

2. **Perguntar ao usuário** como quer prosseguir:
   - Aprovar e entregar
   - Aplicar os ajustes indicados por Renata primeiro
   - Retrabalhar uma categoria do zero

3. **Se APROVADO:**

   **a. Gerar o run-log automaticamente**
   Criar `clients/{slug}/_memory/runs/YYYY-MM-run-log.md` usando o template em `clients/_template-run-log.md`.
   Preencher com os dados da run atual:
   - Tema e briefing do `briefing-cliente.md`
   - Scores e veredicto do `relatorio-revisao.md`
   - Decisões dos checkpoints (Steps 4, 10, 14)
   - Melhor e pior pauta da run

   **b. Atualizar o histórico no perfil do cliente**
   Adicionar uma linha na tabela `## Histórico de Runs` em `clients/{slug}/perfil.md`:
   `| YYYY-MM | [tema do mês] | [N] peças | [veredicto Renata] |`

   **c. Orientar o usuário sobre as próximas etapas do feedback loop**
   Apresentar a mensagem abaixo antes de encerrar:

   ```
   ✅ Run de [Mês/Ano] aprovada. Run-log salvo em:
   clients/[slug]/_memory/runs/[YYYY-MM]-run-log.md

   Próximos passos do feedback loop:

   1. AGORA — antes de enviar ao cliente:
      Se fizer qualquer edição manual nos arquivos de output,
      registre em clients/[slug]/_memory/runs/[YYYY-MM]-corrections.md
      (use o template em clients/_template-corrections.md)

   2. APÓS A ENTREGA — quando o cliente der retorno:
      Adicione o feedback no campo "Feedback do cliente" do corrections.md

   3. ANTES DA PRÓXIMA RUN:
      Revise o corrections.md e atualize client-memories.md com os
      aprendizados que se repetirão no futuro.
   ```

4. **Se AJUSTES** → aplicar correções indicadas por Renata e retornar ao checkpoint para aprovação.

5. **Se REPROVADO** → registrar razão e retornar ao Step 5 para retrabalho completo.

## Output Format

Gera `clients/{slug}/_memory/runs/YYYY-MM-run-log.md` automaticamente ao aprovar.
Atualiza `clients/{slug}/perfil.md` (tabela de histórico).

## Output Example — Run Log gerado

```markdown
---
client: leila-fonseca
month: "2026-05"
status: completed
renata_score: 7.8
---

# Run Log — Leila Fonseca Silva | Maio 2026

## Configuração da Run
- **Tema do mês:** Alimentação prática para mães que trabalham
- **Briefing especial:** Maio é mês das mães — foco em rotina corrida
- **Peças produzidas:** 4 feeds | 3 carrosséis | 4 stories | 1 anúncio | 2 reels = 14

## Veredicto da Renata
- **Score geral:** 7.8/10
- **Por formato:** Feed 8.2 | Carrossel 7.8 | Stories 6.5 | Anúncio 7.9 | Reel 6.6
- **Status:** CONDICIONAL
- **Problemas apontados:** Frame 1 de stories com 4 linhas; hook de reel com 14 palavras

## Checkpoints — Decisões do Usuário
- **Step 4 (calendário):** aprovado sem ajustes
- **Step 10 (conteúdo):** ajuste em stories 03 — usuário pediu redução do frame 1
- **Step 14 (final):** aprovado

## Destaques da Run
- **Melhor pauta:** Carrossel 01 — alto save rate estimado, dado impactante
- **Pauta mais problemática:** Stories 03 — frame 1 muito longo
- **Formato com melhor performance:** Feed — score 8.2

## Referências utilizadas
- Hook "direito revelado" da @arianafurtadoadv aplicado nos carrosséis previdenciários

## Observações para a próxima run
- Calibrar Sofia Stories para máximo 2 linhas no Frame 1 desde o início
```

## Veto Conditions

Não aplicável — este é o checkpoint final de decisão do usuário.

## Quality Criteria

- [ ] Veredicto de Renata apresentado com scores por formato
- [ ] Run-log gerado e salvo em `clients/{slug}/_memory/runs/`
- [ ] Histórico do perfil atualizado com a linha do mês
- [ ] Usuário orientado sobre o corrections.md e o próximo passo do feedback loop
