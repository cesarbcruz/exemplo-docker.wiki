Exemplo prático de utilização do Docker: Instalação do WordPress + Mysql

### Pré requisito:
Possuir o docker instalado, verifique as instruções no link: https://docs.docker.com/engine/installation/

### Iniciar o docker:
sudo service docker start

### Obter a imagem do mysql:
sudo docker pull mysql

### Para vermos tais imagens das quais fizemos download, fazemos no Terminal:
sudo docker images

### Para criarmos um container com a imagem mysql:
sudo docker run --name database -e MYSQL_ROOT_PASSWORD=teste123 -d mysql

### Com o comando abaixo podemos observar o container que acabamos de criar:
sudo docker ps

### Precisamos fazer o mesmo para o WordPress, mas faremos de uma forma direta, sem usar o pull. Simplesmente se a imagem não existir no sistema, o Docker fará automaticamente o download:
docker run --name blog-alura --link database:mysql -e WORDPRESS_DB_PASSWORD=teste123 -p 80:80 -d wordpress

* A opção --link serve para estabelecer uma conexão do nosso container, o qual vai criar o blog no WordPress, com o banco de dados. Passamos o nome do banco de dados (database):o nome fantasia (mysql)
* Da mesma forma que passamos uma senha para o container do MySQL, pasaremos a mesma aqui para -e WORDPRESS_DB_PASSWORD
* Queremos que o container rode na porta 80 do servidor, então fazemos -p 80:80. A primeira é a porta da máquina local e a segunda a do container. Dentro do container do WordPress vai existir um Web Server do Apache.

### O blog já foi criado e já está funcionando! Vamos verificar isso pelo navegador, fugindo um pouco do Docker. Escrevemos o ip da máquina local e a opção de lingua do WordPress aparece para nós:

