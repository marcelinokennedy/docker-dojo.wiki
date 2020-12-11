# Docker Notations



### Parar vários containers:
docker stop $(docker ps -aq)

### Remover container:
docker container rm ID

### Vários containers:
docker container prune


### Remover Imagem:
docker rmi imagem:versao

### Várias imagens:
docker image prune (-a)


### Executar container parado:
docker container start 'container'

### Executar bash de container:
docker exec -it 'container' /bin/bash

docker attach 'container'

### Sair do container:
Ctrl+p Ctrl+q

### Exportar container:
docker export 'container' | gzip > 'nome'.tar.gz

### Importar container:
zcat 'nome'.tar.gz | docker import - 'novo-nome'

OBS: Containers importados são tratados como imagens


### Exportar imagens: 
docker save 'imagem' | gzip -c > 'nome'.tar.gz

### Importar imagens
load 'nome'.tar.gz


