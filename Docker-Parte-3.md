### Criar um arquivo DockerFile de exemplo:
FROM ubuntu
RUN apt-get update && apt-get install -y apache2
EXPOSE 80
CMD ["/usr/sbin/apache2ctl", "-D", "FOREGROUND"]

### Criar uma imagem com DockerFile, o comando deverá ser executado no mesmo diretório do arquivo DockerFile
docker build -t ubuntu/apache .

### Criando um container com essa nova imagem
sudo docker run -d -p 80:80 ubuntu/apache

### Depois disso é so acessar o ip localhost no browser para verificar se o container subiu corretamente e o serviço apache está em execução.