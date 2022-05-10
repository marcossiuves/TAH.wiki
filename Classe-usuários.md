# Usuários 

## Get all

Rota: http://localhost:3001/usuarios </br> 
O endpoint retorna todos os usuários cadastrados 

## Get by id

Rota: http://localhost:3001/usuarios/{id} 
O endpoint retorna o usuário cadastrado com base no id 

## Delete by id
Rota: http://localhost:3001/usuarios/deletar/{id}

O endpoint retorna o usuário cadastrado com base no id 
Next feature: 
Limitar o endpoint com um access token/ autenticação para garantir que o usuário fazendo a requisição tem as permissões necessárias para deletar um 
usuário; 

## Post
Rota: "http://localhost:3001/usuarios/cadastrar"
		
Para testar: 
id_user: {id},
registration: {numero da matricula},
password: {senha},
email: {email}

## Path
Rota: http://localhost:3001/usuarios/editar/{id}
