# Tutorial de Empacotamento utilizando Docker


### Passos do Tutorial:

#### 1) Criação de um container de desenvolvimento utilizando apenas o Docker
#### 2) Criação e articulação de containers para implantação utilizando o Docker compose
#### 3) container de demonstração registrado no Docker compose
#### 4) Boas práticas + otimização das imagens criadas


## Criação de um container de desenvolvimento utilizando apenas o Docker.

Docker: _"Docker é uma ferramenta que permite empacotar uma aplicação com todas as suas dependências em uma unidade padronizada para desenvolvimento de software.” [1]_


Primeiramente devemos instalar o docker community edition. Podemos instalar facilmente executando o script para adicionar um repositório e instalar o pacote Docker:

`~$ Curl -sSL https://get.docker.com | sh`

Ou para os céticos, seguir a documentação oficial. Neste caso:

`$ sudo apt-get update`

Adicionando o repositório

`$ sudo apt-get install \`
    `apt-transport-https \`
    `ca-certificates \`
    `curl \`
    `software-properties-common`

Adicionando a chave official GPG do docker

`$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

Adicionando o repositório da versão estável para arquitetura amd64:

`$ sudo add-apt-repository \`
   `"deb [arch=amd64] https://download.docker.com/linux/ubuntu \`
   `$(lsb_release -cs) \`
   `"stable"`


Finalmente instalar o docker Community Edition:

`sudo apt-get install docker-ce`

Após instalado, para executar qualquer comando do docker você irá precisar utilizar o sudo, para remover este inconveniente. execute este comando:

`sudo usermod -aG docker nomedoseuusuario` onde nomedousuário seria seu usuário no SO mesmo.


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
| $ docker rmi image_id                      | Remove a imagem                                                                                                                            |
| $ docker run -it nome_imagem               | Cria um container utilizando uma imagem existente ou se ela não estiver adicionada a sua listagem de imagens, ele procurará no docker hub. |
| $ docker stop/start container_id           | Para o container ou inicia o containers                                                                                                    |
| $ docker exec container_id command         | Executa um comando dentro do container                                                                                                     |
| $ docker inspect container_id              | Mostra detalhes do container                                                                                                               |
| $ docker stats                             | Mostra quanto meu container está consumindo de CPU, Memória e Rede                                                                         |
| $ docker pull nome_imagem                  | Baixa uma imagem em sua máquina                                                                                                            |
| $ docker push nome_imagem                  | Envia a imagem para repositório remoto do Docker Hub                                                                                       |
| $ docker rm/rmi nome_container/nome_imagem | Exclui container ou imagem                                                                                                                 |
|                                            |                                                                                                                                            |


Vamos verirficar se existe algum container rodando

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



## Criação e articulação de containers para implantação utilizando o Docker compose

Para utilizar o docker compose, é necessário ter o docker engine instalado, no nosso caso, já instalamos o docker community edition, e necessitamos apenas instalar o docker compose.

Link do binário https://github.com/docker/compose/releases

Para instalar a última release disponível

`$ curl -L https://github.com/docker/compose/releases/download/1.14.0/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose`


Configure o nível de acesso

`chmod +x /usr/local/bin/docker-compose`

OBS: Necessita de permissão de root para instalar, então provavelmente só o sudo não será suficiente.

Também é possível instalar via pip (Muito mais Fácil, utilize o virtualenv para evitar problemas)

`$ pip install docker-compose`

Vamos verificar se o docker-compose está instalado corretamente:

`$ docker-compose --version`

Agora que já instalamos o docker compose vamos criar os arquivos necessários para automatizar a criação de nossas imagens. Entre no diretório do projeto

`$ cd mysite`

Para prover um container com o docker compose, precisamos criar um Dockerfile, através deste arquivo nossa imagem será construída.

`$ touch DockerFile`

Neste arquivo iremos colocar as seguintes instruções:


`FROM python:3`

`ADD . /code`

`WORKDIR /code`

`RUN pip install django\`

              `coverage\`

                `flake8\`

           `factory_boy\`

`CMD python3 manage.py runserver`


O que fizemos:

* Definimos que nossa imagem irá iniciar com python3.4 instalado
* Adicionamos o diretório code dentro de nossa imagem
* Setamos o diretório de trabalho code
* Instalamos as dependências necessárias para executar nosso projeto
* Definimos um comando inicial para o container

Definiremos agora os serviços do docker compose no arquivo docker-compose.yml. Vamos esclarecer alguns parâmetros que podem ser colocados no docker-compose.yml:


| Parâmetro                                    | Função                                                                                                                                     |
|--------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
|build | Indica o caminho para o nosso Dockerfile|
|command| Indica um comando para ser executado no container|
|name | Indica um comando para ser executado no container |
|dns | Indica o dns server |
|dns_search | Define um search domain para o container |
|dockerfile | Especifica um Dockerfile com nome diferente, um dockerfile alternativo |
|env_file | Especifica um arquivo com variáveis de ambiente |
|environment | Adiciona variáveis de ambiente |
| expose | Expõe a porta do container|
| external_link | Linka containers que não estão especificados no dockerfile atual|
| extra_host | Adiciona uma entrada no /etc/hosts do container|
| image | Indica uma imagem para ser utilizada no nosso container, podemos setar a imagem com o build do Dockerfile, ou uma imagem com o parâmetro image|
| labels | Adiciona metadados ao container|
| links | Linka container atual com outros containers que estão dentro do docker-compose|
| log_drive | Indica o formato de log que queremos utilizar|
| net | Modo de uso da rede|
| ports | Expõe a porta do container e a porta do host|
| volumes | Monta volumes dentro do container|
| volumes_from | Monta volumes através de outro container|

Vamos criar o nosso docker-compose.yml:

`$ touch docker-compose.yml`

Vamos adicionar as seguintes linhas:

`version: '3'`

`services:`

  `db:`

    `image: postgres`

  `web:`

    `build: .`

    `command: python3 manage.py runserver 0.0.0.0:8000`

    `volumes:`

      `- .:/code`

    `ports:`

      `- "8000:8000"`

    `depends_on:`

      `- db`

Neste caso, irei utilizar o banco postgre para meu projeto, então se você está utilizando outro banco em seu projeto django, você deve adicionar as seguintes linhas em seu arquivo settings.py.

`DATABASES = {`

    `'default': {`

        `'ENGINE': 'django.db.backends.postgresql',`

        `'NAME': 'postgres',`

        `'USER': 'postgres',`

        `'HOST': 'db',`

        `'PORT': 5432,`
    `}`
`}`

Após a realização das configurações, iremos subir a nossa aplicação

`$ docker-compose up`

Entramos no link http://0.0.0.0:8000/ e verificamos que nossa aplicação está funcionando. Para para a execução do container digite:

`docker-compose down`

## container de demonstração registrado no Docker compose

Para executar a aplicação:

`$ git clone https://github.com/Nicacioneto/mysite.git`

Entre na pasta do projeto e digite

`$ docker-compose up`

link do container criado https://github.com/Nicacioneto/mysite/blob/master/docker-compose.yml
link do Dockerfile https://github.com/Nicacioneto/mysite/blob/master/Dockerfile

Podemos disponibilizar e compartilhar a nossa imagem no dockerHUB, o dockerhub é site que permite que você crie repositórios de forma similar ao github, porém nesses repositórios você irá colocar suas imagens. Para colocar sua imagem primeiramente você deve criar uma conta acessando o link https://hub.docker.com/.

Após isso siga o tutorial de criação de repositório https://docs.docker.com/docker-hub/repos/#creating-a-new-repository-on-docker-hub

Uma funcionalidade mais interessante é a integração com o github para a geração de build automatizada. Desta forma o dockerhub irá buscar automaticamente seus Dockerfiles em seu repositório github e irá construir automaticamente suas imagens. Desta forma, além de compartilhar suas imagens, você estará certificando que eslas estão funcionando corretamente. Então se algum usuário quiser baixar sua imagem, ele irá ver antecipadamente que a build dela está passando, ou seja ela está funcionando corretamente.

Para exemplificar esta funcionalidade eu criei um repositório no dockerhub e ativei a build automatizada a partir do repositório github.

https://hub.docker.com/r/nicacioneto/mysite/builds/



## Referências

[1] Aprendendo Docker. Disponível em https://s3.novatec.com.br/capitulos/capitulo-9788575224861.pdf
[2] Documentação Oficial. Disponível em https://docs.docker.com/compose/install/
