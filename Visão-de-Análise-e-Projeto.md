## **Introdução**

Este documento tem a pretensão de mostrar uma visão do produto a ser elaborado para a locadora Imperial a qual tem a necessidade de controlar suas tomadas de decisões referente aos negócios, para isso o cliente deseja ter um sistema que permita registrar as locações, devoluções, reservas de filmes, cadastro de clientes, cadastro de dependentes, fornecedores, filmes, além de consultas ao seu acervo.  Com isso, o  objetivo deste documento é descrever o problema e especificar de forma sucinta os requisitos que a solução deve dispor para  atender as necessidades da vídeo locadora.

## **O Problema Identificado**

A locadora imperial  não tem o gerenciamento do seu acervo, dos clientes, não sabe quantos títulos e quais tipos (DVD, Blu-Ray,  e outros) a locadora pode alugar, muito menos os valores do caixa do dia e mês. Diante disso as tomadas de decisões ficam comprometidas, como estipular uma promoção para o cliente que mais aluga, o aniversariante e muito menos permitir que os dependentes possam usufruir. Não sabe quais aluguéis foram feitos durante o dia, nem  quais tipos de mídias foram inseridas, estão com reservas, e para o cliente ter acesso ao acervo e realizar um reserva é necessário  ir até a locadora.

## **Objetivos Organizacionais**
Os requisitos organizacionais devem satisfazer os objetivos da locadora e definir porque o sistema é necessário. Esses requisitos são:
Facilitar o gerenciamento do acervo da locadora, bem como suas locações;
Permitir que o cliente possa ter acesso às consultas de sua casa pela internet, e através da mesma reservar um filmes ou mais, de diferentes mídias;
As locações devem ser feitas pessoalmente, porém, as formas de pagamentos devem ser facilitadas, além do pagamento em dinheiro, permitir por cartão de crédito, débito e cheque;
O usuário ao reservar um filme deve receber um e-mail referente a disponibilidade do mesmo para alocação, senão o filme retorna para o acervo para alocação dos demais clientes;
Os lançamentos de filmes serão dados prazos diferentes ao do acervo, bem com os valores para locação também, possam ser atualizados;

## **Escopo Negativo**

Este projeto não contemplará a implantação ou desenvolvimento de contas a pagar referentes aos seus fornecedores, funcionários, impostos, tributos , etc.

## **Especificação de Requisitos com User Stories e Critérios de Aceitação**

<table>
  <tr>
    <th>User Stories[US]/Critérios de Aceitação[CA]</th>       
  </tr>
  <tr>
    <td>[US01] :Como atendente, eu  quero registrar locações, de forma prática e objetiva..</td>
  </tr>
  <tr>
    <td>[CA01]
    <ul>
     <li>Verifica se o  item está disponível. Caso o item não esteja disponível, o sistema será redirecionado para tela de busca novamente.
   </li>
  <li>No processo de locação deve ser informado para o cliente, os itens locados, data de  devolução prevista de cada item. 
  </li>
  <li>O pagamento pode ser realizado no momento da locação.</li>
   <li>O acervo deve ser atualizado, para  controle da disponibilidade dos itens.</li>
  </ul>
  </td>    
  </tr>
<tr>
    <td>[US02] Como atendente, eu  quero registrar devoluções, de forma prática e objetiva.</td>
  </tr>
  <tr>
    <td>[CA02]
    <ul>
     <li>Consultar as locações em aberto do cliente, pesquisando o cliente por nome, cpf ou e-mail.</li>
  <li>Verificar se há atraso na entrega, se houver, o sistema deve calcular a multa por dia de atraso. 
  </li>
  <li>Verificar se a locação já está paga. Se já estiver paga,  o usuário apenas finaliza a locação,caso não haja multa.</li>
   <li>Processar o pagamento e finalizar a operação.</li>
  </ul>
  </td>    
  </tr>

<tr>
    <td>[US03] Como atendente, eu  quero registrar pagamentos, de forma que eu tenha um controle efetivo.</td>
  </tr>
  <tr>
    <td>[CA03]
    <ul>
     <li>Cada locação do cliente, permite registrar a forma de pagamento (dinheiro, cheque, cartão de crédito)</li>
     <li>Permitir o pagamento no momento da locação ou posteriormente;</li>
     <li>Caso o cliente esteja com pagamento pendente de outra locação, não permitir um novo registro;</li>
     <li>Registrar o pagamento do cliente, com o valor total;</li>   
  </ul>
  </td>    
</tr>
<tr>
    <td>[US04]  Como cliente, eu quero reservar filmes, para garantir a locação.</td>
  </tr>
  <tr>
    <td>[CA04]
    <ul>
     <li>Consultar pela internet o filme para alocação e reservar;</li>
     <li>O registro da reserva deve ser enviado pelo email do cliente;</li>
     <li>Quando o filme estiver disponível o cliente deve receber outro email, informando da disponibilidade;</li>
     <li>O cliente irá até a locadora para alugar o filme;</li>   
     <li>Alocação será realizada conforme  [US01].</li>   
  </ul>
  </td>    
</tr>
<tr>
    <td>[US05]  Como cliente, eu quero poder cancelar  reservas, para liberar os itens reservados.</td>
  </tr>
  <tr>
    <td>[CA05]
    <ul>
     <li>Para realizar o cancelamento é necessário que o usuário esteja logado no sistema com login e senha;</li>
     <li>É Necessário informar o  código da reserva ou listar todas as reservas feitas pelo o usuário;</li>
     <li>Se não for encontrado nenhuma reserva com o código informado na pesquisa, será exibido uma mensagem “Reserva não Encontrada”;</li>
     <li>Na exibição das reservas o usuário selecionará a reserva que deseja cancelar ao final da operação, será mostrado a mensagem”Reserva Cancelada com Sucesso”;</li>        
  </ul>
  </td>    
</tr>
<tr>
    <td>[US06] Como Product Owner, eu quero que o sistema cancele reservas automaticamente, para que  os filmes não fiquem com status indisponíveis.</td>
  </tr>
  <tr>
    <td>[CA06]
    <ul>
     <li>O sistema irá cancelar o item de forma automática após término do prazo de 24 hs;</li>
     <li>O cliente será informado por e-mail que a reserva foi cancelada devido o prazo ter expirado;</li>            
  </ul>
  </td>    
</tr>
<tr>
    <td>[US07] Como Product Owner, eu quero controlar o acervo da locadora, de forma automatizada.</td>
  </tr>
  <tr>
    <td>[CA07]
    <ul>
     <li>Os itens serão identificados com códigos de barras, e ao serem lidos com os leitores de código de barras serão mostrados as seguintes  informações;</li>
     <li>Data de Aquisição;</li>            
     <li>Número de Série;</li>
     <li>Tipo de Mídia;</li>     
     <li>Quantidade.</li>
  </ul>
  </td>    
</tr>
<tr>
    <td>[US08] Como Administrador, eu quero gerenciar os fornecedores de filmes, para facilitar as futuras aquisições de filmes.</td>
  </tr>
  <tr>
    <td>[CA08]
    <ul>
     <li>Cada fornecedor no sistema terá as seguintes informações: razão social, CNPJ, endereço, telefone e pessoa de contato.</li>     
  </ul>
  </td>    
</tr>
<tr>
    <td>[US09] Como cliente, eu quero consultar o acervo de filmes, de forma a saber quais itens estão disponíveis para locação.</td>
  </tr>
  <tr>
    <td>[CA09]
    <ul>
     <li>O cliente poderá consultar o acervo de filmes pela internet usando um navegador, utilizando os seguintes dados: Título(ou parte dele) original ou português, gênero, tipo de mídia disponível, ator, diretor, nacionalidade, lançamentos, combinações dessas informações.</li>
<li>Se não for encontrado nenhum filme com os dados informados  na consulta, será exibido uma mensagem “Filme não Encontrado”.</li>
  </ul>
  </td>    
</tr>
<tr>
    <td>[US10] Como Administrador, eu quero gerenciar os clientes da locadora abrangendo titulares e dependentes,  de forma a obter o histórico de locações.</td>
  </tr>
  <tr>
    <td>[CA10]
    <ul>
     <li>Cada titular deverá ter um número de inscrição único com a seguintes informações: nome, e-mail, endereço, telefone residencial, local onde trabalha,  telefone comercial, telefone celular, sexo, CPF e data de nascimento.</li>
<li>Cada titular poderá ter até 3 dependentes, o dependente terá um número de inscrição único, contendo os seguintes dados: nome, e-mail, sexo e data de nascimento.</li>
<li>Os históricos das locações serão obtidos através dos relatórios, onde será necessário informar o número de inscrição do titular.</li>
  </ul>
  </td>    
</tr>
</table>

## **Requisitos Não-Funcionais**
<table>
<tr>
    <td>[US11] Como Administrador, eu quero restringir o acesso às funcionalidades , de forma a controlar o acesso.</td>    
</tr>
<tr>
    <td>[US12] Como Cliente, eu quero consultar  o acervo pela internet  , de forma a pesquisar os filmes a partir dos principais navegadores.</td>    
</tr>
<tr>
    <td>[US13] Como Administrador, eu quero que os itens sejam identificados por um código de barras, de forma que os mesmos sejam lidos por dispositivos de leitores de código de barras.</td>    
</tr>
<tr>
    <td>[US14] Como Administrador, eu quero  que o tempo para a realização das funções de atendimento ao cliente seja inferior a 5 segundos , a partir da correta entrada de dados, de forma a termos como métrica de desempenho.</td>    
</tr>
<tr>
    <td>[US15] Como Administrador, eu quero  que o sistema esteja integrado ao sistema de operadoras de cartão de crédito , de forma a enviar e receber informações para pagamentos com cartão de crédito.</td>    
</tr>
<tr>
    <td>[US16] Como Administrador, eu quero que a comunicação de disponibilidade de uma reserva deverá ser feita automaticamente por e-mail, de forma a informar ao cliente que o item(filme) está disponível.
</td>  
<tr>
    <td>[US17] Como Product Owner , eu quero que a persistência das informações  sejam implementadas em um SGBDR livre(Postgree ou MySQL), de forma que no futuro seja possível utilizar outros SGBDRs ou até mesmo outra tecnologia de bancos de dados. 
</td>  
</tr>
<tr>
    <td>[US18] Como Product Owner , eu quero que o sistema seja fácil de usar, evitando a digitação desnecessária , de forma a dar agilidade ao processo. 
</td>  
</tr>
<tr>
    <td>[US19] Como Product Owner , eu quero que o sistema seja fácil de manter, de modo a acomodar novas funcionalidades ou até mesmo adaptação para outras vídeo locadoras.
</td>  
</tr>
</table>
  
<p align=center><a href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Caracter%C3%ADsticas-da-aplicacao"> <<== Características da Aplicação | <a href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Diagrama-de-Implanta%C3%A7%C3%A3o">  Visão de Implantação ==>>  </center>
 



