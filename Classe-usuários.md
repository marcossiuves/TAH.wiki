# Usuários 

## Get all

Rota: http://localhost:3001/usuarios <br> 
O endpoint retorna todos os usuários cadastrados 

## Get by id

Rota: http://localhost:3001/usuarios/{id} <br> 
id: {id do usuário} <br>
O endpoint retorna o usuário cadastrado com base no id 

## Delete by id
Rota: http://localhost:3001/usuarios/deletar/{id} <br> 

O endpoint retorna o usuário cadastrado com base no id  <br> 
Next feature: <br> 
Limitar o endpoint com um access token/ autenticação para garantir que o usuário fazendo a requisição tem as permissões necessárias para deletar um 
usuário; 
Teste:<br> 
id: {id do usuário}<br> 

## Post
Rota: "http://localhost:3001/usuarios/cadastrar"
		
Teste:<br> 
id: {id do usuário},<br> 
registration: {numero da matricula},<br> 
password: {senha},<br> 
email: {email}<br> 

## Path
Rota: http://localhost:3001/usuarios/editar/{id} <br> 
Teste:<br> 

id: {id do usuário}<br> 

![Analise C4](https://user-images.githubusercontent.com/24908556/169924856-8416ab6f-c9e7-4aeb-9a82-7f810f45fd2d.png)
