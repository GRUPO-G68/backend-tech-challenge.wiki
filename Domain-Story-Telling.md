# Dominio Puro (As is)

## Pedido e Pagamento

Cliente senta chega e senta na mesa (quando tem! o restaurante tá sempre cheio, graças a Deus). O garçom anda pelo salão esperto pra ver se tem alguma mão levantada. O cliente que acaba de chegar pede o cardápio pro garçom, ele vai buscar, trás de volta, volta a circular no salão. O cliente chama o garçom de novo, ele vem pegar o pedido num bloco de papel em branco, anota o número da mesa, anota os pedidos e vai pro balcão da cozinha.

Se o cliente chama de novo pra fazer uma alteração, ele anota em um novo papel as alterações, vai lá na janelinha/balcão da cozinha e procura o anterior. Se o anterior esta lá na fila ainda, ele pega o grampeador que fica do lado do balcão e grampeia as anotações junto, risca qualquer coisa se for necessário. Se o papel não esta lá, ele grita a cozinha o número da mesa e fala quais as alterações necessárias e joga o papelzinho das alterações fora.

As bebidas, o garçom passa pra pegar que são de geladeira.

## Preparação e Entrega do Pedido

Na janelinha/balcão, qualquer pessoa da cozinha que estiver livre vai lá e pega o próximo pedido, eles são preparados por ordem de chegada.

O pedido é servido com o papelzinho do pedido na bandeja, esse papel é o controle, quando chega na mesa o garçom deixa o papelzinho debaixo do número da mesa (uma caixa de metal que fica os guardanapos).

Quando o cliente vai embora, ele leva esses papéis no caixa e paga. Não tem pagamento na mesa.

![Preparação e Entrega do Pedido  (AS-IS)](https://github.com/GRUPO-G68/backend-tech-challenge/assets/7833418/f1cfe484-7e7e-4d87-9703-d8d60e5c8899)

# Dominio Digitalizado (To be)

## Pedido e Pagamento
O processo de pedido de lanche se inicia quando um cliente se dirigi a um terminal de autoautendimento para fazer o pedido. O cliente chega no terminal e escolhe se irá fazer login no sistema com seu CPF ou se fará um pedido de forma anonima. 

Depois disso o terminal apresenta ao cliente uma lista de lanches.

O cliente escolhe o lanche desejado. O terminal então apresenta a opção de acompanhamentos para o cliente. 

O cliente escolhe se deseja acompanhamento no pedido. 

A ultima escolha é referente a bebida. O cliente então fecha o carrinho de pedido. 

Com os itens do pedido do cliente, o sistema gera uma ordem de pedido, calcula o total do mesmo e apresenta as informações referente aos itens e valor total para o cliente.

O cliente revisa as informações e ao confirmar, solicita a informação de pagamento. O sistema realiza a comunicação com o gateway de pagamento e apresenta um QR Code para que o pagamento seja realizado.

O cliente realiza o pagamento do pedido. 

O Gateway confirma o pagamento para o sistema que por sua vez, altera o status do pedido para “Recebido” e envia o mesmo para a cozinha.

![Storm_pedido_e_pagamento drawio](https://github.com/GRUPO-G68/backend-tech-challenge/assets/7833418/caba5b95-72e9-4de2-aa9c-a78dd754af33)

## Preparação e Entrega do Pedido
Os pedidos aparecem em uma tela para a cozinha em ordem de chegada, os mais velhos aparecem no topo da lista.


O funcionário livre da cozinha pega pega um dos pedidos e atualiza no sistema o pedido para o status "Em Preparação", e começa a trabalhar no mesmo.

Quando o pedido é terminado pela cozinha, a mesma disponibiliza esse para retirada, colocando o pedido no balcão e atualizando o sistema com o status "pronto".

O sistema apresenta na tela externa o pedido como pronto, para que o cliente possa ir buscar o pedido.

O cliente se dirige até o balcão, onde a atendente retira o pedido do balcão da cozinha e entrega  o mesmo. Feito isso o atendente altera o status do pedido para Finalizado no sistema.

![Storm_preparacao_entrega](https://github.com/GRUPO-G68/backend-tech-challenge/assets/7833418/0b9d5d1a-fc73-4141-9f66-a785691cec65)
