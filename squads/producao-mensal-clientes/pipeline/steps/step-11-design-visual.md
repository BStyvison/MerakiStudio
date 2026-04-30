---
execution: subagent
agent: diana-design
model_tier: powerful
condition: "cliente_usa_design == true"
inputFiles:
  - squads/producao-mensal-clientes/output/posts-feed.md
  - squads/producao-mensal-clientes/output/carrosseis.md
outputFile: squads/producao-mensal-clientes/output/layouts-design.md
---

# Step 11: Design Visual (Condicional)

Diana Design cria os layouts visuais para os posts estáticos e capas de carrosséis aprovados. Este step só é executado quando o cliente usa design (`cliente_usa_design == true`).

## Context Loading

- `squads/producao-mensal-clientes/output/posts-feed.md` — textos aprovados dos posts estáticos
- `squads/producao-mensal-clientes/output/carrosseis.md` — textos aprovados dos carrosséis (slide 1/capa)
- `squads/producao-mensal-clientes/output/briefing-cliente.md` — identificação do cliente e configuração do mês
- `clients/{slug}/assets/brand-kit.md` — paleta completa, tipografia, padrões por formato, regras de logo e mídia

## Instructions

### Process

1. **Verificar se o step deve ser executado** — confirmar que `cliente_usa_design == true` no briefing.
2. **Listar peças a layoutar** — extrair todos os posts de [FEED] e as capas (Slide 1) de [CARROSSEL].
3. **Para cada peça**, ler o texto da imagem aprovado e gerar o layout seguindo a identidade visual do cliente.
4. **Posts estáticos** — layout 1:1 (1080x1080px) com texto da imagem + elementos visuais da marca.
5. **Capas de carrossel** — layout 1:1 (1080x1080px) para o Slide 1 com hook visual destacado.
6. **Documentar cada layout** — descrever escolhas visuais, cores usadas, tipografia, e instrução de uso.
7. **Salvar referências** dos templates gerados para reutilização em runs futuros.

## Output Format

```markdown
## Layouts Visuais — [Cliente] | [Mês/Ano]

---

### Layout [FEED NN] — [Título]
**Tipo:** Post estático | 1080x1080px
**Texto aplicado:** "[texto da imagem]"
**Cores:** [cor primária / cor secundária]
**Tipografia:** [fonte + peso]
**Elementos visuais:** [descrição dos elementos de marca]
**Arquivo:** [referência ou URL do template]

---

### Layout [CARROSSEL NN] — Capa
**Tipo:** Capa de carrossel | 1080x1080px
**Texto aplicado:** "[slide 1 do carrossel]"
**Cores:** [cor primária / cor secundária]
**Tipografia:** [fonte + peso]
**Elementos visuais:** [descrição]
**Arquivo:** [referência ou URL do template]

---
```

## Output Example

```markdown
## Layouts Visuais — Dra. Carla Mendes | Maio 2026

---

### Layout [FEED 01] — Você NÃO precisa de 2h na cozinha
**Tipo:** Post estático | 1080x1080px
**Texto aplicado:** "você NÃO precisa de 2 horas na cozinha para comer bem."
**Cores:** verde-sage #7A9E7E (fundo) / branco #FFFFFF (texto)
**Tipografia:** Playfair Display Bold (destaque) + Inter Regular (corpo)
**Elementos visuais:** textura sutil de folha no canto inferior direito, logo discreta no canto superior esquerdo
**Arquivo:** template-feed-carla-maio2026-01

---

### Layout [CARROSSEL 01] — Capa
**Tipo:** Capa de carrossel | 1080x1080px
**Texto aplicado:** "você faz tudo certo mas não emagrece? o erro pode ser um desses 5."
**Cores:** verde-escuro #2D5A3D (fundo) / creme #F5F0E8 (texto)
**Tipografia:** Playfair Display Bold em destaque, número "5" em tamanho grande como elemento visual
**Elementos visuais:** divisória geométrica horizontal, ponto de interrogação tipográfico como elemento decorativo
**Arquivo:** template-carrossel-carla-maio2026-01
```

## Veto Conditions

Rejeitar e refazer se:
1. Layout sem seguir a paleta de cores do briefing do cliente — identidade visual não é opcional
2. Texto da imagem diferente do aprovado em Step 10 — não alterar copy após aprovação do usuário

## Quality Criteria

- [ ] Layout gerado para cada post estático aprovado
- [ ] Layout de capa gerado para cada carrossel aprovado
- [ ] Paleta de cores e tipografia do cliente respeitadas
- [ ] Cada layout documentado com instruções de uso
- [ ] Referências de template salvas para reutilização
