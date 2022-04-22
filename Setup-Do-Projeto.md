# Opção 1: Laravel Sail

Requerimentos:
- [Docker](https://www.docker.com/get-started/)
- [WSL2](https://docs.microsoft.com/en-us/windows/wsl/install)
- [Git](https://www.atlassian.com/git/tutorials/install-git#linux)

Acesse a sua distro no WSL e utilize o comando abaixo para baixar o repositório do projeto e executar o script de instalação:
```bash
git clone https://github.com/kvn-alcantara/dense-ranking.git && cd dense-ranking && sh ./scripts/install-with-sail.sh
```

Execute o comando abaixo para popular o banco de dados:
```bash
./vendor/bin/sail artisan migrate:fresh --seed
```

Tudo pronto! Visite: http://localhost

***

# Opção 2 - Local

Requerimentos:
- [PHP >= 7.3](https://www.php.net/downloads)
- [MySQL](https://dev.mysql.com/downloads/mysql/)
- [Composer](https://getcomposer.org/download/)
- Se estiver no windows, vai precisar de um terminal decente. (Ex: [GitBash](https://git-scm.com/download/win))
- Descomente as linhas abaixo no arquivo `[diretorio_php]/php.ini`:
  - extension=fileinfo
  - extension=mbstring
  - extension=openssl
  - extension=pdo_mysql
  - extension=pdo_sqlite

Utilize o comando abaixo para baixar o repositório do projeto e executar o script de instalação:
```bash
git clone https://github.com/kvn-alcantara/dense-ranking.git && cd dense-ranking && sh ./scripts/install.sh
```

Crie um database chamado `dense-ranking` e altere as variáveis no arquivo `.env` para corresponder ao seu ambiente local.

Execute o comando abaixo para popular o banco de dados e subir o servidor local:
```bash
php artisan migrate:fresh --seed && php artisan serve
```

Tudo pronto! Visite: http://localhost:8000