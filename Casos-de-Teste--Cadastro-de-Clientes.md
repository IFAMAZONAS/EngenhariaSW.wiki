<ol>
<a  href="#CRUDCLIENTES"> <li>  Casos de Testes </li> </a>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste---Cadastro-de-Clientes#CRUDCLIENTES"> <li>  Cadastro de Clientes </li> </a>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste---Alterar-Clientes#CRUDCLIENTES"> <li>  Alterar Clientes </li> </a>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste--Excluir-Clientes#CRUDCLIENTES"> <li>  Excluir Clientes </li> </a>
<a  href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Casos-de-Teste---Pesquisar-Clientes#CRUDCLIENTES"> <li>  Pesquisar Clientes </li> </a>
</ol>

<h2><a name ="CRUDCLIENTES"> 1 . Casos de Testes </a></h2>
<h3>TC 01- Campo(s) em Branco(s)<br/> </h3>
Descrição: Este caso de teste tem como objetivo não salvar ou alterar os dados do formulário caso os campos informados estejam vazios.<br/>
Pré-condições: Existe(m) campo(s) que estão/estão em branco e botão salvar foi acionado.<br/>
Pós-condições: mensagem de "(Cadastro ou Alteração) não realizado, campo(s) em branco", permanece na Tela destacando os campos vazios.<br/>

<h3>TC 02- Campo(s) Válido(s) <br/></h3>
Descrição: Este caso de teste tem como objetivo salvar dados do formulário em tela.
Pré-condições: Os campos são válidos e botão salvar foi acionado.<br/>
Pós-condições: mensagem de "(Cadastro ou alteração) efetuado com sucesso", permanece na Tela.<br/>

<h3>TC 03- Campos(s) Inválido(s) <br/></h3>
Descrição: Este caso de teste tem como objetivo não salvar os dados caso os campos informados sejam inválidos.<br/>
Pré-condições: Existe(m) campo(s) inválido(s) e botão salvar foi acionado.<br/>
Pós-condições: mensagem de "(Cadastro ou alteração) não realizado, campo(s) inválido(s)", permanece na Tela.<br/>

<h3>TC 04- Campo(s) vazio(s)<br/></h3>
Descrição: Este caso de teste tem como objetivo não salvar os dados caso existam campo(s) vazio(s).<br/>
Pré-condições: Existem campo(s) vazio(s) e botão salvar foi acionado.<br/>
Pós-condições: mensagem de "(Cadastro ou alteração) não realizado, campo(s) vazio(s)", permanece na Tela destacando o(s) campo(s) sem dados ou vazio.<br/>

<h3>TC 05- Campo(s) nulo(s) <br/></h3>
Descrição: Este caso de teste tem como objetivo não salvar os dados caso existam campo(s) nulo(s).<br/>
Pré-condições: Existem campo(s) nulo(s) e botão salvar foi acionado.<br/>
Pós-condições: mensagem de "(Cadastro ou alteração) não realizado, existe(m) campo(s) nulo(s)", permanece na Tela destacando o(s) campo(s) com dados nulo(s).<br/>

<h3>TC 06- Campo 'Email' já cadastrado <br/></h3>
Descrição: Este caso de teste tem como objetivo não salvar o E-mail que já esteja cadastrado na base de dados do sistema, na mesma tabela.<br/>
Pré-condições: É informado um E-mail já cadastrado na mesma tabela do banco e o botão salvar foi acionado.<br/>
Pós-condições: mensagem de "(Cadastro ou alteração) não realizado, campo E-mail já cadastrado", permanece na Tela destacando o Campo 'E-mail'. Dados necessários: E-mail.<br/>

<h3>TC 07 - Campo Tamanho Inválido <br/></h3>
Descrição: Este caso de teste tem como objetivo não salvar os dados caso o campo esteja com tamanho inválido, com caracteres abaixo do padrão do campo, ex.: campo telefone necessita de no mínimo 8 caracteres para ser válido.<br/>
Pré-condições: Existe(m) campo(s) que esteja(m) com tamanho Inválido e botão salvar foi acionado.<br/>
Pós-condições: Mensagem de "(Cadastro ou alteração) não realizado, existe(m) campo(s) '‘tamanho Inválido’', permanece na Tela destacando o Campo Inválido.<br/>

<h3>TC 08 - Alterar Registro <br/></h3>
Descrição: Este caso de teste tem como objetivo alterar um registro já cadastrado no sistema.<br/>
Pré-condições: O usuário deve estar logado no sistema, o registro já está cadastrado e o botão salvar acionado.<br/>
Pós-condições: mensagem de “Alteração realizada com sucesso”.<br/>

<h3>TC 09 – Excluir Registro <br/></h3>
Descrição: Este caso de teste tem como objetivo mostrar uma mensagem de confirmação de exclusão quando o usuário deseja excluir um registro qualquer.<br/>
Pré-condições: Usuário fez login, o cliente está cadastrado e selecionar botão excluir.<br/>
Pós-condições: mensagem de "Exclusão realizada com sucesso".<br/>

<h3>TC 10 - Não confirmar a Exclusão do Cadastro. <br/></h3>
Descrição: Este caso de teste tem como objetivo impedir a exclusão de dados caso usuário não confirme a exclusão.<br/>
Pré-condições: Usuário fez login, selecionou o botão excluir e não confirmou a exclusão. 
Pós-condições: Os dados não são excluídos do banco de dados.<br/>

<h3>TC 11 - Pesquisar um nome que possui no banco de dados <br/></h3>
Descrição: Este caso de teste tem como objetivo listar os dados que correspondam ao pesquisado.<br/>
Pré-condições: Usuário fez login, preencheu o campo de pesquisa corretamente e selecionou o botão pesquisar.<br/>
Pós-condições: Todos os dados pesquisados são listados, se houver registro no banco de dados. Dados necessários: nome a ser pesquisado ou parte do nome.<br/>

<h3>TC 12- Campo de pesquisa inválido <br/></h3>
Descrição: Este caso de teste tem como objetivo impedir a pesquisa quando o campo de pesquisa possui caracteres inválidos.<br/>
Pré-condições: Usuário fez login, preencheu o campo de pesquisa incorretamente e selecionou o botão pesquisar.<br/>
Pós-condições: Mensagem de erro informando que o campo foi preenchido incorretamente. Dados necessários: Nome a ser pesquisado ou parte do nome.<br/>

<h3>TC 13 - Nome pesquisado não consta no banco de dados.<br/> </h3>
Descrição: Este caso de teste tem como objetivo informar que não há o dado cadastrado quando a pesquisa não encontra nenhum nome correspondente no banco de dados.<br/>
Pré-condições: Usuário fez login, preencheu o campo de pesquisa corretamente com um nome, mas este não foi cadastrado e selecionou o botão pesquisar.<br/>
Pós-condições: Mensagem informando que não possui um Cliente com o nome pesquisado. Dados necessários: Nome a ser pesquisado ou parte do nome.<br/>