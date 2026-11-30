# Previsão do Tempo

Página web simples que mostra o clima atual de uma cidade. Você digita o nome da cidade e ela exibe temperatura, descrição, umidade e vento, usando a API do [OpenWeatherMap](https://openweathermap.org/api).

## Tecnologias

HTML, CSS e JavaScript puro (Fetch API), sem frameworks.

## Como rodar

Abra o `index.html` no navegador. Para publicar, o projeto usa GitHub Pages por meio dos workflows em `.github/workflows`.

## Chave da API

O `script.js` precisa de uma chave do OpenWeatherMap (plano gratuito) na variável `API_KEY`. Gere a sua em https://home.openweathermap.org/api_keys e **não publique a chave real em repositório público**.

## Estrutura

- `index.html`: página e campos de busca
- `script.js`: chamada à API e exibição do resultado
- `style.css`: estilo
