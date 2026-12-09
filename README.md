# E-comerce — Loja Evora

Loja fictícia de moda feminina **Evora**, projeto de estudo de Alberto Silva Magalhães.
É uma página única (`index.html`) com todas as fotos embutidas no próprio arquivo,
então ela funciona sozinha — basta abrir o arquivo ou servir a pasta.

## Como rodar

Abra o arquivo `index.html` no navegador, ou sirva a pasta com um servidor local:

```bash
python3 -m http.server
```

Depois acesse `http://localhost:8000/`.

## O que tem na loja

- **34 produtos** em 4 categorias: Roupas (15), Calçados (7), Bolsas (6) e Acessórios (6),
  com preços de R$ 59,90 a R$ 299,90, avaliação, parcelamento em até 3x e descrição própria.
- **Busca, filtros** (categoria e faixa de preço) e **ordenação** (relevância, mais vendidos,
  melhor avaliação, menor e maior preço).
- **Detalhes do produto** com galeria de fotos, tamanho e quantidade.
- **Carrinho** com frete grátis acima de R$ 199,00 (senão R$ 19,90), **favoritos** e
  **comparação** de até 3 produtos.
- **Checkout de demonstração** (Pix, cartão ou boleto) que termina em um código de pedido
  `EV-xxxxx`.
- **Login e conta de demonstração** (só no navegador, sem servidor).

## Aviso

Projeto fictício, feito para treinar e testar conhecimentos. Nada aqui é uma loja real:
os produtos, preços, avaliações e pedidos são de demonstração e nada é cobrado nem enviado.

## Estrutura

- `index.html` — a loja completa (página única, com imagens embutidas).
- `ecommerce website/` — pasta do site antigo; hoje contém apenas páginas de
  redirecionamento para o novo `index.html`, para links antigos não quebrarem.
  Os arquivos antigos de CSS, JS e imagens dessa pasta ficaram órfãos e não são
  mais usados pela loja.
