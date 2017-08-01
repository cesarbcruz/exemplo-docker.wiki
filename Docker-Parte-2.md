### Como acessar o container em execução:
sudo docker exec -i -t blog-alura bash
ou
sudo docker run -it blog-alura bash

### Comando para listar todos os container independente do estado:
sudo docker ps -a

### Comando para remover um container:
sudo docker rm <id>
exemplo: sudo docker rm 4aecbea50702
ou
sudo docker rm <name>
exemplo: sudo docker rm distracted_swanson

### Comando para remover todos os containers, logado como root no terminal:
docker rm $(docker ps -q -a) -f

### Comando para remover imagens:
sudo docker rmi <IMAGE_ID>
exemplo: sudo docker rmi 14f60031763d

### Comando para criar uma nova imagem "fork" a partir de uma imagem existente:
1. docker run -it ubuntu bash
2. apt-get update && apt-get install -y apache2
3. docker commit -m "instalação do apache" [nome ou id do container] [imagem]/apache
4. docker images

### Criando um container para a nova imagem criada, mas agora mapeando a porta 8080 local para apontar para a porta 80 da imagem:
docker run -it -p 8080:80 ubuntu/apache bash

### Executando o apache no container:
apachectl start

### Agora basta acessar a url no browser da sua maquina:
http://localhost:8080 