quikstart docker

[Repositorio do Docker](/docker)

## Windows

Caso seu sistema operacional seja Windows, você deve observar a seguinte documentação para instalação do Docker:

[Instalar WSL](https://learn.microsoft.com/pt-br/windows/wsl/install).

[Instalar o Docker](https://docs.docker.com/desktop/install/windows-install/).

[crie uma conta gratuita no Docker Hub](https://hub.docker.com/signup)


## Linux

Caso seu sistema operacional seja Linux, você deve observar a seguinte documentação para instalação do Docker:


[Acesse para baixar o Docker Ubuntu](https://docs.docker.com/engine/install/ubuntu/).


Caso esteja utilizando outra distribuição Linux, é possível consultar no menu à esquerda da página outras distribuições possíveis para instalação do Docker.

Após instalar, execute o comando `sudo usermod -aG docker $USER` e reinicie sua sessão para utilizar o Docker. 

## Utilizando o Docker

# Comandos Docker Essenciais

| Comando                                   | Função Principal                                           | Observações                                                                                      |
|-------------------------------------------|------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| `docker ps`                               | Lista containers em execução                               | Use `-a` para listar todos (inclusive os parados).                                              |
| `docker container ls`                     | Igual ao `docker ps`                                       | Forma mais explícita, útil em scripts.                                                          |
| `docker images`                           | Lista imagens Docker armazenadas localmente                | Também mostra tamanho e tags.                                                                   |
| `docker pull <imagem>`                    | Baixa uma imagem do registry                               | Exemplo: `docker pull nginx`.                                                                   |
| `docker run <imagem>`                     | Cria e inicia um container a partir de uma imagem          | Pode adicionar flags, como `-d`, `-p`, `--name`.                                                |
| `docker run -d -P <imagem>`               | Roda em background e mapeia portas automaticamente         | Útil em aplicações que expõem portas padrão.                                                    |
| `docker exec -it <container> sh`          | Abre um shell interativo dentro do container               | Use `bash` se disponível, `sh` é mais universal.                                                |
| `docker stop <container>`                 | Para um container em execução                              | Não remove, apenas pausa/paralisa.                                                              |
| `docker start <container>`                | Inicia novamente um container parado                       | Útil depois de `docker stop`.                                                                   |
| `docker restart <container>`              | Reinicia um container                                     | Combina stop + start.                                                                           |
| `docker rm <container>`                   | Remove um container parado                                 | Para forçar: `docker rm -f <id>`.                                                               |
| `docker rmi <imagem>`                     | Remove uma imagem local                                   | Útil para liberar espaço.                                                                       |
| `docker logs <container>`                 | Mostra os logs do container                               | Use `-f` para seguir em tempo real.                                                             |
| `docker build -t <nome>:<tag> .`          | Cria uma imagem a partir de um Dockerfile                  | Exemplo: `docker build -t meuapp:1.0 .`                                                         |
| `docker tag <img_src> <img_dest>`         | Adiciona uma tag (nome/versão) a uma imagem               | Útil para publicar em registries.                                                              |
| `docker push <imagem>`                    | Envia a imagem para um registry                           | Requer login (`docker login`).                                                                  |
| `docker login`                            | Faz login em um registry                                  | Necessário para push.                                                                          |
| `docker volume ls`                        | Lista volumes locais                                      | Volumes armazenam dados persistentes.                                                           |
| `docker network ls`                       | Lista redes Docker                                        | Importante em aplicações compostas.                                                             |
| `docker compose up -d`                    | Sobe todos os serviços do `docker-compose.yml`             | `-d` roda em background.                                                                        |
| `docker compose down`                     | Para e remove containers e redes criados pelo Compose     | Limpa o ambiente criado pelo Compose.                                                           |

[Desvendando Docke - Alura](https://www.alura.com.br/artigos/desvendando-o-dockerfile)

