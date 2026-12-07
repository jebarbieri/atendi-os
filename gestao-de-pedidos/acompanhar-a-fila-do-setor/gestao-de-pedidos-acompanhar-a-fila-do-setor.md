---
id: produto.gestao-de-pedidos.acompanhar-a-fila-do-setor
titulo: Acompanhar a fila do setor
title: Acompanhar a fila do setor
descricao: Consulte quais itens aguardam preparo ou separação no seu setor e confira a quantidade de cada produto no resumo da fila.
tipo: tutorial
solucao: gestao-de-pedidos
status: rascunho
publico:
  - cliente
  - equipe
  - ia
palavras_chave:
  - o que meu setor precisa preparar
  - filtrar pedidos por setor
  - quantas unidades separar
  - comanda não aparece na fila
atualizado_em: 2026-12-07
pagina_url: https://os.atendi.com.br/gestao-de-pedidos/acompanhar-a-fila-do-setor/gestao-de-pedidos-acompanhar-a-fila-do-setor
video_url: https://atendi.com.br/atendios/gestao-de-pedidos/acompanhar-a-fila-do-setor/videos/acompanhar-a-fila-do-setor.mp4
---

O que meu setor precisa preparar agora? No Atendi Web, use **Gestão de pedidos** para localizar as comandas, selecionar seu setor e conferir as quantidades. No Kanban, comece pela coluna **Aguardando produção** e confira os detalhes do item para verificar sua situação.

## Passo a passo

### 1. Reconheça os pedidos na fila geral

No Atendi OS, abra **Pedidos em andamento** e localize a comanda na coluna **Conta**. Na demonstração, as comandas são **4**, **4009** e **4010**.

![Pedidos em andamento no Atendi OS com as comandas 4, 4009 e 4010 e quatro linhas aguardando produção](https://atendi.com.br/atendios/gestao-de-pedidos/acompanhar-a-fila-do-setor/imagens/00-pedidos-em-andamento.webp)

A comanda **4** tem uma linha de refrigerante e outra de salgado. A **4009** mostra dois refrigerantes em uma linha, e a **4010** mostra um salgado aguardando produção. Use esses números para encontrar os cartões no painel da equipe.

No menu à esquerda do PDV, clique em **Gestão de pedidos**, o ícone de recibo.

<div align="center" className="flex justify-center">
  <img src="https://atendi.com.br/atendios/gestao-de-pedidos/acompanhar-a-fila-do-setor/imagens/01-abrir-gestao-de-pedidos.webp" alt="Ícone de recibo no menu lateral do Atendi Web com a indicação Gestão de pedidos" width="480" />
</div>

Abra a engrenagem no canto inferior direito. Para acompanhar este exemplo, escolha **Kanban**, deixe **Setores** sem seleção e clique no disquete **Salvar filtros**. Feche o painel de filtros pelo **×** para ver as colunas.

![Fila geral com as comandas 4 e 4009 em Aguardando produção e a 4010 em Produzindo](https://atendi.com.br/atendios/gestao-de-pedidos/acompanhar-a-fila-do-setor/imagens/02-fila-geral.webp)

Na demonstração, a **4** é da **Mesa** e a **4009** é da **Loja Online**. As duas estão em **Aguardando produção**. A **4010**, do **Qr Code Balcão**, aparece em **Produzindo**. Clique no número **4010** e veja **Itens do lote**.

<div align="center" className="flex justify-center">
  <img src="https://atendi.com.br/atendios/gestao-de-pedidos/acompanhar-a-fila-do-setor/imagens/03-itens-da-retirada.webp" alt="Itens do lote da comanda 4010 na fila geral, com um Refrigerante 350ml e um Salgado Assado" width="475" />
</div>

O cliente pediu **1 Refrigerante 350ml** e **1 Salgado Assado** juntos. Guarde esses dois itens para comparar o cartão depois do filtro. Feche os detalhes pelo **×**.

### 2. Aplique o filtro do seu setor

Abra a engrenagem outra vez. Em **Setores**, clique na área que você assumiu. No exemplo, selecione **Bebidas**. Se o resumo estiver oculto, ative **Resumo**, identificado pelo ícone de olho. Mantenha o período e os demais filtros como estavam.

<div align="center" className="flex justify-center">
  <img src="https://atendi.com.br/atendios/gestao-de-pedidos/acompanhar-a-fila-do-setor/imagens/04-selecionar-bebidas.webp" alt="Painel de filtros com Bebidas selecionado, controles Resumo e Kanban e botão de disquete no rodapé" width="395" />
</div>

Clique em **Salvar filtros**, o disquete no canto inferior direito do painel. Role até o rodapé se precisar. Feche os filtros pelo **×** e compare os cartões.

![Kanban de Bebidas com a comanda 4010 em Pronto, resumo de um refrigerante e zero pedidos em Aguardando produção](https://atendi.com.br/atendios/gestao-de-pedidos/acompanhar-a-fila-do-setor/imagens/05-fila-de-bebidas.webp)

Em **Bebidas**, só aparece a **4010**, agora na coluna **Pronto**. Abra o número novamente. Nesta demonstração, os detalhes da linha registravam o refrigerante como **entregue**. A posição do cartão e a situação da linha precisam ser consideradas juntas.

<div align="center" className="flex justify-center">
  <img src="https://atendi.com.br/atendios/gestao-de-pedidos/acompanhar-a-fila-do-setor/imagens/06-item-visivel-em-bebidas.webp" alt="Detalhe filtrado da 4010 com apenas uma linha de Refrigerante 350ml, quantidade um, e Pronto destacado no rodapé" width="475" />
</div>

Em **Itens do lote** ficou **1 Refrigerante 350ml**. O salgado continua na comanda e volta a aparecer na fila geral. A troca de filtro mudou os itens usados para exibir o cartão. A equipe fez essa consulta sem acionar os controles de preparo.

### 3. Leia a quantidade junto com a etapa

No alto da fila filtrada, o **Resumo** mostra **Refrigerante 350ml**, **Bebidas · 1 pedido · 1 item** e o número **1**. Confira a conta na 4010. Há uma comanda, uma linha de refrigerante e uma unidade nessa linha. Como **Aguardando produção** está vazia e a linha aparece como entregue nos detalhes, não há refrigerante aguardando preparo nesse recorte. Confira também a fila geral para identificar itens que chegaram sem setor.

### 4. Volte à fila geral e encontre a entrega

Abra a engrenagem, clique em **Bebidas** para desmarcar a seleção e use **Salvar filtros**. Feche o painel. Os números **4**, **4009** e **4010** voltam a aparecer. Confira como o mesmo produto está distribuído no resumo geral.

![Resumo geral com um refrigerante em Bebidas, três refrigerantes em Sem setor e dois salgados em Sem setor](https://atendi.com.br/atendios/gestao-de-pedidos/acompanhar-a-fila-do-setor/imagens/07-resumo-geral.webp)

A entrada **Refrigerante 350ml · Sem setor** soma **3 unidades em 2 pedidos e 2 linhas**. A mesa **4** tem uma linha de **1** e a entrega **4009** tem uma linha de **2**. O refrigerante da **4010** aparece em outra entrada, **Bebidas**, com **1 unidade**.

<div align="center" className="flex justify-center">
  <img src="https://atendi.com.br/atendios/gestao-de-pedidos/acompanhar-a-fila-do-setor/imagens/08-reencontrar-entrega.webp" alt="Detalhes da entrega 4009 com uma linha de duas unidades de Refrigerante 350ml e etapa Aguardando" width="475" />
</div>

Clique em **4009** e confira **2× Refrigerante 350ml** em **Itens do lote**. Essa linha explica as duas unidades da entrega e permite localizar o pedido que saiu da tela ao selecionar Bebidas.

## Problemas comuns

### A comanda aparece no Atendi OS, mas não aparece na fila do meu setor

Anote o número em **Pedidos em andamento**. No KDS, desmarque o setor, salve e procure esse número na fila geral. Abra a comanda e compare as quantidades com as entradas do **Resumo**. No exemplo, os dois refrigerantes da **4009** estão em **Sem setor**. Por isso, a entrega aparece na fila geral e fica fora de **Bebidas**, mesmo tendo o mesmo produto da 4010.

Confira também a visualização. Na demonstração, **Grade** mostrou a fila de Bebidas vazia. Em **Kanban**, o refrigerante da 4010 apareceu em **Pronto**. Para configurar as áreas de trabalho da loja, consulte [Comece a usar](https://os.atendi.com.br/comece-a-usar/comece-a-usar).

## Resultado esperado

Ao assumir o setor, você consegue indicar a comanda, o produto, a quantidade e a etapa de cada item visível. Na demonstração, o cartão filtrado de Bebidas aparece em **Pronto**, com **1 refrigerante** cuja linha está registrada como entregue. Ao voltar à fila geral, você reencontra a entrega **4009** com **2 refrigerantes aguardando produção**.
