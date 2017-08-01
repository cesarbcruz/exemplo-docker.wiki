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