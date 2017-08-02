### Criar um arquivo DockerFile de exemplo:
FROM ubuntu
RUN apt-get update && apt-get install -y apache2

### Criar uma imagem com DockerFile, o comando deverá ser executado no mesmo diretório do arquivo DockerFile
docker build -t ubuntu/apache .