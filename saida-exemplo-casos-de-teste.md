# Saída de exemplo — Casos de teste gerados pelo prompt

> Execução do [`prompt-casos-de-teste.md`](prompt-casos-de-teste.md) (funcionalidade:
> cupom de desconto em e-commerce). Documento os 12 casos gerados, servindo de
> evidência de que o prompt produz resultado utilizável.

## Pontos ambíguos identificados pela IA

- O que acontece se o cliente esvaziar o carrinho com um cupom já aplicado?
  (o desconto deve ser removido automaticamente ou o cupom permanece?)
- O código do cupom diferencia maiúsculas de minúsculas? (ex.: `BEMVINDO10` vs. `bemvindo10`)
- O desconto é percentual ou valor fixo? A regra de "subtotal mínimo" usa o
  subtotal antes ou depois de outros descontos?
- Existe limite de quantidade de cupons por CPF ao longo do tempo, além de
  "uma vez por cupom"?

## Tabela de casos de teste

| ID | Título | Tipo | Pré-condição | Passos | Resultado esperado |
|----|--------|------|--------------|--------|--------------------|
| CT-001 | Aplicar cupom válido com subtotal acima do mínimo | Caminho feliz | Cliente autenticado; carrinho com subtotal de R$ 150,00; cupom válido "BEMVINDO10" (10% off), dentro da validade e nunca usado pelo CPF | 1. Acessar o carrinho. 2. Digitar "BEMVINDO10" no campo "Adicionar cupom". 3. Tocar em "Aplicar" | Tag do cupom exibida com "-R$ 15,00" em destaque verde; total do pedido atualizado de R$ 150,00 para R$ 135,00; botão "Remover cupom" visível |
| CT-002 | Trocar cupom aplicado por outro válido | Caminho alternativo | Cliente autenticado; cupom "PRIMEIRA5" já aplicado; novo cupom válido "VOLTA10" disponível | 1. Tocar em "Remover cupom". 2. Digitar "VOLTA10". 3. Tocar em "Aplicar" | Cupom anterior removido; novo desconto calculado e exibido na tag; apenas um cupom permanece aplicado |
| CT-003 | Carrinho abaixo do subtotal mínimo | Erro e validação | Carrinho com subtotal de R$ 80,00; cupom válido "BEMVINDO10" | 1. Digitar "BEMVINDO10". 2. Tocar em "Aplicar" | Mensagem de erro informando que o cupom exige subtotal mínimo de R$ 100,00; total do pedido inalterado; nenhum cupom aplicado |
| CT-004 | Cupom expirado | Erro e validação | Carrinho com subtotal de R$ 200,00; cupom "BLACKFRI" com validade expirada ontem | 1. Digitar "BLACKFRI". 2. Tocar em "Aplicar" | Mensagem de erro informando que o cupom expirou; total inalterado; campo de cupom permanece para nova tentativa |
| CT-005 | Cupom já utilizado pelo mesmo CPF | Erro e validação | Cliente cujo CPF já usou o cupom "BEMVINDO10" em pedido anterior; carrinho com R$ 120,00 | 1. Digitar "BEMVINDO10". 2. Tocar em "Aplicar" | Mensagem de erro informando que o cupom já foi utilizado; nenhum desconto aplicado |
| CT-006 | Tentar aplicar segundo cupom | Erro e validação | Cupom "PRIMEIRA5" já aplicado; cliente tenta "VOLTA10" | 1. Digitar "VOLTA10" no campo de cupom (sem remover o anterior). 2. Tocar em "Aplicar" | Mensagem informando que não é permitido acumular cupons / que é preciso remover o cupom atual; cupom "PRIMEIRA5" permanece aplicado |
| CT-007 | Código com caracteres inválidos | Erro e validação | Carrinho com R$ 150,00 | 1. Digitar "BEM VINDO-10!" (espaço, hífen e exclamação). 2. Tocar em "Aplicar" | Mensagem de validação informando formato inválido (apenas letras e números); nenhum desconto aplicado |
| CT-008 | Subtotal exatamente no limite mínimo | Borda | Carrinho com subtotal de exatamente R$ 100,00; cupom "BEMVINDO10" válido | 1. Digitar "BEMVINDO10". 2. Tocar em "Aplicar" | Cupom aceito; desconto de R$ 10,00 aplicado; total passa a R$ 90,00 |
| CT-009 | Subtotal logo abaixo do limite | Borda | Carrinho com subtotal de R$ 99,99; cupom "BEMVINDO10" válido | 1. Digitar "BEMVINDO10". 2. Tocar em "Aplicar" | Cupom recusado pela regra dos R$ 100,00; mensagem de erro exibida; total permanece R$ 99,99 |
| CT-010 | Aplicar cupom no último minuto da validade | Borda | Carrinho com R$ 150,00; cupom válido até hoje às 23h59; relógio do sistema em 23h59 | 1. Digitar o código. 2. Tocar em "Aplicar" | Cupom aceito normalmente; desconto aplicado |
| CT-011 | Aplicar cupom após o fim da validade | Borda | Mesmo cupom do CT-010; relógio do sistema em 00h00 do dia seguinte | 1. Digitar o código. 2. Tocar em "Aplicar" | Cupom recusado como expirado; mensagem de erro exibida |
| CT-012 | Código no limite de caracteres | Borda | Carrinho com R$ 150,00; cupom válido com 15 caracteres (ex.: "CUPOMDEZ15OFF") | 1. Digitar o código de 15 caracteres → "Aplicar" (aceito). 2. Repetir com código de 16 caracteres → "Aplicar" | Código de 15 caracteres é aceito e desconto aplicado; código de 16 caracteres é rejeitado por exceder o limite do campo |

## Cobertura verificada

- ✅ Cada uma das 5 regras de negócio gerou pelo menos um caso de erro
- ✅ Casos de borda usam valores concretos (R$ 100,00/99,99; 23h59/00h00; 15/16 chars)
- ✅ Tipos cobertos: 1 caminho feliz + 1 alternativo + 5 erros + 5 bordas
- ✅ Nenhum campo, botão ou mensagem inventado — tudo veio da descrição do prompt
