![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)


<table>
  <thead>
    <tr>
      <th colspan="2">UC‐03 | Compra Produto</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Identificação</td>
      <td>UC-03 – Compra Produto</td>
    </tr>
    <tr>
      <td>Função</td>
      <td>Permitir que Clientes comprem produtos no Site da Tech Innovation</td>
    </tr>
    <tr>
      <td>Atores</td>
      <td>Cliente</td>
    </tr>
    <tr>
      <td>Pré-condição</td>
      <td>O Cliente deve estar logado na sua conta da Tech Innovation e o produto desejado deve estar disponível no estoque</td>
    </tr>
    <tr>
      <td>Pós-condição</td>
      <td>As unidades do produto adquiridas pelo Cliente serão removidas do estoque e o Cliente recebe uma confirmação de compra</td>
    </tr>
  </tbody>
</table>

![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)

## ✧˚ · . Fluxo Principal . · ˚✧

~~~
1.  O Cliente navega pelo catálogo de produtos disponíveis no Site da Tech Innovation e seleciona o produto desejado.
2.  O Cliente adiciona o produto ao carrinho.
3.  O sistema apresenta um carrinho com produto adicionado
4.  O Cliente vai para o carrinho, revisa os itens e clica em "Finalizar Compra".
5.  O sistema solicita os dados de pagamento e endereço de entrega.
6.  O Cliente fornece as informações necessárias.
7.  O sistema valida as informações e confirma a compra.
8.  As unidades adquiridas do produto são removidas do estoque.
9.  O sistema envia uma notificação de “Nova Venda” para o Vendedor que verifica se tem os itens do pedido e confirma a venda.
10.  O sistema envia uma confirmação de compra para o Cliente por e-mail.
~~~

![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)


## ✧˚ · . Fluxo Alternativo . · ˚✧

~~~
~~~

![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)

## ✧˚ · . Fluxo de Exceção . · ˚✧

~~~
7.1.  Se as informações de pagamento são inválidas, o sistema exibe uma mensagem de erro e volta ao Passo 5, para atualizar o método de pagamento.

9.1.  Se o Vendedor não tiver o produto em estoque e cancelar a venda, o sistema exibe uma mensagem informando ao Cliente que o Vendedor cancelou a venda pois não o produto não está disponível.
~~~

![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)
