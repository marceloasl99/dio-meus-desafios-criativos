# Prompt para geração de casos de teste de uma funcionalidade

> Preencha os campos entre colchetes com informações reais da funcionalidade antes de enviar este prompt à IA. Não deixe a IA presumir regras que não foram informadas.

## Prompt

Gere casos de teste para a funcionalidade descrita abaixo. Os casos devem ser objetivos, executáveis e suficientes para verificar o comportamento esperado da funcionalidade.

### 1. Descrição da funcionalidade

- **Funcionalidade:** [nome da feature]
- **Produto:** [nome ou descrição do sistema e sua finalidade]
- **Quem executa a ação:** [perfil do usuário e contexto em que utiliza a funcionalidade]

### 2. Caminho principal

Descreva a sequência normal de uso, desde a primeira ação até a conclusão:

1. [primeira ação realizada pelo usuário]
2. [resposta ou processamento realizado pelo sistema]
3. [próxima ação do usuário]
4. [resultado que indica a conclusão bem-sucedida da funcionalidade]

### 3. Regras de negócio

Considere somente as regras confirmadas abaixo. Não crie validações, restrições ou comportamentos que não estejam descritos.

- **Validação:** [campos obrigatórios, formatos aceitos ou outras validações]
- **Limites:** [quantidades, valores mínimos e máximos, prazos ou limites de data/hora]
- **Permissões:** [perfis autorizados e não autorizados a executar a ação]
- **Outras regras:** [demais regras relevantes; remova esta linha se não houver]

### 4. Cobertura obrigatória

Inclua casos de teste para todas as categorias abaixo:

- **Caminho feliz:** execução completa da funcionalidade com dados válidos.
- **Caminho alternativo:** outras formas válidas de realizar a ação ou variações previstas no comportamento da funcionalidade: [descreva as variações válidas].
- **Erros e validações:** tentativas que violem cada regra de negócio informada, incluindo validações, limites e permissões aplicáveis.
- **Casos de borda:** valores exatamente no limite e imediatamente fora dele. Para números, datas, horários e quantidades, informe valores concretos sempre que os dados fornecidos permitirem.

### 5. Quantidade e formato da resposta

Gere **[quantidade] casos de teste** em uma tabela Markdown com estas colunas, nesta ordem:

| ID | Título | Tipo | Pré-condição | Passos | Resultado esperado |
|---|---|---|---|---|---|

Preencha cada coluna com informações específicas:

- **ID:** identificador único e sequencial, por exemplo, CT-001.
- **Título:** resumo claro do cenário testado.
- **Tipo:** caminho feliz, alternativo, erro/validação ou borda.
- **Pré-condição:** estado ou dados necessários antes da execução. Use “Nenhuma” quando não houver pré-condição específica.
- **Passos:** ações numeradas e reproduzíveis para executar o teste.
- **Resultado esperado:** comportamento observável e específico do sistema, como mensagem, alteração de estado ou resultado exibido, desde que isso esteja descrito ou possa ser concluído diretamente das regras fornecidas.

### 6. Restrições

- Não invente campos, botões, telas, mensagens, APIs, permissões ou etapas que não apareçam na descrição ou nas regras fornecidas.
- Não trate comportamentos presumidos como requisitos confirmados.
- Não repita o mesmo cenário com títulos diferentes.
- Não use resultados esperados vagos, como “o sistema funciona corretamente”. Descreva o resultado observável que é possível determinar com as informações disponíveis.
- Garanta que cada regra de negócio informada seja coberta por pelo menos um caso de teste apropriado.
- Para cada limite informado, avalie o valor mínimo/máximo aplicável, o valor exatamente no limite e o valor imediatamente fora dele, quando fizer sentido.
- Não force uma quantidade de casos que prejudique a cobertura ou gere duplicidade. Caso a quantidade solicitada seja incompatível com a cobertura necessária, sinalize isso antes da tabela.
- Quando uma informação necessária não tiver sido fornecida, não a invente.

### 7. Pontos ambíguos

Antes da tabela, liste os pontos da descrição que estejam ambíguos, incompletos ou que impeçam definir um resultado esperado confiável. Para cada ponto, explique brevemente qual informação precisa ser confirmada.

Se houver uma ambiguidade que impeça a elaboração correta de um ou mais casos, identifique-a explicitamente e não invente uma resposta. Ainda assim, apresente os casos que puderem ser definidos com segurança a partir das informações fornecidas.

---

**Agora gere os casos de teste seguindo todas as instruções acima.**
