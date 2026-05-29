# Pokemon Explorer

Projeto academico de Web Development Front-End desenvolvido com HTML, CSS e JavaScript puro.

## Tema

O site consome a PokeAPI para exibir cards dinamicos de Pokemons.

## Tecnologias usadas

- HTML
- CSS
- JavaScript
- Fetch API
- DOM manipulation

## API utilizada

Endpoint principal:

```text
https://pokeapi.co/api/v2/pokemon?limit=30
```

A API e gratuita, publica e nao exige token de acesso.

## Como executar

Abra o arquivo `index.html` no navegador.

Para demonstrar tecnicamente no video, abra o DevTools do navegador e veja:

- Aba Network/Rede: requisicoes para `pokeapi.co/api/v2/pokemon`
- Aba Console: possiveis logs ou erros
- Arquivo `js/app.js`: uso de `fetch`, `then`, `createElement` e `appendChild`

## Requisitos atendidos

- Interface criada com HTML e CSS puro
- Consumo de API via JavaScript usando `fetch`
- Cards criados dinamicamente pelo JavaScript
- Cards com nome, imagem, tipo e atributos adicionais
- Layout responsivo
