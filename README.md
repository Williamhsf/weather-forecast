# 🌦️ Weather Forecast

Aplicação web de previsão do tempo que permite buscar cidades e visualizar informações climáticas como temperatura, clima, umidade e velocidade do vento em tempo real utilizando a API do OpenWeatherMap.

---

## 📸 Preview

![Versão Desktop](src/images/weather-forecast_preview.png)

---

## 🚀 Funcionalidades

- 🔍 Busca de clima por cidade
- 🌡️ Temperatura atual em °C
- ☀️ Descrição do clima (ex: ensolarado, nublado)
- 🔺 Temperatura máxima
- 🔻 Temperatura mínima
- 💧 Umidade do ar
- 🌬️ Velocidade do vento
- ⚠️ Tratamento de erros ("cidade não encontrada")

---

## 🛠️ Tecnologias utilizadas

- HTML5
- CSS3
- Font Awesome (ícones)
- Google Fonts (Poppins)
- JavaScript (Vanilla JS)
- API: OpenWeatherMap

---

## 🌐 API utilizada

Este projeto consome dados da API:

👉 https://api.openweathermap.org/data/2.5/weather

### Parâmetros utilizados:

- nome da cidade
- chave da API
- temperatura em Celsius
- descrição em português

---

## 📁 Estrutura do projeto

```
📁 src
├── 📁 css
├── 📁 images
├── 📁 js
📄 index.html
```

---

## 🎨 Layout

- Design responsivo
- Background com gradiente
- Componentes com bordas arredondadas
- Uso de ícones para facilitar a leitura das informações

---

## ⚙️ Como executar o projeto

1. Clone o repositório: <br/>
   git clone https://github.com/seu-usuario/weather-forecast.git

2. Acesse a pasta do projeto: <br/>
   cd weather-forecast

3. Abra o arquivo <strong>index.html</strong> no navegador

---

### 🧠 Como funciona

- O usuário digita o nome de uma cidade
- O formulário dispara um evento submit
- O JavaScript faz uma requisição fetch para a API
- Os dados retornados são tratados e exibidos dinamicamente no DOM
- Caso a cidade não seja encontrada, uma mensagem de erro é exibida

---

### ⚠️ Observação importante

A chave da API está exposta no código para fins de estudo.

---

## 📌 Status do projeto

- ✅ Versão inicial concluída
- 🚀 Melhorias em andamento

#### 💡 Melhorias futuras

- 📍 Geolocalização automática
- 🌙 Modo escuro
- 📊 Previsão para próximos dias

---

## 💡 Objetivo

Este projeto foi desenvolvido com foco em prática de:

- Manipulação de DOM
- Consumo de API
- Criação de interfaces modernas

---

## 📚 Referência de aprendizado

Projeto desenvolvido com base em um tutorial da YouTube <br/>
Créditos: [ Larissa Kich](https://www.youtube.com/watch?v=t_GdX1iLYQE)
