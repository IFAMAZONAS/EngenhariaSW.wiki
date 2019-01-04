<ol>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste--Cadastro-de-Clientes"> <li>  Cadastro de Clientes </li> </a>
<a  href="#CRUDCLIENTES"> <li>  Alterar Clientes </li> </a>
<a  href="#"> <li>  Excluir Clientes </li> </a>
<a  href="#"> <li>  Pesquisar Clientes </li> </a>
</ol>

<h2><a name ="CRUDCLIENTES"> 1 . Teste Referentes a Alteração dos Dados dos Clientes</a></h2>
<h4>TC 30- Campos em Brancos </h4>
Descrição: Este caso de teste tem como objetivo não alterar o cliente caso os campos informados estejam vazios.
<br>
Pré-condições: o cliente está cadastrado, todos os campos estão em branco e botão salvar foi acionado.
<br>
Pós-condições: mensagem de "Alteração não realizada, campos em branco", permanece na Tela de Alteração de Cliente destacando os campos vazios.
<br>
Dados necessários: nome, e-mail,endereço residencial, trabalho, telefone residencia, celular, comercial,sexo e data de nascimento.

<h4>TC 31- Campos Válidos</h4> 
Descrição: Este caso de teste tem como objetivo alterar o cadastro de cliente.<br>
Pré-condições: o cliente está cadastrado, todos os campos são válidos e botão salvar foi acionado.<br>
Pós-condições: mensagem de "Alteração efetuada com sucesso", permanece na Tela de Alteração do Cadastro de Cliente.<br>
Dados necessários: nome, e-mail,endereço residencial, trabalho, telefone residencia, celular, comercial,sexo e data de nascimento.

<h4>TC 32- Campos Inválidos </h4>
Descrição: Este caso de teste tem como objetivo não alterar o cliente caso os campos informados sejam inválidos.<br>
Pré-condições: o cliente está cadastrado, todos os campos são inválidos e botão salvar foi acionado.<br>
Pós-condições: mensagem de "Alteração não realizada, campos inválidos", permanece na Tela de Alteração de Cliente.<br>
Dados necessários: nome, e-mail,endereço residencial, trabalho, telefone residencia, celular, comercial,sexo e data de nascimento.

<h4>TC 33- Alterar Campo Nome </h4>
Descrição: Este caso de teste tem como objetivo alterar o Nome do cliente cadastrado no sistema.<br>
Pré-condições: O usuário deve estar logado no sistema, cliente está cadastrado e o botão salvar acionado.<br>
Pós-condições: mensagem de "Alteração realizada com sucesso".<br>
Dados necessários: Nome.

<h4>TC 34- Alterar Campo Nome vazio </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um nome vazio ao alterar.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo Nome em branco.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'Nome' deve ser preenchido", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 35- Campo Nome Nulo </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um nome nulo.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo Nome nulo.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'Nome' deve ser preenchido", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 35- Campo Nome inválido </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um nome com caracteres especiais e/ou números.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo Nome preenchido com caracteres especiais e/ou números.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'Nome' não deve ser preenchido com caracteres especiais e/ou números.<br>
Dados necessários: Nome.
