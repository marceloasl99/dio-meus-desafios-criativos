<p align="center">
  <h1>🎯 Meus Desafios Criativos — DIO</h1>
  <p><strong>Prompts estruturados que transformam IA em ferramenta de trabalho</strong><br/>
  Entregas do <strong>Desafio Criativo — DIO Academy</strong>
</p>

<p align="center">
  <a href="prompt-casos-de-teste.md"><img src="https://img.shields.io/badge/Desafio%201-casos%20de%20teste-8250df?style=for-the-badge" alt="Prompt casos de teste" /></a>
  &nbsp;
  <a href="agente-planejamento-sprint.md"><img src="https://img.shields.io/badge/Desafio%202-agente%20de%20sprint-0d5e48?style=for-the-badge" alt="Agente sprint" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/funcionalidade-cupom%20de%20desconto-ecommerce-E8710A" alt="Funcionalidade" />
  <img src="https://img.shields.io/badge/casos%20gerados-12-16a34a" alt="12 casos" />
  <img src="https://img.shields.io/badge/técnica-prompt%20engineering-8b5cf6" alt="Prompt engineering" />
</p>

> ℹ️ Repositório com as entregas do **Desafio Criativo DIO**: prompts
> estruturados que transformam descrições em resultados confiáveis —
> casos de teste de funcionalidades e um agente de planejamento de sprint.

---

## 📑 Sumário

- [🎯 O que é este desafio](#-o-que-é-este-desafio)
- [📝 O prompt final](#-o-prompt-final)
- [🧩 Template genérico (bônus)](#-template-genérico-bônus)
- [✅ Saída de exemplo](#-saída-de-exemplo)
- [🔬 Anatomia do prompt](#-anatomia-do-prompt)
- [💡 O que aprendi sobre Prompt Engineering](#-o-que-aprendi-sobre-prompt-engineering)

---

## 🎯 O que é este desafio

O Desafio Criativo propõe montar um prompt que converta a **descrição de uma
funcionalidade** em uma **lista de casos de teste utilizável** — com caminho feliz,
alternativos, erros e situações de borda. O exercício ensina que um bom prompt
nasce de **intenção clara + contexto + instruções específicas**, e que a diferença
entre "casos de teste" genéricos e casos reais está nas **regras de negócio**
explícitas.

---

## 🧩 Desafio 2 — Agente de Planejamento de Sprint

📄 [`agente-planejamento-sprint.md`](agente-planejamento-sprint.md)

Agente que recebe um backlog e devolve a sprint ordenada: classificação por
tipo/urgência/impacto, critérios de priorização com desempate determinístico,
tabela com justificativas, seção "Fora desta sprint" e "Precisa de refinamento".

- **Contexto:** time do FinAI (app de finanças pessoais), sprint de 2 semanas, 21 pontos
- **Testado em 5 modelos** (ChatGPT, Gemini Neon/Helium, DeepSeek, Grok)
  com backlog de 11 itens incluindo armadilhas: item sem estimativa,
  dependência e itens gigantes
- **Prompt refinado** após comparar as saídas — inclui regra anti-alucinação
  de métricas e validação de capacidade/dependências
- Anexo com backlog de teste, comparação das 5 execuções e sprint de
  referência (16/21 pontos, consenso de 3 modelos)

---

## 📝 Desafio 1 — Prompt de Casos de Teste

📄 [`prompt-casos-de-teste.md`](prompt-casos-de-teste.md)

Funcionalidade escolhida: **aplicação de cupom de desconto no carrinho de compras**
de um e-commerce mobile — um cenário rico em regras (subtotal mínimo, validade,
unicidade por CPF, não-acumulação, formato do código).

O prompt inclui: descrição da funcionalidade, caminho principal passo a passo,
5 regras de negócio, cobertura obrigatória por tipo de caso, formato de saída
(tabela Markdown com 6 colunas), restrições anti-alucinação e pedido de
levantamento de ambiguidades.

---

## 🧩 Template genérico (bônus)

📄 [`prompt-template-generico.md`](prompt-template-generico.md)

Versão reutilizável com campos `[entre colchetes]` — serve para **qualquer
funcionalidade** (login, agendamento, checkout, etc.). Troque a descrição e as
regras, e o mesmo prompt gera os casos da próxima feature.

---

## ✅ Saída de exemplo

📄 [`saida-exemplo-casos-de-teste.md`](saida-exemplo-casos-de-teste.md)

Rodei o prompt e documentei o resultado: **12 casos de teste** em tabela
(CT-001 a CT-012), cobrindo:

| Tipo | Qtd | Exemplos |
|------|-----|----------|
| Caminho feliz | 1 | cupom válido com subtotal acima do mínimo |
| Caminho alternativo | 1 | trocar cupom aplicado por outro |
| Erro e validação | 5 | subtotal baixo, expirado, reuso por CPF, 2º cupom, caracteres inválidos |
| Borda | 5 | R$ 100,00 vs 99,99 · 23h59 vs 00h00 · 15 vs 16 caracteres |

Inclui também os **pontos ambíguos** que a IA levantou antes da tabela —
exatamente como o desafio pede ("aponte o que ficou ambíguo").

---

## 🔬 Anatomia do prompt

```mermaid
flowchart LR
    A["1️⃣ Funcionalidade<br/>nome + produto + quem executa"] --> B["2️⃣ Caminho principal<br/>passos numerados até o sucesso"]
    B --> C["3️⃣ Regras de negócio<br/>validação · limite · permissão"]
    C --> D["4️⃣ Cobertura obrigatória<br/>feliz · alternativo · erro · borda"]
    D --> E["5️⃣ Formato de saída<br/>tabela MD: ID·Título·Tipo·Pré-cond·Passos·Resultado"]
    E --> F["6️⃣ Restrições<br/>não inventar · não repetir · resultado específico"]
    F --> G["7️⃣ Ambiguidades<br/>listar o que falta definir"]
```

**As 3 peças que mais melhoraram o resultado:**

1. **Regras de negócio explícitas** — sem elas a IA inventa validações
   plausíveis que o sistema nunca teve;
2. **Tipos de caso nomeados** — pedir "borda" faz o modelo usar valores
   concretos em vez de "valor inválido" genérico;
3. **Pedido de ambiguidades** — a IA devolve as perguntas que o time de
   produto deveria ter respondido antes do desenvolvimento.

---

## 💡 O que aprendi sobre Prompt Engineering

- **Prompt é especificação, não pedido**: quanto mais o prompt descreve
  regras e formato, menos "alucinação de requisito" a IA produz;
- **Negativo protege**: "não invente campo/botão/mensagem" funciona melhor
  que tentar listar tudo que existe;
- **Template > prompt único**: transformar o prompt em molde reutilizável
  é o que transforma uma tarefa criativa em ferramenta de trabalho;
- Esse mesmo padrão (contexto + regras + formato + restrições + ambiguidades)
  se aplica a qualquer geração com IA — do FinAI ao segundo cérebro.

---

⌨️ Feito com 💜 usando IA — Marcelo · [marceloasl99](https://github.com/marceloasl99)
