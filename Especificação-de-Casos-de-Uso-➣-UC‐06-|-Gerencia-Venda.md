![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)


<table>
  <thead>
    <tr>
      <th>Identificação</th>
      <th colspan="2">UC-06 | Gerencia Venda</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Função</td>
      <td>Acompanhar no sistema como está o status da entrega e agendar a coleta.</td>
    </tr>
    <tr>
      <td>Atores</td>
      <td>Vendedor</td>
    </tr>
    <tr>
      <td>Pré-condição</td>
      <td>Estar logado na conta do tipo vendedor e ter realizado uma venda.</td>
    </tr>
    <tr>
      <td>Pós-condição</td>
      <td>Venda concluída, é descontado o valor da unidade de produtos disponíveis.</td>
    </tr>
  </tbody>
</table>

![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)

## ✧˚ · . Fluxo Principal . · ˚✧

~~~
1.  Sistema – Notificar que foi solicitada uma venda.
2.  Ator – Apertar o botão para confirmar a venda.
3.  Sistema – Exibir a tela de gerenciamento de venda para agendar a coleta do produto.
4.  Ator – Preencher os campos de data e horário para a coleta.
5.  Ator – Apertar o botão enviar.
6.  Sistema – Enviar a notificação: ‘Agendamento realizado!’.
7.  Ator – Acompanha o status da entrega.
8.  Sistema – Notificar que a venda foi concluída.
9.  Sistema - Descontar o valor da unidade de produtos disponíveis.
~~~

![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)


## ✧˚ · . Fluxo Alternativo . · ˚✧

~~~
~~~


![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)

## ✧˚ · . Fluxo de Exceção . · ˚✧

~~~
7.1.  Sistema – Notificar a falta de um produto ou produto danificado.
7.2.  Ator – Apertar o botão de confirmação do endereço cadastrado para a devolução.
7.3.  Sistema – Apresentar status de devolução.
7.4.  Ator – Receber o produto e confirmar a entrega.
(Retornar ao passo 4).
~~~

![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)
