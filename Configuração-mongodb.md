## Instruções para a configuração de autenticação.

### Ambiente que deve ser criado os usuários:

Para criar usuários é preciso subir o serviço do mongo, dessa maneira:

`mongod`

No mongo existe um banco já pré-definido na sua instalação que se chama admin, nele é realizado as configurações iniciais para criar o primeiro usuário, para isso devemos realizar os seguintes comandos:

_//acessa o banco admin_

`use admin`

#### Para criar um novo usuário:

Estando no banco admin digite o comando abaixo, substituindo os critério para o novo usuário:

`db.createUser({user:"login", pwd:"senha", roles:[ "Privilégio1", "Privilégio2" ] } )`

Os privilégio são chamados de _roles_ na documentação do mongodb, alguns deles são:

**dbOwner:** O proprietário do banco de dados pode executar qualquer ação administrativa no banco de dados.

**root:** Fornece acesso às operações e todos os recursos do banco de dados, incluindo privilégios de restauração.

_O primeiro usuário criado deve ter o poder de criar **usuários**, **bancos** e realizar configurações avançadas, por isso é importante utilizar roles com esse privilégio, recomenda-se utilizar a role **root**_

Também é possível criar usuários por base, como o exemplo:

`use meu_banco`

`db.createUser(`

    `{`

      `user: "login",`

      `pwd: "senha",`

      `roles: [`

         `{ role: "read", db: "meu_banco" }`

      `]`

    `}`

`)`

Mais informações sobre roles [aqui](https://docs.mongodb.org/manual/reference/built-in-roles/).

Mais informações e exemplo de como criar usuários [aqui](https://docs.mongodb.org/manual/reference/method/db.createUser/)
#### Realizando autenticação no terminal:

O mongodb só realiza autenticações de usuários quando ele esta rodando com o parâmetro _--auth_, dessa maneira:

`mongod --auth`

Nesse momento para executar qualquer comando é preciso se autenticar, seguindo esse exemplo:

`use admin `

`db.auth("login", "senha")`

Mais informações sobre autenticação no mongo [aqui](https://docs.mongodb.org/v3.0/reference/method/db.auth/#db.auth).

## Modelo utilizado hoje no banco

O primeiro usuário tem acesso a todos os recursos disponíveis do mongodb, todas as novas bases de dados criadas por ele vem com um usuário já pré-definido chamando **_admin_** esse usuário se utiliza a role **dbOwner**, assim como está na imagem abaixo o usuário **_admin_** tem privilégios somente para a base onde esta registrado.

![](http://s27.postimg.org/qtmtbgbgz/recommendedconfig_2.png)