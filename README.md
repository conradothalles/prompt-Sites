# Ordanoc DEV | Gerador de páginas com IA

Descreva um negócio em linguagem natural para gerar uma página HTML. A interface exibe o código retornado pelo modelo e uma prévia da página no navegador.

**JavaScript · Node.js · Express · API da Groq · HTML · CSS**

## Exemplo de uso

Digite a descrição abaixo e clique em **Gerar**.

> Crie uma página para uma cafeteria de bairro com um cardápio de três bebidas, horário de funcionamento e um botão para consultar o endereço.

## Da descrição à prévia

1. O [cliente](scripts.js) envia a descrição para `POST /api/gerar`.
2. O [servidor Express](server.js) monta a solicitação e consulta a Groq com a chave configurada no ambiente.
3. O cliente apresenta a resposta como texto, remove delimitadores Markdown da versão destinada à prévia e carrega o HTML pelo atributo `srcdoc` do iframe.

Se a API falhar ou devolver uma resposta inesperada, a interface exibe uma mensagem na área de código.

## Como executar

Use Node.js 22 e npm. Você também precisa de uma chave da [Groq](https://console.groq.com/keys).

```bash
git clone https://github.com/conradothalles/prompt-Sites.git
cd prompt-Sites
npm ci
cp .env.example .env
```

Preencha `GROQ_API_KEY` no arquivo `.env` e mantenha a chave fora do controle de versão. Rode `npm start` e abra [localhost na porta 3000](http://localhost:3000).

A geração depende da API externa. Use descrições fictícias, pois o servidor envia o texto à Groq. A prévia carrega HTML gerado em um iframe sem isolamento por `sandbox`. Use o projeto em ambiente de teste.

---

[Thalles](https://github.com/conradothalles) · [LinkedIn](https://www.linkedin.com/in/thallesconradopaesleme/)
