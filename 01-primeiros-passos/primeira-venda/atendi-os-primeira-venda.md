---
id: produto.atendi-os.primeira-venda
titulo: Primeira venda
title: Primeira venda
descricao: Registre uma venda de balcão pelo PDV no navegador, feche a conta e confira o pedido em Pedidos Finalizados.
description: Registre uma venda de balcão pelo PDV no navegador, feche a conta e confira o pedido em Pedidos Finalizados.
tipo: tutorial
solucao: pdv
status: rascunho
publico:
  - lead
  - cliente
  - equipe
  - ia
palavras_chave:
  - fazer a primeira venda
  - vender no balcão pelo navegador
  - adicionar produto ao carrinho do PDV
  - encontrar pedido de balcão
atualizado_em: 2026-12-02
pagina_url: https://os.atendi.com.br/01-primeiros-passos/primeira-venda/atendi-os-primeira-venda
---
# Primeira venda

Depois de instalar o Atendi OS, experimente atender um cliente no balcão. Neste exemplo, você vai vender um pão de queijo por 4 reais pelo Ponto de Venda (PDV) no navegador e conferir onde a venda aparece depois de fechar a conta.

## Antes de começar

Com a loja de demonstração preparada, abra **Canais de Entrada**, selecione **Ponto de Venda** em **Canais da Equipe** e clique em **Abrir**.

## Passo a passo

### 1. Entre no PDV

<div align="center" className="flex justify-center">
  <img src="https://atendi.com.br/atendios/01-primeiros-passos/primeira-venda/imagens/01-acesso-ao-pdv.webp" alt="Tela Acesso ao PDV com o usuário de teste Benedito, o campo de senha e o botão Entrar" width="380" />
</div>

Na tela **Acesso ao PDV** da loja de demonstração, use o usuário de teste **Benedito** no primeiro campo. No campo de senha, digite **a** (letra minúscula). Clique em **Entrar** para abrir o catálogo de produtos.

### 2. Encontre o produto

![Catálogo do PDV com categorias, campo de busca, produtos com preços e carrinho vazio](https://atendi.com.br/atendios/01-primeiros-passos/primeira-venda/imagens/02-catalogo-do-pdv.webp)

Os produtos aparecem abaixo das categorias. No campo **Não encontrou? Procure Aqui...**, digite parte do nome do produto. No exemplo, digite **Pa** para encontrar **Pão de Queijo**. Se a sua loja tiver outro catálogo, procure um produto que apareça nele.

### 3. Adicione uma unidade ao carrinho

![Busca por Pa com o botão de adição no cartão do pão de queijo, aviso de quantidade 1 e contador 1 no carrinho](https://atendi.com.br/atendios/01-primeiros-passos/primeira-venda/imagens/03-adicionar-produto.webp)

Clique uma vez no sinal **+** do produto. O aviso no centro mostra o item adicionado, o preço e a quantidade. Confira se o contador do carrinho, no canto inferior direito, passou de **0** para **1**.

### 4. Confira o pedido de balcão

![Interface do PDV com o catálogo à esquerda e o painel Pedido Novo de balcão à direita, com um pão de queijo e o total de 4 reais](https://atendi.com.br/atendios/01-primeiros-passos/primeira-venda/imagens/04-conferir-pedido.webp)

Clique no carrinho para abrir o painel **Pedido Novo**. Confira a indicação **Balcão**, o produto, a quantidade e o **Total**. No exemplo, o total é de 4 reais por um pão de queijo. O campo **Pedido de mesa? Informe o número.** se aplica a pedidos de mesa. Para esta venda de balcão, siga até **Dados do Cliente**.

### 5. Confira os dados do atendimento

<div align="center" className="flex justify-center">
  <img src="https://atendi.com.br/atendios/01-primeiros-passos/primeira-venda/imagens/05-dados-e-retirada.webp" alt="Dados do Cliente e opções de retirada, entrega e consumo no painel do pedido de balcão" width="380" />
</div>

Role o painel até **Dados do Cliente**. Para fazer a venda de balcão como **consumidor não identificado**, deixe os campos do cliente em branco. Se quiser identificar o cliente, preencha os dados dele nessa seção.

Para seguir o exemplo, mantenha **Retirar no local** e confira a mensagem **Você vai retirar no local**. Em **Você vai**, escolha **Levar o pedido** se o cliente for levar a compra ou **Consumir no local** se for comer na loja.

### 6. Envie o pedido

<div align="center" className="flex justify-center">
  <img src="https://atendi.com.br/atendios/01-primeiros-passos/primeira-venda/imagens/06-enviar-pedido.webp" alt="Campo Como vai pagar o pedido? com Crédito Elo e botão Enviar pedido" width="380" />
</div>

Em **Como vai pagar o pedido?**, confira a forma de pagamento. Na tela de exemplo aparece **Entrega | Crédito Elo**. Use a lupa ao lado do campo para escolher a forma usada na venda. Clique em **Enviar pedido**. No alto do painel, **Pedido Novo** passa a exibir o número do pedido.

### 7. Feche a conta

<div align="center" className="flex justify-center">
  <img src="https://atendi.com.br/atendios/01-primeiros-passos/primeira-venda/imagens/07-fechar-conta.webp" alt="Pedido 2003 com campo de forma de pagamento, valor a pagar de 4,00, uma parcela e botão Fechar conta" width="380" />
</div>

Anote o número ao lado de **Pedido**. No exemplo, é **2003**. Se o campo **Como vai pagar o pedido?** estiver vazio, selecione a forma de pagamento. Confira o **Valor a pagar**, o **Desconto** e o número de **Parcelas**. Neste exemplo, o cliente paga 4 reais em uma parcela, sem desconto. Clique em **Fechar conta**.

### 8. Confira o pedido em Pedidos Finalizados

![Janela do Atendi OS em Pedidos em andamento, com a comanda de balcão 2003 na faixa inferior e o pão de queijo na lista](https://atendi.com.br/atendios/01-primeiros-passos/primeira-venda/imagens/08-pedidos-em-andamento.webp)

A imagem mostra a situação antes do fechamento. A comanda **2003** ainda aparece em **Pedidos em andamento**, com o status **aguardando produção** e a indicação **Pago: não**. Depois de fechar a conta no PDV, volte à janela do Atendi OS e clique em **Pedidos Finalizados**, na parte superior. Procure pelo número do seu pedido.

## Resultado esperado

Ao fechar a conta, o Atendi OS move o pedido para **Pedidos Finalizados** e registra a venda no **caixa do operador que fechou a conta**.

## Conteúdos relacionados

- [Download e instalação](https://os.atendi.com.br/01-primeiros-passos/download-e-instalacao/atendi-os-download-e-instalacao)
- [Central de pedidos](https://os.atendi.com.br/03-gestao-de-pedidos/central-de-pedidos/central-pedidos-visao-geral)
