## Relatório Final 
### Introdução
A Vídeo locadora imperial faz locação de filmes e vídeos em geral, para os mais variados perfis de clientes, seja estudante, admirador de um bom filme, infantil, adulto, documentários entre outros. Está precisando informatizar sua rotina de atividades diárias, e para entender melhor o que deseja que se desenvolva, foram realizadas entrevistas com o cliente e usuários para maiores esclarecimentos sobre o que se deseja que seja implementado.
Propósito do Sistema
A locadora precisa automatizar a rotina de empréstimos e devoluções de itens e reservas de filmes, logo é necessário ter um controle de clientes, filmes e outros. O sistema deve facilitar através de consultas ao acervo, diversas informações relacionadas aos filmes.

Descrição do Domínio

A Vídeo Locadora Imperial deseja um sistema de informação para gerenciar o atendimento aos seus clientes. O negócio principal da locadora é a locação de vídeos ou filmes. De um dado filme, a locadora pode possuir vários itens, em diferentes mídias, tais como DVD, VHS, Blu-Ray, HD-DVD. Os filmes são classificados nos seguintes gêneros: ação, animação, aventura, comédia, documentário, drama, ficção, guerra, musical, policial, romance, suspense e terror. Além disso, a locadora faz distinção entre filmes de catálogo e lançamentos.

Os valores padrão das locações são dados pelo tipo de mídia do item sendo locado. Atualmente, são cobrados os seguintes valores: 

<table>
  <tr>
    <th>VALOR R$</th>
    <th>DESCRIÇÃO</th>
    <th>PRAZO</th>
  </tr>
  <tr>
    <td>5,00</td>
    <td>DVD, VHS e HD-DVD</td>
    <td>3 DIAS</td>
  </tr>
  <tr>
    <td>7,50</td>
    <td>BLU-RAY</td>
    <td>3 DIAS</td>
  </tr>
<tr>
    <td>+50%</td>
    <td>LANÇAMENTOS</td>
    <td>1 DIA</td>
  </tr>
</table>
Obs.: O atendente da locadora poderá aplicar descontos individualizados ou ampliar prazos de devolução, alterando assim o valor a ser pago efetivamente.

Sobre um filme, deseja-­se saber: título original, título em português,países, ano, direção, elenco, sinopse, duração e gênero. Os filmes são fornecidos por distribuidores. De uma distribuidora deseja­‐se saber a razão social, CNPJ, endereço, telefone e pessoa de contato. De um item, deseja­‐se saber a data de aquisição, número de série (código de barras) e tipo de mídia.

Clientes locam itens. Um cliente pode ser um cliente titular ou um de seus dependentes. Quando uma pessoa faz sua inscrição na locadora como titular, lhe é dado o direito de indicar até três dependentes, pelos quais será́ responsável. Para a locadora, é fundamental identificar exatamente quem locou uma fita, se o titular ou um de seus dependentes. Contudo, para efeito de controle, a locadora deseja ter mais informações sobre o titular do que sobre seus dependentes. Sobre um titular, deseja-­‐se saber nome, e­‐mail, endereço, telefone residencial, local onde trabalha, telefone comercial, telefone celular, sexo, CPF e data de nascimento. Apenas maiores de idade podem ser titulares. De um dependente, são necessários apenas o nome, e-mail, sexo e data de nascimento. Tanto titulares quanto dependentes têm um número de inscrição, o qual é único por cliente.

Clientes podem também reservar filmes. É importante registrar a data e hora em que a reserva foi feita e o tipo de mídia que o cliente deseja. Assim, é possível atender as reservas por ordem de chegada, por tipo de mídia. Uma locação só́ pode ser feita para um item, se não houver uma reserva não atendida para o seu filme e mídia. Quando um item de um filme e tipo de mídia reservado é devolvido, comunica-­‐se o cliente interessado por e-­mail e, a partir desse momento, o cliente tem 24 horas para retirá­‐lo; caso contrário, expira­‐se a reserva e o item é liberado. Não são aceitas reservas para filmes que têm itens do tipo de mídia requerido disponíveis na locadora, nem reservas para datas específicas.

Quando a devolução de um item é feita com atraso, cobra-­se multa. A multa é calculada como sendo o valor da locação aplicado ao número de dias de atraso. Caso a locação do item não tenha sido paga no ato da locação, terá́ de ser paga obrigatoriamente na devolução. Não são aceitos pagamentos mensais ou em outros momentos que não a locação ou a devolução. Pagamentos podem ser feitos em dinheiro, cheque ou cartão, sendo que para pagamentos com cheque deseja-se saber: banco, agência, conta e número do cheque. Para pagamentos em cartão, registra-­se apenas o valor, a operadora do cartão e o número e a data da autorização.

Consultas ao acervo da locadora devem poder ser feitas pela Internet. Um cliente pode consultar os dados de um filme específico, informando o título (ou parte dele), original ou em português. Também devem ser possíveis consultas por gênero, tipo de mídia disponível, ator, diretor, nacionalidade e lançamentos, bem como combinações dessas informações.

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

Regras de Negócio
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

Requisitos Não - Funcionais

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

[<<Sumário](https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Relat%C3%B3rio-Final)