# Projeto ProEdu - Treinamento da equipe

## Ferramentas para instalar

- Container [Docker](https://www.docker.com)
- Navegador web favorito
- Editor de código-fonte ou IDE favorito

## Passos antes de iniciar o treinamento

1. Instalar o Docker, Edito/IDE, e Git
2. Abrir um terminal (shell) e executar os comandos
  1. ```mkdir ~/proedu```
  2. ```cd ~/proedu```
  3. ```git clone https://github.com/proedu/dspace-minicurso-2016.git```
  4. ```docker pull proedu/dspace```
  5. ```docker run -it -p 8080:8080 --name dspace-minicurso --volumes /proedu:/home/user/proedu proedu/dspace bash```