### Usando o Comando Docker

Usar o docker consiste em passar a ele uma cadeia de opções e comandos seguidos de argumentos. A sintaxe toma esta forma:

```sh
docker [option] [command] [arguments]
```

Para ver todos os subcomandos disponíveis, digite:
```sh
docker
```

Para visualizar as opções disponíveis para um comando específico, digite:
```sh
docker docker-subcommand --help
```

Para visualizar informações de sistema sobre o Docker, use:
```sh
docker info
```
### Trabalhando com Imagens do Docker

Os containers do Docker são construídos com imagens do Docker. Por padrão, o Docker puxa essas imagens do Docker Hub, um registro Docker gerido pelo Docker, a empresa por trás do projeto Docker. Qualquer um pode hospedar suas imagens do Docker no Docker Hub, então a maioria dos aplicativos e distribuições do Linux que você precisará terá imagens hospedadas lá.

Para verificar se você pode acessar e baixar imagens do Docker Hub, digite:
```sh
docker run hello-world
```

O resultado irá indicar que o Docker está funcionando corretamente:
```
Output
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
0e03bdcc26d7: Pull complete
Digest: sha256:6a65f928fb91fcfbc963f7aa6d57c8eeb426ad9a20c7ee045538ef34847f44f1
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

...

```

O Docker inicialmente não conseguiu encontrar a imagem hello-world localmente, então ele baixou a imagem do Docker Hub, que é o repositório padrão. Uma vez baixada a imagem, o Docker criou um container da imagem e executou o aplicativo no container, mostrando a mensagem.

Você pode procurar imagens disponíveis no Docker Hub usando o comando docker com o subcomando search. Por exemplo, para procurar a imagem do Ubuntu, digite:

```sh
docker search ubuntu
```
Filtros podem ser incluídos na pesquisa para refinar a busca:
```sh 
docker search --filter is-official=true ubuntu
```
OBS: No Docker Hub existem imagens oficiais e imagens 'criadas' por colaborações de usuários. Imagens não oficiais são imagens modificadas e com 'setups' definidos. 

O script irá vasculhar o Docker Hub e devolverá uma lista de todas as imagens cujo nome correspondam ao string de pesquisa. Neste caso, o resultado será similar a este:
```
Output
NAME                                                      DESCRIPTION                                     STARS               OFFICIAL            AUTOMATED
ubuntu                                                    Ubuntu is a Debian-based Linux operating sys…   10908               [OK]
dorowu/ubuntu-desktop-lxde-vnc                            Docker image to provide HTML5 VNC interface …   428                                     [OK]
rastasheep/ubuntu-sshd                                    Dockerized SSH service, built on top of offi…   244                                     [OK]
consol/ubuntu-xfce-vnc                                    Ubuntu container with "headless" VNC session…   218                                     [OK]
ubuntu-upstart                                            Upstart is an event-based replacement for th…   108                 [OK]
ansible/ubuntu14.04-ansible                               Ubuntu 14.04 LTS with
...

```

Na coluna OFICIAL, o OK indica uma imagem construída e suportada pela empresa por trás do projeto. Uma vez que você tenha identificado a imagem que você gostaria de usar, você pode baixá-la para seu computador usando o subcomando pull.

Execute o comando a seguir para baixar a imagem oficial ubuntu no seu computador:
```sh
docker pull ubuntu
```

Você verá o seguinte resultado:
```
Output
Using default tag: latest
latest: Pulling from library/ubuntu
d51af753c3d3: Pull complete
fc878cd0a91c: Pull complete
6154df8ff988: Pull complete
fee5db0ff82f: Pull complete
Digest: sha256:747d2dbbaaee995098c9792d99bd333c6783ce56150d1b11e333bbceed5c54d7
Status: Downloaded newer image for ubuntu:latest
docker.io/library/ubuntu:latest
```

Após o download de uma imagem, você pode então executar um container usando a imagem baixada com o subcomando run. Como você viu com o exemplo hello-world, caso uma imagem não tenha sido baixada quando o docker for executado com o subcomando run, o cliente do Docker irá primeiro baixar a imagem e então executar um container usando ele.

Para ver as imagens que foram baixadas no seu computador, digite:
```sh
docker images
```

O resultado se parecerá com o seguinte:
```
Output
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
ubuntu              latest              1d622ef86b13        3 weeks ago         73.9MB
hello-world         latest              bf756fb1ae65        4 months ago        13.3kB
```
Como você verá mais tarde neste tutorial, imagens que você usa para executar containers podem ser modificadas e usadas para gerar novas imagens, que podem então ser enviadas (pushed é o termo técnico) para o Docker Hub ou outros registros do Docker.

Vamos ver como executar containers mais detalhadamente.

### Executando um Container do Docker
O container hello-world que você executou no passo anterior é um exemplo de um container que executa e finaliza após emitir uma mensagem de teste. Os containers podem ser muito mais úteis do que isso, e eles podem ser interativos. Afinal, eles são semelhantes a máquinas virtuais, apenas mais fáceis de usar.

Como um exemplo, vamos executar um container usando a última imagem do Ubuntu. A combinação dos switches -i e -t dá a você um acesso de shell interativo no container:
```sh
docker run -it ubuntu
```


### Docker Manegement

Parar vários containers:
```sh
docker stop $(docker ps -aq)
```

Remover container:
```sh
docker container rm ID
```

Remover Vários containers:
```sh
docker container prune
```
Remover Imagem:
```sh
docker rmi imagem:versao
```

Remover Várias imagens:
```sh
docker image prune (-a)
```

Executar container parado:
```sh
docker container start 'container'
```

Executar bash de container:
```sh
docker exec -it 'container' /bin/bash
docker attach 'container'
```

Sair do container:
```sh
Ctrl+p Ctrl+q
```

Exportar container:
```sh
docker export 'container' | gzip > 'nome'.tar.gz
```

Importar container:
```sh
zcat 'nome'.tar.gz | docker import - 'novo-nome'
```

OBS: Containers importados são tratados como imagens


Exportar imagens: 
```sh
docker save 'imagem' | gzip -c > 'nome'.tar.gz
```
Importar imagens
```sh
load 'nome'.tar.gz
```
Copiar arquivo do host para container
```sh
docker cp 'arquivo' 'container':'destino'
```
Copiar arquivo do container para o host
```sh
docker cp 'container':'origem-do-arquivo' 'destino'
```

--

[Docker Install](https://github.com/marcelinokennedy/docker-dojo/wiki/Docker-Installation)

***
Créditos: Digital Ocean

[Como Instalar e Utilizar o Docker no Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04-pt)