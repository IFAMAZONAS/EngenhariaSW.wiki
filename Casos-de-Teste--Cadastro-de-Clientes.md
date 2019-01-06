<ol>
<a  href="#CRUDCLIENTES"> <li>  Casos de Testes </li> </a>
<a  href="#CRUDCLIENTES"> <li>  Cadastro de Clientes </li> </a>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste---Alterar-Clientes"> <li>  Alterar Clientes </li> </a>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste--Excluir-Clientes"> <li>  Excluir Clientes </li> </a>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste---Pesquisar-Clientes"> <li>  Pesquisar Clientes </li> </a>
</ol>

<h2><a name ="CRUDCLIENTES"> 1 . Teste Referentes ao Cadastro de Clientes</a></h2>
<h4>TC 01- Campos em Brancos </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso os campos informados estejam vazios.
<br>
Pré-condições: o cliente não está cadastrado, todos os campos estão em branco e botão salvar foi acionado.
<br>
Pós-condições: mensagem de "Cadastrado não realizado, campos em branco", permanece na Tela de Cadastro de Cliente destacando os campos vazios.
<br>
Dados necessários: nome, e-mail,endereço residencial, trabalho, telefone residencia, celular, comercial,sexo e data de nascimento.

<h4>TC 02- Campos Válidos</h4> 
Descrição: Este caso de teste tem como objetivo cadastrar o cliente.<br>
Pré-condições: o cliente não está cadastrado, todos os campos são válidos e botão salvar foi acionado.<br>
Pós-condições: mensagem de "Cadastrado efetuado com sucesso", permanece na Tela de Cadastro de Cliente.<br>
Dados necessários: nome, e-mail,endereço residencial, trabalho, telefone residencia, celular, comercial,sexo e data de nascimento.

<h4>TC 03- Campos Inválidos </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso os campos informados sejam inválidos.<br>
Pré-condições: o cliente não está cadastrado, todos os campos são inválidos e botão salvar foi acionado.<br>
Pós-condições: mensagem de "Cadastrado não realizado, campos inválidos", permanece na Tela de Cadastro de Cliente.<br>
Dados necessários: nome, e-mail,endereço residencial, trabalho, telefone residencia, celular, comercial,sexo e data de nascimento.

<h4>TC 04- Campos 'Nome' vazio</h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Nome' esteja vazio.<br>
Pré-condições: o cliente não está cadastrado, o campo 'Nome' está vazio e botão salvar foi acionado.<br>
Pós-condições: mensagem de "Cadastrado não realizado, campo Nome vazio", permanece na Tela de Cadastro de Cliente destacando o campos 'Nome'.<br>
Dados necessários: Não há.

<h4>TC 05- Campos 'Nome' nulo</h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Nome' esteja nulo.<br>
Pré-condições: o cliente não está cadastrado, o campo 'Nome' está nulo e botão salvar foi acionado.<br>
Pós-condições: mensagem de "Cadastrado não realizado, campo Nome nulo", permanece na Tela de Cadastro de Cliente destacando o campo 'Nome'.<br>
Dados necessários: Não há.

<h4>TC 06- Campos 'Nome' inválido</h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Nome' esteja inválido.<br>
Pré-condições: o cliente não está cadastrado, o campo 'Nome' possuir caracteres inválidos (alfanuméricos) e botão salvar foi acionado.<br>
Pós-condições: mensagem de "Cadastrado não realizado, campo Nome inválido", permanece na Tela de Cadastro de Cliente destacando o campo 'Nome'.<br>
Dados necessários: Nome.

<h4>TC 07- Campo 'Email' Vazio </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo Email esteja vazio.<br>
Pré-condições: o cliente não está cadastrado, o campo Email esteja vazio e botão salvar foi acionado.<br>
Pós-condições: mensagem de "Cadastrado não realizado, campo Email vazio", permanece na Tela de Cadastro de Cliente destacando o  Campo vazio.<br>
Dados necessários: Não há.

<h4>TC 08- Campo 'Email' Nulo</h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo Email esteja nulo.<br>
Pré-condições: o cliente não está cadastrado, o campo Email esteja nulo e botão salvar foi acionado.<br>
Pós-condições: mensagem de "Cadastrado não realizado, campo Email nulo", permanece na Tela de Cadastro de Cliente destacando o  Campo nulo.<br>
Dados necessários: Não há.

<h4>TC 09- Campo 'Email' inválido</h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo Email esteja inválido.<br>
Pré-condições: o cliente não está cadastrado, o campo Email esteja inválido e botão salvar foi acionado.<br>
Pós-condições: mensagem de "Cadastrado não realizado, campo Email inválido", permanece na Tela de Cadastro de Cliente destacando o  Campo inválido.<br>
Dados necessários: E-mail.

<h4>TC 10- Campo 'Email' já cadastrado </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo Email esteja cadastrado na base de dados do sistema.<br>
Pré-condições: o cliente não está cadastrado,informou um Email já cadastrado e botão salvar foi acionado.<br>
Pós-condições: mensagem de "Cadastrado não realizado, campo Email já cadastrado", permanece na Tela de Cadastro de Cliente destacando o  Campo 'Email'.<br>
Dados necessários: E-mail.

<h4>TC 11- Campo 'Endereço Residencial' Vazio </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Endereço Residencial' esteja vazio.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Endereço Residencial' esteja vazio e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, campo 'Endereço Residencial' vazio", permanece na Tela de Cadastro de Cliente destacando o  Campo vazio.<br>
Dados necessários: Não há.

<h4>TC 12- Campo 'Endereço Residencial' Nulo </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Endereço Residencial' esteja Nulo.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Endereço Residencial' esteja Nulo e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, campo 'Endereço Residencial' Nulo", permanece na Tela de Cadastro de Cliente destacando o  Campo Nulo.<br>
Dados necessários: Não há.

<h4>TC 11- Campo 'Endereço do Trabalho' Vazio </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Endereço do Trabalho' esteja vazio.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Endereço do Trabalho' esteja vazio e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, campo 'Endereço do Trabalho' vazio", permanece na Tela de Cadastro de Cliente destacando o  Campo vazio.<br>
Dados necessários: Não há.

<h4>TC 12- Campo 'Endereço do Trabalho' Nulo </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Endereço do Trabalho' esteja Nulo.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Endereço do Trabalho' esteja Nulo e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, campo 'Endereço do Trabalho' Nulo", permanece na Tela de Cadastro de Cliente destacando o  Campo Nulo.<br>
Dados necessários: Não há.

<h4>TC 13- Campo 'Telefone Residencial' Vazio </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Telefone Residencial' esteja Vazio.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Telefone Residencial' esteja Vazio e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, campo 'Telefone Residencial' Vazio", permanece na Tela de Cadastro de Cliente destacando o  Campo Vazio.<br>
Dados necessários: Não há.

<h4>TC 14- Campo 'Telefone Residencial' Nulo </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Telefone Residencial' esteja Nulo.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Telefone Residencial' esteja Nulo e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, campo 'Telefone Residencial' Nulo", permanece na Tela de Cadastro de Cliente destacando o  Campo Nulo.<br>
Dados necessários: Não há.

<h4>TC 15- Campo 'Telefone Residencial' Inválido </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Telefone Residencial' esteja Inválido, aceitando somente números.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Telefone Residencial' esteja Inválido e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, campo 'Telefone Residencial' Inválido", permanece na Tela de Cadastro de Cliente destacando o  Campo Inválido.<br>
Dados necessários: Telefone Residencial.

<h4>TC 16- Campo 'Telefone Residencial' Tamanho Inválido, abaixo de 8 números </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Telefone Residencial' esteja com Tamanho Inválido, abaixo de 8 números.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Telefone Residencial' esteja co tamanho Inválido e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, campo 'Telefone Residencial'Tamanho Inválido', permanece na Tela de Cadastro de Cliente destacando o  Campo Inválido.<br>
Dados necessários: Telefone Residencial.

<h4>TC 17- Campo 'Telefone Comercial' Vazio </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Telefone Comercial' esteja Vazio.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Telefone Comercial' esteja Vazio e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, campo 'Telefone Comercial' Vazio", permanece na Tela de Cadastro de Cliente destacando o  Campo Vazio.<br>
Dados necessários: Não há.

<h4>TC 18- Campo 'Telefone Comercial' Nulo </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Telefone Comercial' esteja Nulo.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Telefone Comercial' esteja Nulo e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, campo 'Telefone Comercial' Nulo", permanece na Tela de Cadastro de Cliente destacando o  Campo Nulo.<br>
Dados necessários: Não há.

<h4>TC 19- Campo 'Telefone Comercial' Inválido </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Telefone Comercial' esteja Inválido, aceitando somente números.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Telefone Comercial' esteja Inválido e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, campo 'Telefone Comercial' Inválido", permanece na Tela de Cadastro de Cliente destacando o  Campo Inválido.<br>
Dados necessários: Telefone Comercial.

<h4>TC 20- Campo 'Telefone Comercial' Tamanho Inválido, abaixo de 8 números </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Telefone Comercial' esteja com Tamanho Inválido, abaixo de 8 números.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Telefone Comercial' esteja com tamanho Inválido e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, campo 'Telefone Comercial'Tamanho Inválido', permanece na Tela de Cadastro de Cliente destacando o  Campo Inválido.<br>
Dados necessários: Telefone Comercial.

<h4>TC 21- Campo 'Telefone Celular' Vazio </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Telefone Celular' esteja Vazio.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Telefone Celular' esteja Vazio e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, campo 'Telefone Celular' Vazio", permanece na Tela de Cadastro de Cliente destacando o  Campo Vazio.<br>
Dados necessários: Não há.

<h4>TC 22- Campo 'Telefone Celular' Nulo </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Telefone Celular' esteja Nulo.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Telefone Celular' esteja Nulo e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, campo 'Telefone Celular' Nulo", permanece na Tela de Cadastro de Cliente destacando o  Campo Nulo.<br>
Dados necessários: Não há.

<h4>TC 23- Campo 'Telefone Celular' Inválido </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Telefone Celular' esteja Inválido, aceitando somente números.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Telefone Celular' esteja Inválido e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, campo 'Telefone Celular' Inválido", permanece na Tela de Cadastro de Cliente destacando o  Campo Inválido.<br>
Dados necessários: Telefone Celular.

<h4>TC 24- Campo 'Telefone Celular' Tamanho Inválido, abaixo de 8 números </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Telefone Celular' esteja com Tamanho Inválido, abaixo de 8 números.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Telefone Celular' esteja com tamanho Inválido e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, campo 'Telefone Celular'Tamanho Inválido', permanece na Tela de Cadastro de Cliente destacando o  Campo Inválido.<br>
Dados necessários: Telefone Celular.

<h4>TC 25- Campo 'Sexo' Nenhuma opção selecionada </h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Sexo' não tenha nenhuma opção escolhida.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Sexo' não tenha nenhuma opção escolhida e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, escolha uma opção no campo 'Sexo', permanece na Tela de Cadastro de Cliente destacando o  Campo Inválido.<br>
Dados necessários:Não há.

<h4>TC 26- Campo 'Data de Nascimento' Vazio</h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Data de Nascimento' esteja em vazio.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Data de Nascimento' esteja Vazio e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, o campo 'Data de Nascimento' vazio", permanece na Tela de Cadastro de Cliente destacando o  Campo Vazio.<br>
Dados necessários:Não há.

<h4>TC 27- Campo 'Data de Nascimento' Nulo</h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Data de Nascimento' esteja Nulo.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Data de Nascimento' esteja Nulo e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, o campo 'Data de Nascimento' Nulo", permanece na Tela de Cadastro de Cliente destacando o  Campo Nulo.<br>
Dados necessários: Data de Nascimento.

<h4>TC 28- Campo 'Data de Nascimento' Inválido</h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Data de Nascimento' esteja Inválido, deve aceitar somente números.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Data de Nascimento' esteja Inválido e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, o campo 'Data de Nascimento' é Inválido", permanece na Tela de Cadastro de Cliente destacando o  Campo Inválido.<br>
Dados necessários: Data de Nascimento.

<h4>TC 29- Campo 'Data de Nascimento' Tamanho Inválido, esteja com menos 8 números</h4>
Descrição: Este caso de teste tem como objetivo não cadastrar o cliente caso o campo 'Data de Nascimento' esteja com tamanho Inválido, abaixo de 8 números.<br>
Pré-condições: O cliente não está cadastrado, o campo 'Data de Nascimento' esteja Tamanho Inválido e botão salvar foi acionado.<br>
Pós-condições: Mensagem de "Cadastrado não realizado, o campo 'Data de Nascimento' tem tamanho Inválido", permanece na Tela de Cadastro de Cliente destacando o  Campo Inválido, informando o tamanho necessário.<br>
Dados necessários: Data de Nascimento.
