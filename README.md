# E-commerce — Loja Evora

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)
[![Ao vivo](https://img.shields.io/badge/Ao%20vivo-Ver%20a%20loja-16a34a?style=for-the-badge)](https://e-comerce-16s3vxm70-alberto-develope.vercel.app/)

Loja fictícia de moda feminina **Evora**, projeto de estudo de Alberto Silva Magalhães. É uma página única (`index.html`) com todas as fotos embutidas no próprio arquivo, então ela funciona sozinha — basta abrir o arquivo ou servir a pasta.

🌐 **Ver a loja ao vivo:** https://e-comerce-16s3vxm70-alberto-develope.vercel.app/

## O que tem na loja

- **34 produtos** em 4 categorias: Roupas (15), Calçados (7), Bolsas (6) e Acessórios (6), com preços de R$ 59,90 a R$ 299,90, avaliação, parcelamento em até 3x e descrição própria.
- **Busca, filtros** (categoria e faixa de preço) e **ordenação** (relevância, mais vendidos, melhor avaliação, menor e maior preço).
- **Detalhes do produto** com galeria de fotos, tamanho e quantidade.
- **Carrinho** com frete grátis acima de R$ 199,00 (senão R$ 19,90), **favoritos** e **comparação** de até 3 produtos.
- **Checkout de demonstração** (Pix, cartão ou boleto) que termina em um código de pedido `EV-xxxxx`.
- **Login e conta de demonstração** (só no navegador, sem servidor).

## Aviso

Projeto fictício, feito para treinar e testar conhecimentos. Nada aqui é uma loja real: os produtos, preços, avaliações e pedidos são de demonstração e nada é cobrado nem enviado.

## Tecnologias

- HTML, CSS e JavaScript puros — sem build e sem dependências de servidor
- Página única com imagens embutidas (data URL) e estado salvo no navegador (`localStorage`)

## Como rodar

Abra o arquivo `index.html` no navegador, ou sirva a pasta com um servidor local:

```bash
python3 -m http.server
```

Depois acesse `http://localhost:8000/`.

## Estrutura

- `index.html` — a loja completa (página única, com imagens embutidas).
- `ecommerce website/` — pasta do site antigo; hoje contém apenas páginas de redirecionamento para o novo `index.html`, para links antigos não quebrarem. Os arquivos antigos de CSS, JS e imagens dessa pasta ficaram órfãos e não são mais usados pela loja.

## Autor

**Alberto Silva Magalhães** — Desenvolvedor Front-end

- Portfólio: https://portfolio-nine-pi-waynj794ce.vercel.app/
- GitHub: https://github.com/Alberto2122
- LinkedIn: https://www.linkedin.com/in/alberto-magalhães-699870262
