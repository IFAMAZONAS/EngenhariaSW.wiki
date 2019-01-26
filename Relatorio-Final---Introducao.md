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

<a href="https://www.w3schools.com">Visit W3Schools.com!</a>

<p align=center> <a href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Relat%C3%B3rio-Final"> <<== Sumário</a>) | <a href="https://github.com/IFAMAZONAS/EngenhariaSW/wiki/Relatorio-Final----Requisitos-de-usuarios" Requisitos de Usuários ==>> </center>