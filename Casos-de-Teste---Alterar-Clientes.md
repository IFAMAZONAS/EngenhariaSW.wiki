<ol>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste--Cadastro-de-Clientes"> <li>  Cadastro de Clientes </li> </a>
<a  href="#CRUDCLIENTES"> <li>  Alterar Clientes </li> </a>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste--Excluir-Clientes"> <li>  Excluir Clientes </li> </a>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste---Pesquisar-Clientes"> <li>  Pesquisar Clientes </li> </a>
</ol>

<h2><a name ="CRUDCLIENTES"> 2 . Teste Referentes a Alteração dos Dados dos Clientes</a></h2>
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

<h4>TC 36- Campo Nome inválido </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um nome com caracteres especiais e/ou números.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo Nome preenchido com caracteres especiais e/ou números.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'Nome' não deve ser preenchido com caracteres especiais e/ou números.<br>
Dados necessários: Nome.

<h4>TC 37- Alterar Campo E-mail </h4>
Descrição: Este caso de teste tem como objetivo alterar o E-mail do cliente cadastrado no sistema.<br>
Pré-condições: O usuário deve estar logado no sistema, cliente está cadastrado e o botão salvar acionado.<br>
Pós-condições: mensagem de "Alteração realizada com sucesso".<br>
Dados necessários: E-mail.

<h4>TC 38- Alterar Campo E-mail vazio </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um E-mail vazio ao alterar.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo E-mail em branco.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'E-mail' deve ser preenchido", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 39- Alterar E-mail Nulo </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um E-mail nulo.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo E-mail nulo.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'E-mail' deve ser preenchido", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 40- Campo E-mail inválido </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um E-mail inválido.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo E-mail preenchido com informações inválidas.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'E-mail' inválido.<br>
Dados necessários: E-mail.

<h4>TC 41- Alterar Campo Endereço Residencial </h4>
Descrição: Este caso de teste tem como objetivo alterar o Endereço Residencial do cliente cadastrado no sistema.<br>
Pré-condições: O usuário deve estar logado no sistema, cliente está cadastrado e o botão salvar acionado.<br>
Pós-condições: mensagem de "Alteração realizada com sucesso".<br>
Dados necessários: Endereço Residencial.

<h4>TC 42- Alterar Campo Endereço Residencial vazio </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um Endereço Residencial vazio ao alterar.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo Endereço Residencial em branco.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'Endereço Residencial' deve ser preenchido", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 43- Alterar Endereço Residencial Nulo </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um Endereço Residencial nulo.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo Endereço Residencial nulo.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'Endereço Residencial' deve ser preenchido", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 44- Alterar Campo Endereço do Trabalho </h4>
Descrição: Este caso de teste tem como objetivo alterar o Endereço do Trabalho do cliente cadastrado no sistema.<br>
Pré-condições: O usuário deve estar logado no sistema, cliente está cadastrado e o botão salvar acionado.<br>
Pós-condições: mensagem de "Alteração realizada com sucesso".<br>
Dados necessários: Endereço do Trabalho.

<h4>TC 45- Alterar Campo Endereço do Trabalho vazio </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um Endereço do Trabalho vazio ao alterar.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo Endereço do Trabalho em branco.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'Endereço do Trabalho' deve ser preenchido", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 46- Alterar Endereço do Trabalho Nulo </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um Endereço do Trabalho nulo.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo Endereço do Trabalho nulo.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'Endereço do Trabalho' deve ser preenchido", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 47- Alterar Campo Telefone Residencial </h4>
Descrição: Este caso de teste tem como objetivo alterar o Telefone Residencial do cliente cadastrado no sistema.<br>
Pré-condições: O usuário deve estar logado no sistema, cliente está cadastrado e o botão salvar acionado.<br>
Pós-condições: mensagem de "Alteração realizada com sucesso".<br>
Dados necessários: Telefone Residencial.

<h4>TC 48- Alterar Campo Telefone Residencial vazio </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um Telefone Residencial vazio ao alterar.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo Telefone Residencial em branco.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'Telefone Residencial' deve ser preenchido", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 49- Alterar Campo Telefone Residencial Nulo </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um Telefone Residencial nulo.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo Telefone Residencial nulo.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'Telefone Residencial' deve ser preenchido", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 50- Alterar Campo Telefone Residencial Inválido </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um Telefone Residencial inválido,aceitar somente números e com tamanho de 10 dígitos.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo Telefone Residencial inválido.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'Telefone Residencial' inválido", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 51- Alterar Campo Celular </h4>
Descrição: Este caso de teste tem como objetivo alterar o Celular do cliente cadastrado no sistema.<br>
Pré-condições: O usuário deve estar logado no sistema, cliente está cadastrado e o botão salvar acionado.<br>
Pós-condições: mensagem de "Alteração realizada com sucesso".<br>
Dados necessários: Celular.

<h4>TC 52- Alterar Campo Celular vazio </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um Celular vazio ao alterar.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo Celular em branco.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'Celular' deve ser preenchido", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 53- Alterar Campo Celular Nulo </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um Celular nulo.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo Celular nulo.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'Celular' deve ser preenchido", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 54- Alterar Campo Celular Inválido </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um Celular inválido, aceitar somente números e que o tamanho seja de 10 digítos.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo Celular Inválido.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'Celular' é inválido", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 55- Alterar Campo Telefone Comercial </h4>
Descrição: Este caso de teste tem como objetivo alterar o Telefone Comercial do cliente cadastrado no sistema.<br>
Pré-condições: O usuário deve estar logado no sistema, cliente está cadastrado e o botão salvar acionado.<br>
Pós-condições: mensagem de "Alteração realizada com sucesso".<br>
Dados necessários: Telefone Comercial.

<h4>TC 56- Alterar Campo Telefone Comercial vazio </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um Campo 'Telefone Comercial' vazio ao alterar.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo 'Telefone Comercial' em branco.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'Telefone Comercial' deve ser preenchido", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 57- Alterar Campo Telefone Comercial Nulo </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um 'Telefone Comercial' nulo.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo 'Telefone Comercial' nulo.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'Telefone Comercial' deve ser preenchido", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 58- Alterar Campo Telefone Comercial Inválido </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não possua um 'Telefone Comercial' inválido,aceitar somente números e com tamanho de 10 dígitos.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo 'Telefone Comercial' inválido.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, o campo 'Telefone Comercial' inválido", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 59- Alterar Campo Sexo </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário altere o 'Sexo' do cliente.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo 'Sexo'.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração realizada com sucesso", e não permitir a alteração.<br>
Dados necessários: Campo Sexo.

<h4>TC 60- Alterar Campo Sexo vazio </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário não altere o 'Sexo' do cliente, caso não seja escolhido uma opção.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo 'Sexo'.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração não realizada, escolha uma opção para o campo 'Sexo'", e não permitir a alteração.<br>
Dados necessários: Não há.

<h4>TC 61- Alterar Campo Data de Nascimento </h4>
Descrição: Este caso de teste tem como objetivo garantir que o usuário altere o campo 'Data de Nascimento' do cliente cadastrado.<br>
Pré-condições: O usuário deve estar logado no sistema e tentar atualizar o cadastro com o campo 'Data de Nascimento'.<br>
Pós-condições: O sistema deve mostrar uma mensagem "Alteração realizada com sucesso".<br>
Dados necessários: Data de Nascimento

<h4>TC 62- Alterar Campo Data de Nascimento Vazio </h4>
Descrição: Este caso de teste tem como objetivo de não alterar o cliente caso o campo 'Data de Nascimento' esteja em vazio.
Pré-condições: O cliente está cadastrado, o campo 'Data de Nascimento' esteja Vazio e botão salvar foi acionado.
Pós-condições: Mensagem de "Alteração não realizada, o campo 'Data de Nascimento' vazio", permanece na Tela de Alteração do Cliente destacando o Campo Vazio.
Dados necessários:Não há.

<h4>TC 63- Campo 'Data de Nascimento' Nulo </h4>
Descrição: Este caso de teste tem como objetivo não alterar o cliente caso o campo 'Data de Nascimento' esteja Nulo.
Pré-condições: O cliente está cadastrado, o campo 'Data de Nascimento' esteja Nulo e botão salvar foi acionado.
Pós-condições: Mensagem de "Alteração não realizada, o campo 'Data de Nascimento' Nulo", permanece na Tela de Alteração do Cliente destacando o Campo Nulo.
Dados necessários: Não há.

<h4>TC 64- Campo 'Data de Nascimento' Inválido</h4>
Descrição: Este caso de teste tem como objetivo não alterar o cliente caso o campo 'Data de Nascimento' esteja Inválido, deve aceitar somente números.
Pré-condições: O cliente está cadastrado, o campo 'Data de Nascimento' esteja Inválido e botão salvar foi acionado.
Pós-condições: Mensagem de "Cadastrado não realizado, o campo 'Data de Nascimento' é Inválido", permanece na Tela de Alteração do Cliente destacando o Campo Inválido.
Dados necessários: Data de Nascimento.

<h4>TC 65- Campo 'Data de Nascimento' Tamanho Inválido</h4>
Descrição: Este caso de teste tem como objetivo não alterar o cliente caso o campo 'Data de Nascimento' esteja com tamanho Inválido, abaixo de 10 números.
Pré-condições: O cliente está cadastrado, o campo 'Data de Nascimento' esteja Tamanho Inválido e botão salvar foi acionado.
Pós-condições: Mensagem de "Cadastrado não realizado, o campo 'Data de Nascimento' tem tamanho Inválido", permanece na Tela de Alteração do Cliente destacando o Campo Inválido, informando o tamanho necessário.
Dados necessários: Data de Nascimento.