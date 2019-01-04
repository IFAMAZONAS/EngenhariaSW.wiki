<ol>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste--Cadastro-de-Clientes"> <li>  Cadastro de Clientes </li> </a>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste---Alterar-Clientes"> <li>  Alterar Clientes </li> </a>
<a  href="#CRUDCLIENTES"> <li>  Excluir Clientes </li> </a>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste---Pesquisar-Clientes"> <li>  Pesquisar Clientes </li> </a>
</ol>

<h2><a name ="CRUDCLIENTES"> 3 . Teste Referentes Exclusão dos Dados dos Clientes</a></h2>
<h4>TC 66- Usuário deseja excluir o cadastro do Cliente </h4>
Descrição: Este caso de teste tem como objetivo mostrar uma mensagem de confirmação de exclusão quando o usuário deseja excluir o cliente. 
Pré-condições: Usuário fez login , o cliente está cadastrado e selecionar botão excluir. 
Pós-condições: mensagem de "Exclusão realizada com sucesso". 
Dados necessários: Não há.

<h4>TC 67 - Usuário confirmou a exclusão da conta do Cadastro do Cliente</h4>
Descrição: Este caso de teste tem como objetivo excluir a conta do cliente.
Pré-condições: Usuário fez login, selecionou o botão excluir conta e confirmou a exclusão.
Pós-condições: Mensagem de sucesso de exclusão e usuário fica desativado no banco de dados(não excluído).
Dados necessários: Não há.

<h4>TC 68 - Usuário não confirmou a exclusão do Cadastro do Cliente</h4> 
Descrição: Este caso de teste tem como objetivo impedir a exclusão da conta do Cliente caso usuário não confirme a exclusão.
Pré-condições: Usuário fez login, selecionou o botão excluir conta e não confirmou a exclusão.
Pós-condições: O cliente ainda fica ativo no banco de dados.
Dados necessários: Não há.