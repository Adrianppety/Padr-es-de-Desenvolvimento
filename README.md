# O computador do Gabriel — Builder

Trabalho de Engenharia de Software II | Categoria criacional

## História

1. **Personagem e cenário:** Gabriel abre uma loja de informática e vende computadores básicos.
2. **Problema:** chegam clientes gamers, editores de vídeo e trabalhadores, cada um com necessidades diferentes.
3. **Tentativa ingênua:** Gabriel cria uma ficha fixa para cada combinação. Novas peças multiplicam as fichas e provocam erros.
4. **Virada:** ele cria um protocolo comum de montagem por etapas. Montadores especializados em computadores básicos e gamers implementam essas etapas de maneiras diferentes. Uma receita reutilizável determina a sequência; pedidos personalizados podem escolher etapas diretamente. Ao final, o montador entrega o computador completo, após validar as peças.
5. **Revelação:** essa organização representa o Builder, que separa a construção gradual do produto de sua representação.
6. **Moral:** em software, o padrão ajuda a criar objetos com muitas configurações, mas pode ser excessivo para objetos simples.


## Sem e com o padrão

Sem Builder, a criação depende de fichas fixas ou de uma operação com muitos parâmetros. Com Builder, as etapas são encapsuladas em montadores, permitindo reutilizar sequências e variar a configuração sem modificar o processo que as coordena.

## Pontos fortes

- Construção gradual e organizada.
- Reutilização de sequências de construção.
- Separação entre montagem e representação do produto.

## Pontos fracos

- Mais classes e abstrações.
- Complexidade desnecessária para objetos simples.
- Necessidade de validar etapas obrigatórias e combinações inválidas.

## Referências 
- Refactoring Guru: https://refactoring.guru/pt-br/design-patterns/builder
