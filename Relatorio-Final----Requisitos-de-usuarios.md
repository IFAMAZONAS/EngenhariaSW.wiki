## **Requisitos de usuário**

Tomando por base o contexto do sistema, foram identificados os
seguintes requisitos de usuário:

### **Requisitos Funcionais**
<table>
  <tr>
    <th>Identificador</th>
    <th>Descrição</th>
    <th>Prioridade</th>
    <th>Requisitos Relacionados</th>
  </tr>
  <tr>
    <td>[RF01]</td>
    <td>O sistema deve registrar locações, indicando o cliente e os itens locados, bem como a data e o valor da locação e a data de devolução prevista de cada item.</td>
    <td>ALTA</td>
    <td>[RF06], [RF09], [RN01], [RN08], [RN11], [RN12], [RN13], [RN14], [RN16], [RNF03], [RNF04].</td>
  </tr>
  <tr>
    <td>[RF02]</td>
    <td>O sistema deve registrar devoluções, indicando os itens devolvidos e a data de devolução.</td>
    <td>ALTA</td>
    <td>[RF01], [RF02], [RN01], [RN08], [RN09], [RNF04], [RNF05].</td>
  </tr> 
  <tr>
     <td>RF03</td>
     <td>O sistema deve registrar os pagamentos de locações.</td>
     <td>ALTA</td>
     <td>[RF01], [RF02], [RN01], [RN08], [RN09], [RNF04], [RNF05].</td>
   </tr>
   <tr>
      <td>[RF04]</td>
      <td>O sistema deve registrar a reserva de filmes a clientes, permitindo indicar, ainda, o tipo de mídia desejado.</td>
      <td>MÉDIA</td>
      <td>[RF06], [RF09], [RF01], [RF02], [RN10], [RN16], [RN17], [RNF04].</td>
   </tr>
   <tr>
      <td>[RF05]</td>
      <td>O sistema deve permitir o cancelamento de uma reserva, tanto pelo usuário, quanto automaticamente pelo sistema, quando expirado o prazo para retirada do item, de acordo com política da empresa.</td>
      <td>MÉDIA</td>
      <td>[RF05], [RN03], [RN15], [RNF04].</td>
   </tr>
   <tr>
      <td>[RF06]</td>
      <td>O sistema deve efetuar o controle do acervo da locadora.</td>
      <td>ALTA</td>
      <td>[RNF03]</td>
   </tr>
   <tr>
   <td>[RF07]</td>
   <td>O sistema deve efetuar o controle de distribuidoras de filmes.</td>
   <td>BAIXA</td>
   <td>[RF06]</td>
   </tr> 
   <tr>
     <td>[RF08]</td>
     <td>O sistema deve permitir consultas ao acervo. As consultas poderão ser feitas informando uma (ou uma combinação) de informações dos filmes, dentre elas: título (ou parte dele), gênero, tipo de mídia disponível, ator.
</td>
     <td>MÉDIA</td>
     <td>[RF06],[RNF02].</td>
   </tr>
   <tr>
     <td>[RF09]</td>
     <td>O sistema deve permitir o gerenciamento do conjunto de clientes da locadora, abrangendo tanto clientes titulares quanto seus dependentes.
</td>
     <td>ALTA</td>
     <td>[RN04],[RN06],[RN07],[RNF04].</td>
   </tr>
<tr>
     <td>[RF10]</td>
     <td>O sistema deve permitir desativar clientes.</td>
     <td>MÉDIA</td>
     <td>[RF09],[RN05].</td>
</tr>
<tr>
     <td>[RF11]</td>
     <td>O sistema deve permitir reativar clientes.</td>
     <td>BAIXA</td>
     <td>[RF09]</td>
</tr>
<tr>
     <td>[RF12]</td>
     <td>O sistema deve notificar clientes quando um item reservado estiver disponível.
</td>
     <td>BAIXA</td>
     <td>[RF04], [RF02], [RN10], [RNF06].</td>
</tr>
</table>

### Regras de Negócio
<table>
  <tr>
    <th>IDENTIFICADOR</th>
    <th>DESCRIÇÃO</th>
    <th>PRIORIDADE</th>
    <th>REQUISITOS</th>
  </tr>
  <tr>
    <td>[RN01]</td>
    <td>O sistema deve permitir que sejam dados descontos nas locações, bem como que sejam ampliados os prazos de devolução de itens, em função da política da empresa.</td>
    <td>MÉDIA</td>
    <td>[RN14]</td>
  </tr>
  <tr>
    <td>[RN02]</td>
    <td>O sistema deve cobrar multa para itens devolvidos com atraso, segundo a seguinte fórmula: M = n * VL, onde M é o valor da multa, n é o número de dias de atraso e VL é o valor de locação do item.</td>
    <td>ALTA</td>
    <td> </td>
  </tr>
  <tr>
    <td>[RN03]</td>
    <td>Reservas canceladas pelo sistema não deverão ser efetivamente excluídas pelo sistema, mas sim marcadas como expiradas.</td>
    <td>MÉDIA</td>
    <td></td>
  </tr>
  <tr>
    <td>[RN04]</td>
    <td>O sistema deve manter o histórico de locações e, portanto, clientes que tenham feito locações não poderão ser excluídos.</td>
    <td>ALTA</td>
    <td></td>
  </tr>
  <tr>
    <td>[RN05]</td>
    <td>Quando um cliente titular for desativado, todos os seus dependentes também devem ser desativados.</td>
    <td>MÉDIA</td>
    <td></td>
  </tr>
    <tr>
    <td>[RN06]</td>
    <td>O sistema deve gerar um número de inscrição único para cada cliente.</td>
    <td>ALTA</td>
    <td></td>
  </tr>
    <tr>
    <td>[RN07]</td>
    <td>Um titular pode ter de zero a três dependentes em um ponto no tempo.</td>
    <td>ALTA</td>
    <td></td>
  </tr>
  <tr>
    <td>[RN08]</td>
    <td>Pagamentos podem ser feitos no ato da locação ou da devolução de um item. Caso uma locação de um item não tenha sido paga no ato da locação, terá́ de ser paga obrigatoriamente na devolução.</td>
    <td>ALTA</td>
    <td></td>
  </tr>
  <tr>
    <td>[RN09]</td>
    <td>Pagamentos podem ser feitos em dinheiro, cheque ou cartão.</td>
    <td>ALTA</td>
    <td>[RNF05]</td>
  </tr>
  <tr>
    <td>[RN10]</td>
    <td>O atendimento às reservas deve se dar pela ordem temporal em que as reservas são feitas, considerando os tipos de mídia solicitados nas reservas.</td>
    <td>MÉDIA</td>
    <td></td>
  </tr>
  <tr>
    <td>[RN11]</td>
    <td>O valor da locação de um item é dado pelo tipo de mídia do item. Cada tipo de mídia tem um valor de locação associado. Um acréscimo de 50% do valor da locação do tipo de mídia deve ser aplicado no caso do filme do item ser um lançamento.</td>
    <td>ALTA</td>
    <td></td>
  </tr>
  <tr>
    <td>[RN12]</td>
    <td>A data de devolução prevista é definida em função do filme do item ser lançamento ou não. Lançamentos têm prazo de um dia; filmes do catálogo têm três dias de prazo.</td>
    <td>ALTA</td>
    <td></td>
  </tr>
  <tr>
    <td>[RN13]</td>
    <td>Locações pagas não podem ser canceladas.</td>
    <td>ALTA</td>
    <td></td>
  </tr>
  <tr>
    <td>[RN14]</td>
    <td>A data de devolução prevista de um item locado deve ser superior à data da locação.</td>
    <td>ALTA</td>
    <td></td>
  </tr>
  <tr>
    <td>[RN15]</td>
    <td>Uma reserva expira quando passadas mais do que 24h de sua comunicação para o cliente.</td>
    <td>ALTA</td>
    <td></td>
  </tr>
  <tr>
    <td>[RN16]</td>
    <td>Clientes em atraso não podem efetuar nem locações nem reservas.</td>
    <td>ALTA</td>
    <td></td>
  </tr>
  <tr>
    <td>[RN17]</td>
    <td>Não se devem aceitar reservas quando houver item disponíveis na locadora que atender à reserva.</td>
    <td>ALTA</td>
    <td></td>
  </tr>
</table>

### Requisitos Não - Funcionais

<table>
  <tr>
    <th>Identificador</th>
    <th>Descrição</th>
    <th>Categoria</th>
    <th>Escopo</th>
    <th>Prioridade</th>
    <th>Requisitos Relacionados</th>
  </tr>
  <tr>
    <td>[RNF01]</td>
    <td>O sistema deve controlar o acesso às funcionalidades. Funcionalidades para controlar o acervo da locadora devem ser restritas a administradores. Funcionalidades de atendimento a clientes devem estar restritas a atendentes. Funcionalidades de consulta ao acervo devem estar disponíveis na Internet.</td>
    <td>Segurança de Acesso</td>
    <td>Sistema</td>
    <td>ALTA</td>
    <td></td>
  </tr>
  <tr>
    <td>[RNF02]</td>
    <td>A consulta ao acervo deve estar disponível pela Internet, a partir dos principais navegadores disponíveis no mercado.</td>
    <td>Portabilidade</td>
    <td>Funcionalidade</td>
    <td>Média</td>
    <td></td>
  </tr>
  <tr>
    <td>[RNF03]</td>
    <td>Os itens devem ser identificados por um código de barras, sendo possível a leitura dos mesmos usando dispositivos de leitores de código de barras.</td>
    <td>Facilidade de Operação</td>
    <td>Funcionalidade</td>
    <td>Alta</td>
    <td></td>
  </tr>
    <tr>
    <td>[RNF04]</td>
    <td>O tempo para a realização das funções de atendimento ao cliente deve ser inferior a cinco segundos, a partir da correta entrada de dados.</td>
    <td>Eficiência em relação ao tempo</td>
    <td>Funcionalidade</td>
    <td>Média</td>
    <td></td>
  </tr>
    <tr>
    <td>[RNF05]</td>
    <td>O sistema deve estar integrado ao Sistema de Operadoras de Cartão de Crédito para enviar e receber informações para pagamento com cartão de crédito.</td>
    <td>Interoperabilidade</td>
    <td>Funcionalidade</td>
    <td>ALTA</td>
    <td></td>
  </tr>
  <tr>
    <td>[RNF06]</td>
    <td>A comunicação de disponibilidade de uma reserva deverá ser feita automaticamente por e-­‐mail.</td>
    <td>Interoperabilidade</td>
    <td>Funcionalidade</td>
    <td>BAIXA</td>
    <td></td>
  </tr>
  <tr>
    <td>[RNF07]</td>
    <td>A persistência das informações deve ser implementada, em um primeiro momento, em um Sistema Gerenciador de Bancos de Dados Relacionais (SGBDR) livre (Postgres ou MySQL). Contudo, no futuro deve ser possível utilizar outros SGBDRs ou até mesmo outra tecnologia de bancos de dados.</td>
    <td>Manutenibilidade</td>
    <td>Sistema</td>
    <td>ALTA</td>
    <td></td>
  </tr>
  <tr>
    <td>[RNF08]</td>
    <td>O sistema deve ser fácil de usar, devendo-­‐se evitar a digitação desnecessária de informações, de modo a dar agilidade ao processo</td>
    <td>Facilidade de Operação</td>
    <td>Sistema</td>
    <td>ALTA</td>
    <td></td>
  </tr>
    <tr>
      <td>[RNF09]</td>
      <td>O sistema deve ser fácil de manter, de modo a acomodar novas funcionalidades ou até mesmo adaptação para outras vídeo locadoras.</td>
      <td>Manutenibilidade</td>
      <td>Sistema</td>
      <td>ALTA</td>
      <td></td>
  </tr>
</table>


<p align=center> 
<a href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Relatorio-Final---Introducao"> <<-- Introdução | 
<a href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Gerencia-de-Configuracao-e-Ambiente"> Gerência de Configuração e Ambiente -->></center>