# Prompt — Geração de Casos de Teste de uma Feature

> Prompt final do Desafio Criativo DIO. Cole na sua IA de preferência (ChatGPT, Gemini, Claude)
> para gerar a tabela de casos de teste da funcionalidade descrita.

```text
Gere casos de teste para a funcionalidade descrita abaixo.

Funcionalidade: Aplicação de cupom de desconto no carrinho de compras
Produto: Aplicativo de e-commerce de varejo, onde clientes compram produtos
e acompanham entregas pelo celular
Quem executa essa ação: Cliente autenticado, na tela de revisão do carrinho,
antes de escolher a forma de pagamento

O caminho principal, passo a passo:
1. O cliente acessa o carrinho com pelo menos um produto adicionado.
2. O cliente digita o código do cupom no campo "Adicionar cupom" e toca no
   botão "Aplicar".
3. O sistema valida o código, calcula o desconto sobre o subtotal dos
   produtos e atualiza o valor total do pedido.
4. O sistema exibe a tag do cupom aplicado com o valor descontado destacado
   em verde e a opção de remover o cupom.

Regras de negócio que valem para essa funcionalidade:
- O cupom só é válido para carrinhos com subtotal mínimo de R$ 100,00
  (sem contar o valor do frete).
- Cada cupom possui uma data de validade e só pode ser aplicado até as
  23h59 do dia de expiração.
- O cliente só pode utilizar o mesmo cupom uma única vez por CPF.
- Não é permitido acumular mais de um cupom no mesmo pedido.
- O campo de cupom não aceita espaços em branco nem caracteres especiais
  (apenas letras e números, com no máximo 15 caracteres).

Cubra obrigatoriamente estes tipos de caso:
- Caminho feliz: a execução completa, sem erro.
- Caminho alternativo: cliente que já tem um cupom aplicado, remove esse
  cupom e aplica um código diferente válido.
- Erro e validação: uma tentativa que viola cada regra listada acima
  (subtotal abaixo do mínimo, cupom expirado, cupom já utilizado pelo
  mesmo CPF, tentativa de aplicar um segundo cupom e código com
  caracteres inválidos).
- Borda: carrinho com subtotal exatamente de R$ 100,00, carrinho com
  subtotal de R$ 99,99, aplicação do cupom exatamente às 23h59 do dia de
  expiração e às 00h00 do dia seguinte, e código com exatamente 15
  caracteres vs. 16 caracteres.

Quero receber 12 casos de teste, em tabela Markdown com as colunas:
ID, Título, Tipo, Pré-condição, Passos, Resultado esperado.

O que evitar:
- Não invente campo, botão, tela ou mensagem que não aparece na descrição acima.
- Não repita o mesmo caso com outro título.
- Não escreva resultado esperado vago como "o sistema funciona corretamente"
  ou "dá erro". Diga exatamente o que muda ou aparece na tela.

Antes da tabela, liste em tópicos qualquer ponto da descrição que esteja
ambíguo para você.
```

## Por que esse prompt funciona

- **Descrição concreta**: funcionalidade real de e-commerce, não um exemplo genérico;
- **Regras de negócio explícitas**: 5 regras que geram casos de erro e borda;
- **Tipos de caso nomeados**: caminho feliz, alternativo, erro e borda — evita
  que a IA produza só variações do caminho feliz;
- **Valores concretos nas bordas**: R$ 100,00 vs. R$ 99,99, 23h59 vs. 00h00,
  15 vs. 16 caracteres — nada de "valor inválido" genérico;
- **Formato travado**: tabela Markdown com colunas definidas;
- **Anti-alucinação**: "não invente campo/botão/mensagem" + "aponte ambiguidades".
