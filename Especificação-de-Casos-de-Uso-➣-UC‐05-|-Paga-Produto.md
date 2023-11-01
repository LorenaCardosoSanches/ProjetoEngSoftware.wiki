![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)


<table>
  <thead>
    <tr>
      <th>Identificação</th>
      <th colspan="2">UC-04 | Pagar Produto</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Função</td>
      <td>Realizar o pagamento para o Banco para assim ser iniciado o processo de envio e acompanhamento do produto.</td>
    </tr>
    <tr>
      <td>Atores</td>
      <td>Cliente e Banco</td>
    </tr>
    <tr>
      <td>Pré-condição</td>
      <td>Ter um pedido confirmado</td>
    </tr>
    <tr>
      <td>Pós-condição</td>
      <td>É iniciado o processo de acompanhamento do produto.</td>
    </tr>
  </tbody>
</table>

![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)

## ✧˚ · . Fluxo Principal . · ˚✧

~~~
1.  O sistema mostra É mostrado ao cliente todas as opções de pagamento.
2.  O Cliente seleciona -Cartão- como sua forma de pagamento.
3.  O sistema disponibiliza o formulário para preencher os dados do cartão.
4.  O Cliente escreve todos os dados de seu cartão nos espaços.
5.  O sistema se comunica com o sistema do Banco para validar as informações. No aplicativo do Banco do Cliente, um teste de pessoa real é feito para ter certeza que o cliente realmente realizou um pagamento on-line.
6.  O Cliente realiza o teste e confirma que realmente realizou uma compra.
7.  Após isso, o Banco e o Sistema realizam uma conexão e assim é confirmado o pagamento do Cliente, seguindo para o próximo Caso de Uso.
~~~

![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)


## ✧˚ · . Fluxo Alternativo . · ˚✧

~~~
1.  É mostrado ao cliente todas as opções de pagamento.
2.  O Cliente seleciona -Pix- como sua forma de pagamento.
3.  O Cliente seleciona o CPF como sua chave Pix.
4.  4	Após isso, o Banco e o Sistema realizam uma conexão e assim é confirmado o pagamento do Cliente, seguindo para o próximo Caso de Uso.
~~~


![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)

## ✧˚ · . Fluxo de Exceção . · ˚✧

~~~
5.  O sistema se comunica com o sistema do Banco para validar as informações. No aplicativo do Banco do Cliente, um teste de pessoa real é feito para ter certeza que o cliente realmente realizou um pagamento on-line.
6.  As informações que o Cliente colocou estavam erradas.
7.  O Cliente seleciona outro método de pagamento
~~~

![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)
