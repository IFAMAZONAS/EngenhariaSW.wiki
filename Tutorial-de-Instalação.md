## Tutorial de Instalação

Configurando JAVA_HOME

1.	Para este projeto foi necessário o JDK, neste projeto foi utilizado o JDK 8, baixe-o no link >>> https://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html e instale normalmente
2.	Após instalado , deve ser configurado a variável de Ambiente do Windows JAVA_HOME, para isso vá nas propriedades do sistema conforme a imagem e clique em Configurações Avançadas do Sistema.
![](https://github.com/IFAMAZONAS/EngenhariaSW/blob/master/Projeto%20Video%20Locadora/Imagens/imagem%201.png)
3.	Acesse as variáveis de ambiente.
![](https://github.com/IFAMAZONAS/EngenhariaSW/blob/master/Projeto%20Video%20Locadora/Imagens/imagem%202.png)
4.	Preencha o formulário apresentado conforme o apresentado e clique em OK, observe que o caminho informado no valor da variável é o caminho da instalação da JDK.![](https://github.com/IFAMAZONAS/EngenhariaSW/blob/master/Projeto%20Video%20Locadora/Imagens/imagem%203.png)
 5.	Adicione %JAVA_HOME%\bin ao path e reinicie o Sistema operacional
![](https://github.com/IFAMAZONAS/EngenhariaSW/blob/master/Projeto%20Video%20Locadora/Imagens/imagem%204.png)
Configurando MAVEM 

1.	Baixar o Maven Apache no link >>> http://mirror.nbtelecom.com.br/apache/maven/maven-3/3.6.0/binaries/apache-maven-3.6.0-bin.zip
2.	Após baixar, descompacte-o em um diretório, no caso deste tutorial foi descompactado no diretório >> C:\Users\IFAM\Documents\opt\apache-maven-3.6.0

3.	Após ter descompactado a pasta, deve ser configurado a variável de Ambiente do Windows MAVEN_HOME, para isso vá nas propriedades do sistema conforme a imagem e clique em Configurações Avançadas do Sistema.

![](https://github.com/IFAMAZONAS/EngenhariaSW/blob/master/Projeto%20Video%20Locadora/Imagens/imagem%201.png)

a.	Acesse as variáveis de ambiente.

![](https://github.com/IFAMAZONAS/EngenhariaSW/blob/master/Projeto%20Video%20Locadora/Imagens/imagem%202.png)

b.	Preencha o formulário apresentado e clique em OK, observe que o caminho informado no valor da variável é o caminho que foi descompactado a pasta do Apache Maven: C:\Users\IFAM\Documents\opt\apache-maven-3.6.0 e nome da variável é MAVEN_HOME.
![](https://github.com/IFAMAZONAS/EngenhariaSW/blob/master/Projeto%20Video%20Locadora/Imagens/imagem%205.png)
c.	Adicione %MAVEN_HOME%\bin ao path e reinicie o Sistema operacional.
![](https://github.com/IFAMAZONAS/EngenhariaSW/blob/master/Projeto%20Video%20Locadora/Imagens/imagem%206.png)
d.	Para verificar se funcionou abra o cmd do Windows e digite mvn –version.
![](https://github.com/IFAMAZONAS/EngenhariaSW/blob/master/Projeto%20Video%20Locadora/Imagens/imagem%207.png)
 
Instalando o Banco de dados. 

Baixe o servidor de dados de dados aqui https://www.openscg.com/bigsql/oscg_download?file=packages/PostgreSQL-9.6.12-1-win64-bigsql.exe&user=${auth.authName}
>> 
Para instalar o banco de dados foi adotado o seguinte tutorial >> http://www.bosontreinamentos.com.br/postgresql-banco-dados/instalacao-do-postgresql-no-microsoft-windows/ 

O usuário e senha inicial foi colocada como usuário <<postgres> e <<root>> repectivamente

Após instalar o banco crie o banco de dados, no caso desse tutorial o nome do banco de dados está denominado de locadora.
![](https://github.com/IFAMAZONAS/EngenhariaSW/blob/master/Projeto%20Video%20Locadora/Imagens/imagem%208.png) 


Instalando o sistema 

Para instalar o sistema baixe-o do GitHub no endereço https://github.com/IFAMAZONAS/Locadora ou faça o clone em um repositório https://github.com/IFAMAZONAS/Locadora.git

Para este tutorial foi feito o download no link https://github.com/IFAMAZONAS/Locadora  e descompactado na no diretório C:\Users\IFAM\Documents\Locadora-master
![](https://github.com/IFAMAZONAS/EngenhariaSW/blob/master/Projeto%20Video%20Locadora/Imagens/imagem%209.png)
 
Após realizar o download execute os seguintes passos
1.	Pelo cmd entre no diretório que o sistema foi descompactado, no caso C:\Users\IFAM\Documents\Locadora-master
2.	Excetue o comando mvn install  aguarde o comando finalizar a tarefa de baixar as dependências do sistema. 
![](https://github.com/IFAMAZONAS/EngenhariaSW/blob/master/Projeto%20Video%20Locadora/Imagens/imagem10.png) 

Se tudo der certo será impresso na tela a seguinte mensagem  BUILD SUCCESS, observe que no diretório C:\Users\IFAM\Documents\Locadora-maste\target  foi criado um arquivo << Locadora-0-0-1-SNAPSHOT.jar >>
![](https://github.com/IFAMAZONAS/EngenhariaSW/blob/master/Projeto%20Video%20Locadora/Imagens/imagem11.png) 
Pelo cmd entre na pasta target e execute o comando java  –jar Locadora-0-0-1-SNAPSHOT.jar  e aguarde.
![](https://github.com/IFAMAZONAS/EngenhariaSW/blob/master/Projeto%20Video%20Locadora/Imagens/imagem12.png)
 O serviço será inicializado, se tudo der certo será apresentado a seguinte mensagem << Sistema Inicializado >>
![](https://github.com/IFAMAZONAS/EngenhariaSW/blob/master/Projeto%20Video%20Locadora/Imagens/imagem13.png)
Na primeira vez que o sistema ser inicializado deve-se executar os comandos de inicialização no banco, o script encontra-se neste [Link]([link](https://github.com/IFAMAZONAS/Locadora/blob/master/src/main/resources/static/Script%20Inicilalizacao.sql)),  este script deve ser executado manualmente do banco de dados. 

