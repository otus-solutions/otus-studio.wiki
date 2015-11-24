# Documentação de Endpoints


    Resource URL> studio/session/rest

    Response Format > JSON

## AdministrationUserResource

`/administration/users`

     method  |   path    | description
      GET    |  /fetch   | returns all users
      POST   |  /disable | disables all users in JSON
      POST   |  /enable  | enables all user in JSON
## AuthenticationResource

`authentication`

     method  |  path     | description
       POST   |  /login   | tries authenticate user and password in JSON
  
SystemConfigResource

PATH: /system

    method  |  path     | description
     POST   |  /config  | creates user and email sender
  
## UserResource

`/register`

     method  |  path                         | description
      POST   |  /user                        | creates user
      GET    |  /user/email/exists/{email}   | verifies if user exists by email