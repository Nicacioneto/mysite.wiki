# Tutorial de Empacotamento utilizando Docker


### Passos do Tutorial:

#### 1) Criação de um container de desenvolvimento utilizando apenas o Docker
#### 2) Criação e articulação de containers para implantação utilizando o Docker compose
#### 3) Container de demonstração registrado no Docker compose
#### 4) Boas práticas + otimização das imagens criadas


## Criação de um container de desenvolvimento utilizando apenas o Docker.

Docker: _"Docker é uma ferramenta que permite empacotar uma aplicação com todas as suas dependências em uma unidade padronizada para desenvolvimento de software.” [1]_


Primeiramente devemos instalar o docker. Podemos instalar executando o script para adicionar um repositório e instalar o pacote Docker:

`~$ Curl -sSL https://get.docker.com | sh`

Após instalar o docker podemos inicia-lo

`~$ /etc/init.d/docker start`

Vamos conferir se o Docker realmente está rodando

`~$ ps -ef | grep docker`

Alguns comandos uteis 

| Comando                                    | Função                                                                                                                                     |
|--------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| $ docker ps                                | Lista os containers em execução                                                                                                            |
| $ docker ps -a                             | Lista os containers em execução e os desligados                                                                                            |
| $ docker images                            | Lista as imagens no seu computador                                                                                                         |
| $ docker run -it nome_imagem               | Cria um container utilizando uma imagem existente ou se ela não estiver adicionada a sua listagem de imagens, ele procurará no docker hub. |
| $ docker stop/start nome_container         | Para o container ou inicia o containers                                                                                                    |
| $ docker pull nome_imagem                  | Baixa uma imagem em sua máquina                                                                                                            |
| $ docker push nome_imagem                  | Envia a imagem para repositório remoto do Docker Hub                                                                                       |
| $ docker rm/rmi nome_container/nome_imagem | Exclui container ou imagem                                                                                                                 |


Vamos verirficar se existe algum Container rodando 

`~$ docker ps`

Vamos verificar se existe alguma imagem baixada pelo docker

`~$ docker images`

Vamos criar um container do ubunto com o docker, e após o download da imagem, o docker irá executar o processo /bin/bash, que consiste em executar o terminal do ubuntu.

`~$ docker run -i -t ubuntu:16.04 /bin/bash`

Se esta imagem não existir no meu repositório local ele irá fazer o download desta imagem  do repositório do docker

Vamos agora comprovar que estamos em outra maquina

`~$ cat/etc/issue`

Vamos verificar os processos que estão sendo executados no meu container

`~$ ps ef`

Vamos sair do nosso container, permitindo que ele ainda continue rodando

`~$ ctrl p q`

Vamos agora voltar para o nosso container

`~$ docker attach 'container_id'`

OBS: digite docker ps e copie o container_id do seu container

Vamos começar a criar nosso ambiente de desenvolvimento instalando dependências de que necessitamos para executar nosso projeto

`~$ sudo apt-get update`
`~$ sudo apt-get install python3`
`~$ apt-get install python-pip`
`~$ pip3 install django`
`~$ pip3 install coverage`
`~$ pip3 install flake8`
`~$ pip3 install factory_boy`
`~$ sudo apt-get install git`
`~$ git clone https://github.com/Nicacioneto/mysite.git`
`~$ cd mysite`

Com isso, temos um ambiente pronto para executar este projeto. Vamos verificar as alterações que fizemos em nosso container. Saímos do container ctrl p q

`~$ docker diff 'container_id'`

Precisamos salvar nossas alterações, criando uma imagem com todas as dependências que instalamos.

`~$ git commit 'container_id' ambiente/ubuntu:1.0`

onde ambiente/ubuntu é o nome que escolhi dar para minha imagem e :1.0 é a versão da minha imagem

Podemos verificar que nossa imagem foi salva

`~$ docker images`

Como nossa imagem está salva podemos matar o nosso container, e sempre que quisermos, subir um container a partir da imagem que criamos

`~$ docker run -i -t ambiente/ubuntu:1.0 /bin/bash`



## Referências

[1] Aprendendo Docker. Disponível em https://s3.novatec.com.br/capitulos/capitulo-9788575224861.pdf



