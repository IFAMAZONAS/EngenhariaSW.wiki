
Na primeira reunião, após a análise do Documento de Requisitos, a equipe definiu que seria utilizado as metodologias ágeis Scrum e XP, assim como os meios de comunicação e definições de papéis do time.

## METODOLOGIAS AGEIS

Para o nosso projeto adotaremos metodologias ágeis, dentre elas utilizaremos o Framework Scrum para o gerenciamento do projeto, a fim de tornar nosso projeto ágil, transparente, interativo, adaptativo e produtivo, visto que se encaixa mais facilmente em nosso escopo em que conhecemos poucos os requisitos e as tecnologias a serem utilizas.
Com o Scrum vamos definir os papéis, os eventos e os artefatos a serem entregues.

No desenvolvimento do Software utilizaremos o eXtreme Programming(XP) por termos uma equipe pequena, em que a comunicação será primordial, ainda com ênfase nessa metodologia, praticaremos programação em par, testes revisados e automatizados, refatorando o código, integração contínua.

## SCRUM
<b>Daily Scrum:</b> Ocorriam reuniões diárias a cada dia do sprint tendo que ser adaptadas, para que a equipe não deixasse de realizar estas pequenas reuniões de duração máxima 15 minutos via hangouts, ou troca de mensagens rápidas no whastapp para manter a equipe alinhada sobre o que estava sendo feito, informando as dificuldades e as entregas a serem feitas.

<b>Sprint Planning Meeting:</b> 
Reunião em que estavam presentes o Product Owner, o Scrum Master e todo o Scrum Team que serve para que o Product Owner priorizasse as funcionalidades do Product Backlog que devem ser implementadas no próximo sprint.

<b>Scrum Master:</b> 
Assegura que a equipe respeite e siga os valores e as práticas do Scrum. Ele também protege a equipe assegurando que ela não se comprometa excessivamente com relação àquilo que é capaz de realizar durante um Sprint.

<b>Product Owner:</b> 
Pessoa que define os itens que compõem o Product Backlog e os prioriza nas Sprint Planning Meetings.

<b>Product Backlog:</b> 
Lista contendo todas as funcionalidades desejadas para um produto.

<b>Scrum Team:</b>
É a equipe de desenvolvimento.

## Definição de Papéis

<table>
   <tr>
      <td><b>Nome</b></td><td><b>Função</b></td>
   </tr>
   <tr>
      <td>Gabriel Cávilla</td><td>Scrum Team</td>
   </tr>
   <tr>
      <td>Marcelo Rosas</td><td>Scrum Master/Scrum Team</td>
   </tr>
  <tr>
      <td>Paulo Lins</td><td>Scrum Team</td>
   </tr>
  <tr>
      <td>Raimundo Fagner</td><td>Product Owner/Scrum Team</td>
   </tr>
   <tr>
      <td>Leonardo Damim</td><td>Scrum Team</td>
   </tr>
  <tr>
      <td>Marcos Rogério</td><td>Scrum Team</td>
   </tr>
</table>

## Sistema de Gerenciamento de Banco de Dados(SGBD)

A definição do SGBD a ser utilizado levou em consideração a experiência dos membros da equipe de desenvolvimento em ter trabalhado com projetos que o utilizavam, além disso o seu desempenho, confiabilidade e a sua facilidade de uso foram levados em consideração. 
Para o projeto inicialmente escolhemos a versão do Mysql Server 8.0 e Mysql Workbench 8.0 para a Modelagem do Banco, mas devido as restrições da plataforma Heroku em relação ao MySQL mudamos para PostgreSQL.

## Linguagem de Programação

Para implementação a equipe usará Java 8 para programação, considerando as diversas funcionalidades adaptativas incorporadas, bem como a facilidade de realização de testes integrados, de aceitação e outros.

## Arquitetura do Sistema

O framework de desenvolvimento Spring- Boot, visa faciliar o desenvolvimento ágil de uma aplicação, utilizando tecnologia Spring para persistência de dados com JDBC, baseado em Java, trabalha com o conteiner do Tomcat e Apache, agregando valor ao projeto devido a sua fácil customização.

## Ambiente de Desenvolvimento

A IDE escolhida é o Eclipse por ser um ambiente leve, free que permite a incorporação de diversas bibliotecas criadas para a linguagem Java fornecendo um ambiente de desenvolvimento integrado com o repositório do Git Hub.

O Heroku é uma plataforma de cloud que disponibiliza "Platform as a Service", ele permite que hospede as aplicações em ambiente facilmente escalável e com suporte a várias tecnologias. Utilizamos o plano free oferecido pela plataforma.
Link: [http://sistema-locadora.herokuapp.com](http://sistema-locadora.herokuapp.com)

Para gerenciarmos projeto utilizamos o Git que controla as versões distribuídas e demais registros de atividades e organização pertinente ao projeto.
Link: https://github.com/IFAMAZONAS/EngenhariaSW

Para realizar as reuniões on-line utilizamos tanto um grupo que foi criado no Whatzapp quanto o Hangouts.

## Testes Unitários (Test Driven Development -TDD)
<br>
Com os testes unitários a equipe procura aferir as funcionalidades do projeto, como definimos usar orientação objetos consideramos métodos,classes ou módulos, a fim de garantir a corretude do código.
Para isso em nosso projeto adotaremos as ferramentas abaixo:
    <br><br>
   -Junit: Framework open-source criado para automatização de testes na linguagem Java.
   <br>
   -Selenium:Ferramenta para reprodução de testes com estrutura para aplicativos web.

## Testes de Aceitação (Behavior Driven Development-BDD): 
Teste feito para aferir se os requisitos estão sendo atendidos de acordo com a especificação nos requisitos.
   <br>
   -Cumcumber: Uma ferramenta de Software que executa teste automatizados de aceitação baseado na técnica do BDD que dizer os scripts são escritos baseados em Cenários e comportamentos esperados da aplicação.

<p align=center><a href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Relatorio-Final----Requisitos-de-usuarios"> <<== Requisitos de Usuários | <a href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Caracter%C3%ADsticas-da-aplicacao">  Características da Aplicação ==>> </center>


