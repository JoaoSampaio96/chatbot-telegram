# 🤖 Chatbot Telegram - Temperatura

## 📌 Descrição

Este projeto implementa um chatbot no Telegram utilizando n8n que retorna a temperatura atual de cidades, consumindo a API da OpenWeather.

O usuário envia o nome de uma cidade (ex: Rio de Janeiro) e o bot responde com a temperatura atual de forma simples e amigável.

---

## ⚙️ Pré-requisitos

- Conta no Telegram
- Conta na OpenWeather
- n8n em execução (local ou cloud)

---

## 🔑 Configuração

### 🌤️ OpenWeather

1. Crie uma conta em: https://openweathermap.org/
2. Gere uma API Key
3. Configure a variável de ambiente:

OPENWEATHER_API_KEY=SUA_CHAVE_AQUI

---

### 🤖 Telegram Bot

1. Acesse o Telegram
2. Procure por @BotFather
3. Execute o comando /newbot
4. Copie o token gerado
5. Configure no n8n em "Telegram Credentials"

---

## 📥 Importação do Workflow

1. Abra o n8n
2. Clique em Import
3. Selecione o arquivo workflow-chatbot-telegram.json

---

## ▶️ Como usar

Envie uma mensagem para o bot no formato:

Cidade,UF

Exemplo:
Rio de Janeiro,RJ

---

## ✅ Resposta esperada

🌤️ A temperatura em Rio de Janeiro é de 25°C.

---

## ❌ Tratamento de erro

❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).

---

## 📁 Estrutura do projeto

- workflow-chatbot-telegram.json → Workflow do n8n
- README.md → Documentação do projeto

---

## 🧪 Testes realizados

Testado com:
- São Paulo
- Rio de Janeiro
- Curitiba
- Ceará
