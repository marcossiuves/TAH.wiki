# Usuários 

## Get all

Rota: http://localhost:3001/usuarios <br> 
O endpoint retorna todos os usuários cadastrados 

## Get by id

Rota: http://localhost:3001/usuarios/{id} <br> 
id: {int - id do usuário} <br>
O endpoint retorna o usuário cadastrado com base no id 

## Delete by id
Rota: http://localhost:3001/usuarios/deletar/{id} <br> 
id: {int - id do usuário} <br>

O endpoint deleta o usuário cadastrado com base no id  <br> 
Next feature: <br> 

Limitar o endpoint com um access token/ autenticação para garantir que o usuário fazendo a requisição tem as permissões necessárias para deletar um 
usuário; 

Teste:<br> 
id: {int - id do usuário}<br> 

## Post
Rota: "http://localhost:3001/usuarios/cadastrar"
		
Teste:<br> 
id: {int - id do usuário},<br> 
registration: {int numero da matricula},<br> 
password: {string senha},<br> 
email: {string email}<br> 

## Path
Rota: http://localhost:3001/usuarios/editar/{id} <br> 
Teste:<br> 
id: {int - id do usuário}<br> 
