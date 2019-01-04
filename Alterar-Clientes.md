<ol>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste--Cadastro-de-Clientes"> <li>  Cadastro de Clientes </li> </a>
<a  href="#CRUDCLIENTES"> <li>  Alterar Clientes </li> </a>
<a  href="#"> <li>  Excluir Clientes </li> </a>
<a  href="#"> <li>  Pesquisar Clientes </li> </a>
</ol>

<h2><a name ="CRUDCLIENTES"> 1 . Teste Referentes a Alteração dos Dados dos Clientes</a></h2>
<h4>TC 01- Campos em Brancos </h4>
Descrição: Este caso de teste tem como objetivo não alterar o cliente caso os campos informados estejam vazios.
<br>
Pré-condições: o cliente está cadastrado, todos os campos estão em branco e botão salvar foi acionado.
<br>
Pós-condições: mensagem de "Alteração não realizada, campos em branco", permanece na Tela de Alteração de Cliente destacando os campos vazios.
<br>
Dados necessários: nome, e-mail,endereço residencial, trabalho, telefone residencia, celular, comercial,sexo e data de nascimento.

<h4>TC 02- Campos Válidos</h4> 
Descrição: Este caso de teste tem como objetivo alterar o cadastro de cliente.<br>
Pré-condições: o cliente está cadastrado, todos os campos são válidos e botão salvar foi acionado.<br>
Pós-condições: mensagem de "Alteração efetuada com sucesso", permanece na Tela de Alteração do Cadastro de Cliente.<br>
Dados necessários: nome, e-mail,endereço residencial, trabalho, telefone residencia, celular, comercial,sexo e data de nascimento.

<h4>TC 03- Campos Inválidos </h4>
Descrição: Este caso de teste tem como objetivo não alterar o cliente caso os campos informados sejam inválidos.<br>
Pré-condições: o cliente está cadastrado, todos os campos são inválidos e botão salvar foi acionado.<br>
Pós-condições: mensagem de "Alteração não realizada, campos inválidos", permanece na Tela de Alteração de Cliente.<br>
Dados necessários: nome, e-mail,endereço residencial, trabalho, telefone residencia, celular, comercial,sexo e data de nascimento.