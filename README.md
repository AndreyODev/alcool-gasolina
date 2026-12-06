# Álcool ou Gasolina?

Calculadora web que indica se é mais vantajoso abastecer com álcool ou gasolina, feita com HTML, CSS e JavaScript puros.

## Como funciona

O usuário informa o preço do álcool e o da gasolina e clica em "Calcular". A página divide o preço do álcool pelo da gasolina:

- resultado **acima de 0,7**: "É melhor usar gasolina"
- resultado **igual ou abaixo de 0,7**: "É melhor usar álcool"

Se um dos campos estiver vazio, a página exibe um alerta pedindo o preenchimento. Os preços são informados com ponto decimal (por exemplo, `2.20`). A lógica está em `js/script.js` (`calcular()`); uma versão anterior da função permanece comentada no arquivo.

## Estrutura

```text
.
├── index.html
├── css/style.css
└── js/script.js
```

## Como executar

Não há dependências nem etapa de build. Abra `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Tecnologias

HTML5, CSS3 e JavaScript.
