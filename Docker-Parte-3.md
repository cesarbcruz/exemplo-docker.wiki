### Criar um arquivo DockerFile de exemplo:
FROM ubuntu
RUN apt-get update && apt-get install -y apache2

### Criar uma imagem com DockerFile, o comando deve ser executado na mesma pasta do arquivo dockerfile:
docker build -t ubuntu/apache .