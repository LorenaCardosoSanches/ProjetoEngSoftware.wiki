![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)


<table>
  <thead>
    <tr>
      <th colspan="2">UC-01 | Logar Conta</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Identificação</td>
      <td>UC-01 – Logar Conta</td>
    </tr>
    <tr>
      <td>Função</td>
      <td>Entrar na conta cadastrada no Site da Tech Innovation, assim podendo utilizar o Site.</td>
    </tr>
    <tr>
      <td>Atores</td>
      <td>Cliente, Vendedor</td>
    </tr>
    <tr>
      <td>Pré-condição</td>
      <td>O usuário deve estar cadastrado no Site da Tech Innovation</td>
    </tr>
    <tr>
      <td>Pós-condição</td>
      <td>O usuário é autenticado no sistema e tem acesso à sua conta e ao Site da Tech Innovation</td>
    </tr>
  </tbody>
</table>

![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)

## ✧˚ · . Fluxo Principal . · ˚✧

~~~
1.  O usuário acessa a página de Login do Site.
2.  O sistema solicita os dados de acesso (E-mail e Senha).
3.  O usuário insere o seu E-mail e a Senha.
4.  O sistema verifica as credenciais.
5.  O usuário é redirecionado para a página principal do Site, dependendo do tipo de conta (Cliente ou Vendedor) a página principal é diferente.
~~~

![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)


## ✧˚ · . Fluxo Alternativo . · ˚✧

~~~
1.  Se o usuário esqueceu a senha, ele pode clicar em "Esqueceu a senha?" e solicita um link de redefinição de senha.
2.  O sistema avisa que um link será enviado ao e-mail do usuário
3.  Depois o usuário pode tentar realizar Login novamente.
~~~


![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)

## ✧˚ · . Fluxo de Exceção . · ˚✧

~~~
4.1.  Se o usuário não tiver o E-mail cadastrado, uma mensagem de “E-mail não cadastrado” é exibida ele deve clicar no botão “Criar Conta” e realizar o cadastro no Site da Tech Innovation, (estendendo para "UC-08 - Realiza Cadastro").
4.2.  Se as informações estiverem incorretas, uma mensagem de “Dados incorretos” é exibida e o usuário é convidado a tentar novamente, permanecendo na página de Login.

~~~

![PAGE DIVIDER](https://github.com/LorenaCardosoSanches/ProjetoEngSoftware/blob/main/img/Logo%20e%20Decora%C3%A7%C3%B5es/page%20divider.png)
