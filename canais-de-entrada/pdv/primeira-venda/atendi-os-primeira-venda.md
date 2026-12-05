---
id: produto.atendi-os.primeira-venda
titulo: Venda balcão
title: Venda balcão
descricao: Envie um pedido de balcão pelo PDV no navegador e confira a comanda recebida no Atendi OS.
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
atualizado_em: 2026-12-05
pagina_url: https://os.atendi.com.br/canais-de-entrada/pdv/primeira-venda/atendi-os-primeira-venda
---

Em todos os canais de entrada o pedido começa do mesmo jeito. A equipe ou o cliente escolhe os produtos e os adiciona ao carrinho. A forma de identificar e enviar o pedido varia conforme o canal e o atendimento.

Neste tutorial, você vai usar o Ponto de Venda (PDV) da loja de demonstração para enviar um pedido de balcão com um pão de queijo de 4 reais e conferir se a loja recebeu o pedido.

## Passo a passo

### 1. Entre no PDV

Com a loja de demonstração preparada, abra **Canais de Entrada**, selecione **Ponto de Venda** em **Canais da Equipe** e clique em **Abrir**.

<div align="center" className="flex justify-center">
  <img src="https://atendi.com.br/atendios/canais-de-entrada/pdv/primeira-venda/imagens/01-acesso-ao-pdv.webp" alt="Tela Acesso ao PDV com o usuário de teste Benedito, o campo de senha e o botão Entrar" width="380" />
</div>

Na tela **Acesso ao PDV** da loja de demonstração, use o usuário de teste **Benedito** no primeiro campo. No campo de senha, digite **a** (letra minúscula). Clique em **Entrar** para abrir o catálogo de produtos.

### 2. Encontre o produto

![Catálogo do PDV com categorias, campo de busca, produtos com preços e carrinho vazio](https://atendi.com.br/atendios/canais-de-entrada/pdv/primeira-venda/imagens/02-catalogo-do-pdv.webp)

Os produtos aparecem abaixo das categorias. No campo **Não encontrou? Procure Aqui...**, digite parte do nome do produto. No exemplo, digite **Pa** para encontrar **Pão de Queijo**. Se a sua loja tiver outro catálogo, procure um produto que apareça nele.

### 3. Adicione uma unidade ao carrinho

![Busca por Pa com o botão de adição no cartão do pão de queijo, aviso de quantidade 1 e contador 1 no carrinho](https://atendi.com.br/atendios/canais-de-entrada/pdv/primeira-venda/imagens/03-adicionar-produto.webp)

Clique uma vez no sinal **+** do produto. O aviso no centro mostra o item adicionado, o preço e a quantidade. Confira se o contador do carrinho, no canto inferior direito, passou de **0** para **1**.

### 4. Confira o pedido de balcão

![Interface do PDV com o catálogo à esquerda e o painel Pedido Novo de balcão à direita, com um pão de queijo e o total de 4 reais](https://atendi.com.br/atendios/canais-de-entrada/pdv/primeira-venda/imagens/04-conferir-pedido.webp)

Clique no carrinho para abrir o painel **Pedido Novo**. Confira a indicação **Balcão**, o produto, a quantidade e o **Total**. No exemplo, o total é de 4 reais por um pão de queijo. O campo **Pedido de mesa? Informe o número.** se aplica a pedidos de mesa. Para esta venda de balcão, role o painel até as opções de atendimento.

### 5. Envie o pedido

![Interface completa do PDV com as opções Levar o pedido e Consumir no local ampliadas e o botão Enviar pedido no rodapé do carrinho](https://atendi.com.br/atendios/canais-de-entrada/pdv/primeira-venda/imagens/05-enviar-pedido.webp)

Com o produto no carrinho, basta informar como o cliente vai consumir a compra. Em **Você vai**, escolha **Levar o pedido** ou **Consumir no local**. A identificação do cliente é opcional. Se deixar **Dados do Cliente** em branco, o pedido fica registrado como **consumidor não identificado**.

Clique em **Enviar pedido** no rodapé do carrinho.

### 6. Confira o número do pedido

![Tela inteira do PDV com o número 2003 no cabeçalho do pedido de balcão](https://atendi.com.br/atendios/canais-de-entrada/pdv/primeira-venda/imagens/06-conferir-numero-do-pedido.webp)

Depois do envio, o PDV substitui **Pedido Novo** pelo número da comanda. No exemplo, aparece **Pedido 2003**. Anote esse número para localizar o pedido na fila. Todas as informações do pedido já ficam disponíveis para o fechamento da conta, que será explicado em outro tutorial.

### 7. Localize o pedido em andamento

![Tela de Pedidos em andamento com o pão de queijo na lista e a comanda de balcão 2003 aguardando produção](https://atendi.com.br/atendios/canais-de-entrada/pdv/primeira-venda/imagens/07-localizar-pedido-em-andamento.webp)

Volte à janela do Atendi OS e abra **Pedidos em andamento**. Na faixa inferior, selecione o número que você anotou. Na coluna **Conta**, confira o número da comanda e, em **Produto**, o item enviado.

> **Nota:** Assim que o pedido chega, o Atendi OS o registra nessa tela e o encaminha para as impressoras e para as telas dos setores de produção (KDS), conforme a configuração da loja.

## Resultado esperado

A presença da mesma comanda e do mesmo produto em **Pedidos em andamento** confirma que a loja recebeu o pedido. No exemplo, a comanda de balcão **2003** mostra um pão de queijo por **4 reais**, com o status **aguardando produção**.

> **Nota:** A comanda aparece nessa tela assim que o Atendi OS recebe e registra o pedido. Nesse momento, o sistema também o encaminha para as impressoras e para as telas dos setores de produção (KDS), conforme a configuração da loja.
