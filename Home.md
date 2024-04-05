# caderno PHP e banco de dados do pisquinha

## Tutorial 1:Ola mundo php
* tópicos:
* Baixar e instalar o XAAMP
https://www.apachefriends.org/pt_br/download.html.
* Rodar o apache e o mySQL
Logo quando instalar va ao seu c: procure a pasta xampp,
dentro dela arraste ate o final e ache o xampp control,
ira abrir uma aba e clique em apache e mySQL.
* Criar o index.php no VScode
|Entre na seus arquivos va em download e crie a pasta php,
Entre no seu VScode arraste a pasta para dentro dele
e crie o index.php.
* Criar um arquivo basico HTML:5
Logo depois de criar o index entre nele e digite html:5
logo a base do site sera criada.
* Inserir a tag PHP
Quando criado abaixo do body digite:
<?php ?>.
* Inserir o comando echo* * 
no meio do <?php voce coloca o echo e o nome do comando.

## Tutorial 2: Como criar uma conexão entre o banco de dados mysql e uma página php
Passo a passo para criar uma conexão entre um banco de dados mysql e uma página php:

Tópicos:

Execute o tutorial 1 e faça uma pequena alteração no comando abaixo:

Inserir comando ECHO

Abaixo da tag "<?php" você escreve o comando "echo" vai abrir aspas, e escreva o que deseja e fechar aspas. Depois coloque um ponto final e escreva "
" e coloque ponto e vírgula.

Digitar o nome das variáveis
Dentro do <?php, faça dessa maneira: $servidor = "nome do arquivo" ; $usuario = "nome do usuário" ; $senha = "a senha" ; $nomedb = "nome do banco de dados" ; Sempre coloque ponto e vírgula após as aspas.

Digitar a maneira que a conexão será estabelecida
Para isso, dê um espaço e escreva exatamente dessa forma:

$conn = new mysqli ($servidor, $usuario, $senha, $nomedb);

if ($conn->connect_error) { die ("Conecao falhou: " . $ conn ->connect_error) ; } echo"Conectado ao banco de dados" . "
" ;

Colocar a pasta no lugar certo
Coloque a sua pasta no arquivo chamado "htdocs" e depois digite "https://localhost/". Troque o "localhost" pelo nome da sua pasta. Se tudo estiver certo, aparecerá a mensagem "Conectado ao banco de dados".

## Tutorial 3
Tópicos:
Inicie a conexão como você fez no tutorial 2;
Abra o VSCode e abaixo da conexão, escreva esses códigos:
$sql = "SELECT * FROM agenda"; $result = $conn->query($sql);

if ($result->num_rows > 0) { // output data of each row while($row = $result->fetch_assoc()) { echo "id: " . $row["id"]. " - Name: " . $row["nome"]. " " . $row["sobrenome"]. " "; } } else { echo "0 results"; } $conn->close(); ?>

Agora teste no "localhost".
