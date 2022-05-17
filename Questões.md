# Questões

## Get all

Rota: http://localhost:3001/questaos<br> 
O endpoint retorna todos as questões cadastradas 

## Get by id

Rota: http://localhost:3001/questaos/{id} <br> 
id: {int - id da questão} <br>
O endpoint retorna a questão cadastrada com base no id 

## Delete by id
Rota: http://localhost:3001/questaos/deletar/{id} <br> 
id: {int - id da questão} <br>
O endpoint deleta a questão cadastrada com base no id  <br> 
Next feature: <br> 
Limitar o endpoint com um access token/ autenticação para garantir que o usuário fazendo a requisição tem as permissões necessárias para deletar uma
questão; 

Teste:<br> 
id: {int - id da questão} <br>

## Post
Rota: "http://localhost:3001/questaos/cadastrar"

id_question: {int id da questão},<br>
statement: { string enunciado da questão },<br>
option_a: { string alternativa a },<br>
option_b: { string alternativa b },<br>
option_c: { string alternativa c },<br>
option_d: { string alternativa d },<br>
option_e: { string alternativa e },<br>
right_option: { aceita "a,b,c,d,e" },<br>
evaluated: { true or false - indica se a questão foi aprovada por um professor  }<br>

## Path
Rota: http://localhost:3001/questaos/editar/{id} <br> 
Teste:<br> 
id: {int - id da questão} <br>
