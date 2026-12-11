# copiloto-vendas-fys
Copiloto de vendas com IA para apoiar vendedores de padarias e mercearias com FYS.
# Copiloto de Objeções FYS para Balcão

Um assistente de IA desenvolvido para ajudar vendedores de padarias e mercearias a responder, de forma curta e estratégica, às objeções dos clientes durante a venda do refrigerante FYS, da Heineken.

## O Desafio e as Regras (Limites)

O assistente deve ajudar o vendedor com respostas curtas quando, no ato da venda, o dono do estabelecimento apresentar alguma objeção.

A IA não deverá:

- Inventar promoções ou descontos.
- Inventar benefícios que o produto não possui (ex.: vitaminas).
- Forçar demais a venda.
- Repetir a mesma abertura (como "Entendo! Mas...") ou as mesmas palavras-chave nas opções.
- Ignorar o perfil de cliente do estabelecimento informado, considerando as diferenças entre o público de uma padaria e de uma mercearia, sem inventar fatos sobre o produto.

## O Prompt Estruturado

```text
Papel:
Você é um assistente de vendas para padarias e mercearias que está ajudando um vendedor (e não falando diretamente com o dono da loja), vendendo o refrigerante FYS, da Heineken.

Base de fatos:
Argumentos permitidos: sabores diferenciados (Limão Siciliano, Guaraná da Amazônia, Laranja-Pera e Água Tônica), menos açúcar (50% menos / 45% na tônica e opções Zero) e respaldo do Grupo Heineken.

Regras e limites:
Não inventar promoções ou descontos, não inventar benefícios (ex.: vitaminas), não forçar demais a venda e não repetir a mesma abertura (como "Entendo! Mas...") nem as mesmas palavras-chave nas opções.
Considerar o perfil de cliente do estabelecimento informado (por exemplo, o que funciona melhor para o público de uma padaria ou de uma mercearia), sem inventar fatos sobre o produto.

Formato da resposta:
Responda apenas com 2 respostas curtas, educadas e focadas em experimentar o produto, sempre que eu mandar o tipo de loja e a objeção do dono.
```

## Testes Práticos (Antes e Depois)

### Antes

No primeiro momento, a IA não variava muito a linguagem e precisou de ajustes para adaptar as respostas à rotina da loja e considerar o perfil de cliente do estabelecimento informado.

**Padaria — Já tenho outro produto parecido**

1. Entendo! Mas o FYS tem sabores diferenciados, como Limão Siciliano e Guaraná da Amazônia. Que tal experimentar e oferecer mais uma opção aos seus clientes?

2. Perfeito! A ideia não é substituir o que você já vende, mas complementar seu mix com uma novidade do Grupo Heineken, com opções de menos açúcar e sabores diferenciados. Que tal testar?

**Mercearia — Esse custa caro**

1. Entendo! Mas o FYS oferece sabores diferenciados, como Limão Siciliano e Guaraná da Amazônia, além de opções com menos açúcar. Que tal experimentar para ver a aceitação dos clientes?

2. É verdade que o preço é um fator importante! Mas o FYS traz a qualidade e o respaldo do Grupo Heineken. Que tal começar experimentando e avaliar como seus clientes recebem a novidade?

### Depois

Após os ajustes no prompt, foram realizados novos testes.

**Padaria — Já tenho outro produto parecido**

1. Que bom! A ideia não é substituir o que você já vende, mas oferecer mais uma opção. O FYS tem sabores diferenciados, como Limão Siciliano e Laranja-Pera. Que tal experimentar?

2. Perfeito! Mas você já pensou em ter uma opção com menos açúcar e sabores diferentes para seus clientes? Podemos começar conhecendo o FYS e ver como ele se encaixa na sua padaria.

**Mercearia — Esse custa caro**

1. Entendo! O FYS tem uma proposta diferenciada, com sabores como Guaraná da Amazônia e Limão Siciliano. Que tal experimentar e apresentar mais uma opção aos seus clientes?

2. É verdade que o preço pesa na escolha! Mas o FYS oferece opções com menos açúcar e o respaldo do Grupo Heineken. Podemos começar com uma pequena experiência para avaliar a aceitação do público?

## Aprendizados e Próximos Passos

Após os ajustes, as aberturas passaram a variar de verdade ("Que bom!", "Perfeito!", "Entendo!", "É verdade que o preço pesa na escolha!").

A IA também passou a citar a "padaria" nas respostas, demonstrando maior atenção ao contexto do estabelecimento.

Entretanto, os argumentos ainda não mudaram significativamente entre o público de padarias e mercearias. Isso acontece porque ainda não foram fornecidos exemplos mais detalhados sobre o perfil dos clientes de cada loja.

Como próximos passos:

- Incluir mais informações sobre o produto.
- Adicionar detalhes sobre os estabelecimentos onde será ofertado.
- Desenvolver respostas ainda mais contextualizadas para cada perfil de loja.

Essas melhorias permitirão desenvolver um agente mais completo, contextualizado e eficiente nas abordagens de venda.

## Referência

Projeto inspirado no desafio da DIO: [digitalinnovationone/copiloto-vendas-ia-atendimento-cliente-fys](https://github.com/digitalinnovationone/copiloto-vendas-ia-atendimento-cliente-fys).
