---
type: checkpoint
outputFile: squads/producao-mensal-clientes/output/briefing-cliente.md
---

# Step 01: Briefing do Cliente

Antes de iniciar a pesquisa e o planejamento, identifica o cliente e coleta as informações do mês. Se o cliente já tem perfil salvo em `clients/`, carrega os dados fixos e pede apenas o que muda neste mês.

## Context Loading

- `squads/producao-mensal-clientes/clients/` — perfis de clientes cadastrados
- `_opensquad/_memory/company.md` — contexto da Meraki
- `squads/producao-mensal-clientes/_memory/memories.md` — aprendizados de runs anteriores

## Instructions

### Process

#### 1. Verificar clientes cadastrados

Listar todos os arquivos `perfil.md` dentro de subpastas de `clients/`. Dois caminhos possíveis:

---

**CAMINHO A — Cliente já cadastrado**

1. Apresentar a lista de clientes disponíveis ao usuário e pedir que selecione um, ou escolha "Novo cliente".
2. Se cliente selecionado → carregar `clients/[slug]/perfil.md`.
3. Exibir resumo do perfil:
   - Nome, nicho, tom de voz
   - Restrições fixas
   - Quantidades padrão
4. Perguntar ao usuário:

   **a. Briefing do mês:**
   > "Qual o foco deste mês para [cliente]? (ou deixe em branco para usar tendências do nicho)"
   
   **b. Confirmar ou ajustar quantidades:**
   > "As quantidades padrão são: [X] feeds | [X] carrosséis | [X] stories | [X] anúncios | [X] reels. Mantém ou ajusta?"
   
   **c. Alguma restrição adicional este mês?**
   > Além das restrições fixas do perfil.

5. Salvar briefing com dados do perfil + informações do mês.

---

**CAMINHO B — Novo cliente**

1. Coletar informações completas:

   **a. Qual o cliente?**
   Exemplos: "Dra. Carla Mendes — nutricionista", "Escritório Silva Advogados"

   **b. Briefing do mês:**
   Tema, campanha ou foco especial. Se não houver → Pedro Pesquisa usará tendências do nicho.

   **c. Quantidades por formato:**
   - Posts estáticos (feed): ___
   - Carrosséis: ___
   - Sequências de stories: ___
   - Criativos de anúncio: ___
   - Roteiros de vídeo/reel: ___

   **d. Usa design visual?** Sim / Não

   **e. Restrições ou observações?**

2. Perguntar: **"Deseja salvar este cliente para próximos runs?"**
   - Se sim → criar `clients/[slug]/perfil.md` com os dados fornecidos usando o template.
   - Se não → continuar sem salvar.

3. Salvar briefing no arquivo de output.

---

### Regra para quantidades

Se o usuário confirmar as quantidades padrão sem alteração, usar exatamente os valores do perfil. Se ajustar, registrar os novos valores. As quantidades no briefing são lei — Eduardo Estratégia e todos os criadores produzirão exatamente esses números.

## Output Format

```markdown
# Briefing do Cliente — [Run ID]

## Identificação
- **Cliente:** [nome e nicho]
- **Perfil:** [cadastrado / novo]
- **Data do run:** [data]

## Briefing do Mês
[briefing fornecido ou "Sem briefing específico — usar tendências e benchmarks do nicho"]

## Quantidades Definidas
- Posts estáticos (feed): [N]
- Carrosséis: [N]
- Sequências de stories: [N]
- Criativos de anúncio: [N]
- Roteiros de vídeo/reel: [N]
- **Total:** [N] peças

## Configuração
- Usa design visual: [Sim / Não]

## Tom de Voz
[tom padrão do perfil ou definido agora]

## Restrições e Observações
[restrições fixas do perfil + restrições adicionais do mês, ou "Nenhuma"]
```

## Output Example

```markdown
# Briefing do Cliente — run-2026-05

## Identificação
- **Cliente:** Dra. Carla Mendes — Nutricionista, SP
- **Perfil:** cadastrado
- **Data do run:** 29/04/2026

## Briefing do Mês
Tema: alimentação prática para mães que trabalham — Maio é mês das mães, foco em como se alimentar bem com rotina corrida. Tom acolhedor e prático, sem culpa.

## Quantidades Definidas
- Posts estáticos (feed): 4
- Carrosséis: 3
- Sequências de stories: 4
- Criativos de anúncio: 1
- Roteiros de vídeo/reel: 2
- **Total:** 14 peças

## Configuração
- Usa design visual: Sim

## Tom de Voz
Íntimo — linguagem de conversa, primeira pessoa, sem jargão clínico.

## Restrições e Observações
Não mencionar jejum intermitente. Não usar o termo "emagrecer" — preferir "perder peso com saúde".
```

## Veto Conditions

Rejeitar e refazer se:
1. Quantidades não foram definidas — sem números os criadores não sabem quanto produzir
2. Cliente não foi identificado — o run não pode começar sem saber para quem é o conteúdo
