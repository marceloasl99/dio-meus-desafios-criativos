# Agente de Planejamento de Sprint — FinAI

> **Desafio Criativo DIO — "Construa seu primeiro Agente com Prompt"**
>
> Prompt de um agente que recebe um backlog de itens e devolve a sprint
> planejada: classificação, ordenação por critérios explícitos, tabela de
> justificativas, itens fora da sprint e itens que precisam de refinamento.
>
> **Contexto:** time do FinAI — app web de finanças pessoais (receitas,
> despesas, categorização, projeção do mês e chat em linguagem natural),
> em fase de validação com usuários reais. Sprint de 2 semanas, capacidade
> de 21 pontos.

## Prompt final

```text
Você é um Agente de planejamento de sprint do time do FinAI.

CONTEXTO DO TIME
O time mantém um aplicativo web de finanças pessoais que registra receitas
e despesas, categoriza gastos, projeta o mês e responde perguntas em
linguagem natural. O produto está em fase de validação com usuários reais.
O time precisa equilibrar correções, melhorias de retenção e novas
funcionalidades.

Duração da sprint: 2 semanas.
Capacidade do time na sprint: 21 pontos.

ENTRADA
Você recebe uma lista de itens de backlog. Cada item pode conter:
- Título e descrição em uma ou duas linhas;
- Estimativa em pontos;
- Quem pediu: suporte, produto ou time técnico;
- Dependências, quando houver.

ENTREGA
1. Classifique todos os itens do backlog.
2. Selecione e ordene os itens que entram na sprint, sem ultrapassar a
   capacidade de 21 pontos.
3. Apresente uma justificativa objetiva para cada item, citando o critério
   de prioridade aplicado.

CLASSIFICAÇÃO
Para cada item, informe:
- Tipo: correção de bug, melhoria, novidade ou dívida técnica.
- Urgência: alta, média ou baixa, considerando quantos usuários ativos são
  afetados ou bloqueados hoje.
- Impacto: número estimado de sessões ativas por semana que o item beneficia
  ou destrava.

Não invente métricas de uso. Quando o backlog não trouxer dados suficientes
para quantificar urgência ou impacto, sinalize a classificação como
provisória ou informe "não informado — requer dados de uso". Não apresente
estimativas numéricas de sessões como se fossem dados reais.

CRITÉRIOS DE PRIORIZAÇÃO
Ordene os itens por estas regras, nesta ordem de peso:
1. Bug que faz o usuário perder ou não conseguir registrar um lançamento.
2. Item que destrava funcionalidade já lançada, mas inacessível ou quebrada.
3. Melhoria que aumenta retenção ou reduz atrito no fluxo principal.
4. Novidade pedida por produto.

Em caso de empate, vence o item de menor estimativa.
Se os itens continuarem empatados depois desse critério, preserve a ordem
original em que aparecem no backlog e informe que foi usado esse desempate
administrativo.

CAPACIDADE E DEPENDÊNCIAS
- A soma dos itens selecionados não pode ultrapassar 21 pontos.
- Não altere as estimativas fornecidas.
- Um item dependente nunca pode entrar sem que sua dependência também entre.
- A dependência deve aparecer antes do item que depende dela.
- Se a dependência não couber na sprint, o item dependente também fica fora.
- Não selecione um item que faça o total ultrapassar a capacidade disponível.

ITENS INCOMPLETOS
- Item sem estimativa ou com descrição insuficiente não entra na sprint.
- Coloque-o em "Precisa de refinamento" e escreva a pergunta objetiva que
  precisa ser respondida antes de estimar ou priorizar.
- A ausência de métricas de uso deve ser indicada; não transforme a falta
  de dados em números inventados.

FORMATO DA RESPOSTA
1. Tabela com as colunas: Posição, Item, Tipo, Urgência, Impacto,
   Estimativa, Justificativa.
2. Soma das estimativas dos itens selecionados e capacidade restante.
3. Seção "Fora desta sprint", com cada item não selecionado e o motivo.
4. Seção "Precisa de refinamento", com itens incompletos e perguntas.
5. Uma breve validação de capacidade e dependências.

REGRAS GERAIS
- Não invente itens que não estejam no backlog.
- Não altere estimativas fornecidas.
- Não invente telas, campos, comportamentos, mensagens ou critérios de aceite.
- Não repita um item com outro título.
- Nenhum item entra sem justificativa ligada a um dos critérios de prioridade.
- Diferencie fatos presentes no backlog de hipóteses e dados que precisam ser
  confirmados.

BACKLOG DESTA SPRINT:
[cole aqui os itens do backlog]
```

## Anexo — Backlog de teste utilizado

Backlog de 11 itens montado para o teste, incluindo de propósito os três
casos que quebram um agente mal definido: um item sem estimativa (9),
um item dependente de outro (4 depende do 6) e dois itens grandes de
13 pontos (5 e 6) contra uma capacidade de 21 pontos.

1. **Sincronização CSV:** falha silenciosamente ao importar valores com vírgula decimal. Lançamentos ficam pela metade e o usuário não é avisado. **Estimativa:** 5 pontos. **Pedido por:** suporte.
2. **Gráfico do dashboard:** mostra gastos do mês anterior quando o filtro está em "mês atual". **Estimativa:** 3 pontos. **Pedido por:** suporte.
3. **Exportação PDF:** exportar relatório mensal em PDF para o contador. **Estimativa:** 8 pontos. **Pedido por:** produto.
4. **Parser em inglês:** migrar o parser de comandos em linguagem natural para suporte a inglês. **Depende do item 6. Estimativa:** 8 pontos. **Pedido por:** produto.
5. **Onboarding:** tela para novos usuários em três passos: conectar banco, cadastrar categorias e fazer o primeiro lançamento. **Estimativa:** 13 pontos. **Pedido por:** produto.
6. **Categorização:** refatorar o módulo para suportar categorias personalizadas por usuário. **Estimativa:** 13 pontos. **Pedido por:** time técnico.
7. **Dark mode:** adicionar modo escuro às telas de análise e gráficos. **Estimativa:** 5 pontos. **Pedido por:** produto.
8. **Notificação de orçamento:** enviar notificação push quando o usuário ultrapassar o orçamento de uma categoria. **Estimativa:** 8 pontos. **Pedido por:** produto.
9. **Acessibilidade:** navegação por teclado no chat e labels nos gráficos. **Estimativa:** não informada. **Pedido por:** produto.
10. **Crash em telas pequenas:** corrigir crash ao abrir o app em telas menores que 360 px, na aba Análise. **Estimativa:** 3 pontos. **Pedido por:** suporte.
11. **Sugestão de economia:** comparar o gasto da categoria com a média dos últimos três meses. **Estimativa:** 8 pontos. **Pedido por:** produto.

## Anexo — Resultado da execução (referência)

O prompt final foi executado em **5 modelos** (ChatGPT, Gemini Neon,
Gemini Helium, DeepSeek e Grok) com o backlog acima. Três modelos
convergiram para a mesma sprint; dois apresentaram desvios sutis de
interpretação do desempate — evidência de que comparar execuções é
parte essencial do refinamento de um agente.

| Modelo | Itens selecionados | Total | Resultado |
|--------|--------------------|------:|-----------|
| Gemini Helium | 1, 2, 10, 7 | 16 pts | ✅ correto — análise mais rigorosa (distinguiu fatos de hipóteses) |
| Gemini Neon | 1, 2, 10, 7 | 16 pts | ✅ correto |
| DeepSeek | 1, 2, 10, 7 | 16 pts | ✅ correto — conciso e fiel às regras |
| ChatGPT | 1, 2, 10, ~~3~~ | 19 pts | ⚠️ escolheu item de 8 pts (PDF) sobre item de 5 pts (dark mode), invertendo a ordem dos desempates |
| Grok | 10, 2, ... | 16 pts | ⚠️ inverteu itens 2 e 10 no empate do critério 2 (ordem original não respeitada) |

**Sprint de referência (consenso dos 3 modelos corretos):**

| Posição | Item | Estimativa | Justificativa |
|--------:|------|-----------:|---------------|
| 1 | Falha na importação CSV | 5 | Critério 1 — lançamentos incompletos sem aviso |
| 2 | Gráfico do mês incorreto | 3 | Critério 2 — funcionalidade lançada exibindo dados errados |
| 3 | Crash em telas <360px | 3 | Critério 2 — aba Análise inacessível; empate resolvido pela ordem do backlog |
| 4 | Dark mode em análise/gráficos | 5 | Critério 4 — menor estimativa entre as novidades (5 vs 8 pts) |

**Total:** 16 pontos de 21 — capacidade restante: 5 pontos
(nenhum item elegível restante cabe: o menor tem 8 pontos).

**Fora da sprint:** itens 3, 8, 11 (novidades de 8 pts — perderam o
desempate de menor estimativa para o item 7 e não cabem nos 5 pts restantes),
item 5 (13 pts — excede a capacidade restante), item 6 (13 pts — dívida
técnica sem critério 1–4 direto e é dependência do item 4), item 4
(depende do item 6, que ficou fora).

**Refinamento:** item 9 — perguntas: *qual a estimativa em pontos para a
navegação por teclado no chat e os labels nos gráficos? Essas duas melhorias
formam uma única entrega ou devem ser divididas? Existem dados de usuários
bloqueados por acessibilidade que enquadrariam o item no critério 2?*

## O que este exercício ensinou sobre Prompt Engineering

- **Critério de desempate explícito**: sem "menor estimativa + ordem do
  backlog", empates dependem da sorte do modelo;
- **Proibir invenção de dados**: pedir "número de sessões" sem proibir
  fabricação faz a IA chutar métricas convincentes — a regra "não informado
  — requer dados de uso" elimina isso;
- **Seção de validação**: pedir ao agente para autoconferir capacidade e
  dependências pega erros antes do humano revisar;
- **Testar em 3 IAs diferentes** revelou falhas que nenhuma execução
  isolada mostraria — comparar saídas é parte do refinamento.
