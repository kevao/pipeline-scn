# UNCISAL — Página Estática em Container

## Visão Geral
Repositório da disciplina **Servidores e Computação em Nuvem** (UNCISAL).

Objetivo: servir uma página web estática dentro de um container Docker. Ao dar push em `main`, o CI/CD reconstrói a imagem e atualiza a instância em um Portainer.

## Ferramentas utilizadas:

- Gitea — para simular um GitHub local 
- Portainer — para administrar os containers.
- Postgres — como banco do Gitea
- Registry — para registro das imagens geradas.
- Act Runner — como base do runner dos jobs CI/CD.
- nginx — como base para servir a página web.

## Arquivos/diretórios principais:

- `docker-compose.yml` — ferramentas que vão auxiliar na tarefa.
- `Dockerfile` (raiz) — imagem da aplicação estática (um nginx bem básica servindo um html estático com uma imagem).
- `public/` — conteúdo do "site" que vai ser servido.
- `runner/Dockerfile` — Dockerfile auxiliar do runner com algumas libs instaladas.
- **`gitea\workflows\ci.yml`** - onde realmente irá acontecer todo o processo de CI/CD.

## Fluxo:

- Copie o conteúdo de .env.example para .env (mude os valores das con)
- Rode o `docker compose up` para subir todos os containers.
- Acesse o Gitea, faça a instalação e crie o seu repositório.
- Vá nas configurações do Gitea e copie a chave de registro de runners para seu .env (suba novamente o container do runner para que ele grave a chave de ambiente nele)
- Entre no Portainer, no ambiente `local` e crie uma stack com nome de `web-scn`. Copie o conteúdo do `.portainer/docker-compose-web.yml ` para utilizar nessa stack.
- Grave a chave de API do Portainer no seu .env também.
- Suba seus commits para a branch main do repositório e veja a mágica acontecer.
