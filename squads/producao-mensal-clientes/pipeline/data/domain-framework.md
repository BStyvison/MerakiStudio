# Domain Framework — Produção de Conteúdo para Instagram

> **Princípios de Qualidade:** os princípios universais que orientam todos os formatos estão em `pipeline/data/principles-global.md`. Este arquivo define a arquitetura de pipeline e as metodologias específicas de cada fase.

## Framework Operacional Central

### Fase 1: Briefing e Contexto do Cliente
1. Coletar nome do cliente, nicho e persona-alvo
2. Verificar se há briefing específico para o run (tema, campanha, data especial)
3. Se não há briefing → usar tendências + benchmarks do nicho
4. Identificar tom de voz do cliente e restrições de conteúdo
5. Confirmar se o cliente usa design (ativa Diana Design)

### Fase 2: Pesquisa de Tendências
1. Pesquisar 3-5 tendências do nicho nos últimos 30 dias
2. Identificar 2-3 notícias com potencial de conteúdo
3. Listar 3 tópicos evergreen de alto potencial de saves
4. Extrair vocabulário do nicho (usar/evitar)
5. Entregar output estruturado para o planejador

### Fase 3: Definição de Pautas
1. Selecionar 1-2 tópicos prioritários da pesquisa
2. Definir tema do run com ângulo único e específico
3. Criar todas as pautas nas quantidades definidas pelo usuário no briefing
4. Para cada pauta: hook, ângulo emocional, CTA, notas para o criador
5. Para pautas de carrossel: incluir obrigatoriamente o modo (suspense/padrão/necessário) e a orientação de retenção
6. Verificar: formatos se complementam, CTAs variados ao longo do mês

### Fase 4: Produção em Paralelo
Os 4 criadores executam simultaneamente (subagents):
- **Fabio Feed** → 1 post estático (texto da imagem + caption + hashtags)
- **Carlos Carrossel** → 1 carrossel educativo (8 slides + caption)
- **Sofia Stories** → 1 sequência de stories (3-5 frames + stickers)
- **Victor Video** → 1 roteiro de reel (hook + desenvolvimento + CTA)

### Fase 5: Design Visual (condicional)
Ativa apenas quando cliente usa design:
1. Carregar template e visual-identity do cliente (se existirem)
2. Criar HTML/CSS para post estático e capa do carrossel
3. Renderizar e verificar antes de prosseguir
4. Entregar arquivos prontos para exportação

### Fase 6: Revisão
1. Revisar cada peça em 4 dimensões: briefing, hook, tom, CTA
2. Pontuar 1-10, threshold de aprovação: 7/10
3. Condicional (5-6): ajuste específico por linha/slide
4. Rejeitado (≤4): reescrever com nova direção

---

## Metodologia de Vídeo — Modelo ARTE

Aplicado exclusivamente a Reels. Obrigatório para Victor Video. Para carrosséis e feeds, aplicar os princípios de retenção e progressão conforme orientação de Eduardo nas pautas, sem obrigatoriedade estrutural rígida.

| Elemento | Descrição | Onde no roteiro |
|----------|-----------|-----------------|
| **A**tenção | Tensão, contradição ou provocação | Hook (0-2s) |
| **R**apidez | Entrada direta, sem apresentação ou contexto | Primeiras 3s — nenhuma introdução |
| **R**etenção | Lacunas criadas ao longo do desenvolvimento | Pontos intermediários |
| **T**ransformação | Promessa do hook entregue claramente | Último ponto de desenvolvimento |
| **E**ngajamento | CTA com convite à interação e palavra-chave | Últimos 5s |

---

## Modos de Carrossel

| Modo | Slides | Quando usar |
|------|--------|-------------|
| Suspense | 2-3 | Pergunta e resposta, revelação única, gancho + payoff |
| Padrão | 4-6 | Listas, processos, comparações, educativo com progressão |
| Necessário | até 8 | Quando o conteúdo exige mais etapas sem poder comprimir |

O modo deve ser definido por Eduardo na pauta. Carlos não decide o modo sozinho.
