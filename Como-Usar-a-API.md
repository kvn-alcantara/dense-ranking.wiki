## Cliente HTTP

Para fazer requisições a API, basta utilizar algum cliente HTTP como [Postman](https://www.postman.com/downloads/), existe um arquivo `postman_collection` na raiz do projeto, ele pode ser usado para importar a coleção com todos os endpoints e autenticação da API ja definidos.

## Usuários

Após executar os seeds do banco, deve existir alguns jogadores e o seguinte usuário admin:
```json
"email": "kevin@gmail.com",
"password": "secret"
```
Voce deve usar esse usuário para criar jogos e se quiser, criar novos jogadores no endpoint register.

> Somente o admin pode criar e alterar informações referentes aos jogos e fazer alterações em scores. O jogador pode cadastrar e remover seu score em qualquer jogo mas não pode alterar o valor do mesmo.

## Endpoints

> Todas as rotas exceto login e register são autenticadas e devem possuir o header `Authorization: Bearer <token>`

### Authentication

| Método | URI                     | Descrição                                |
|--------|-------------------------|------------------------------------------|
| POST   | api/register            | Registra novos jogadores                 |
| POST   | api/login               | Autentica o usuário com email e senha    |
| POST   | api/logout              | Remove a sessão do usuário               |

### Games

| Método | URI                     | Descrição                      |
|--------|-------------------------|--------------------------------|
| GET    | api/games               | Pegar todos os jogos           |
| POST   | api/games               | Criar jogo                     |
| PUT    | api/games/{id}          | Alterar dados de um jogo       |
| DELETE | api/games/{id}          | Remover jogo                   |

### Scores

| Método | URI                        | Descrição                                 |
|--------|----------------------------|-------------------------------------------|
| GET    | api/games/{game_id}/scores | Pegar todos os scores de determinado jogo |
| POST   | api/games/{game_id}/scores | Criar score para um determinado jogo      |
| PUT    | api/scores/{id}            | Alterar dados de um score                 |
| DELETE | api/scores/{id}            | Remover score                             |

## Testes

Para rodas os testes, execute um dos seguintes comandos:

```bash
./vendor/bin/sail artisan test # Sail
```

```bash
php artisan test # Local
```
