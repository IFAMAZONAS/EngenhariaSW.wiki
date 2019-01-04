<ol>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste--Cadastro-de-Clientes"> <li>  Cadastro de Clientes </li> </a>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste---Alterar-Clientes"> <li>  Alterar Clientes </li> </a>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste--Excluir-Clientes"> <li>  Excluir Clientes </li> </a>
<a  href="#CRUDCLIENTES"> <li>  Pesquisar Clientes </li> </a>
</ol>

<h2><a name ="CRUDCLIENTES"> 4 . Teste Referentes Pesquisa dos Dados dos Clientes</a></h2>
<h4>TC 66- Usuário pesquisou um nome que possui no banco de dados </h4>
Descrição: Este caso de teste tem como objetivo listar os usuários que correspondam ao nome pesquisado. 
Pré-condições: Usuário fez login, preencheu o campo de pesquisa corretamente e selecionou o botão pesquisar.
Pós-condições: Todos os nomes pesquisados listados.
Dados necessários: nome a ser pesquisado ou parte do nome.

<h4>TC 66- Campo de pesquisa inválido </h4>
Descrição: Este caso de teste tem como objetivo impedir a pesquisa quando o campo de pesquisa possui caracteres inválidos.
Pré-condições: Usuário fez login, preencheu o campo de pesquisa incorretamente e selecionou o botão pesquisar.
Pós-condições: Mensagem de erro informando que o campo foi preenchido incorretamente.
Dados necessários: Nome a ser pesquisado ou parte do nome.

<h4>TC 66- Nome pesquisado não consta no banco de dados </h4>
Descrição: Este caso de teste tem como objetivo informar que não há nenhum Cliente cadastrado quando a pesquisa não encontra nenhum nome correspondente no banco de dados.
Pré-condições: Usuário fez login, preencheu o campo de pesquisa corretamente com um nome que não foi cadastrado e selecionou o botão pesquisar.
Pós-condiçõess: Mensagem informando que não possui um Cliente com o nome pesquisado.
Dados necessários: Nome a ser pesquisado ou parte do nome.

