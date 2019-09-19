# Endpoint
Os requests devem ser feitos através da API rest do JogoTrivia. Todos as URLs da API começam com ```/rest/```.

# UsuarioService
## Cadastrar Usuario
* **Endpoint:** ```/usuarioService```
* **Método:** ```POST```
### Parâmetros

* Objeto JSON do usuário
```JSON
{
    "nome": "GandalfTehGrey",
    "hashSenha": "th3Sh1re",
    "email": "gendelf@jogotrivia.trivia"
}
```
|Parâmetro|Obrigatório|Padrão|Observação|
|-|-|-|-|
|nome|Sim|||
|hashSenha|Sim||Apesar do nome do campo ser **hash**Senha, o conteúdo deve ser enviado em plain text.|
|email|Sim|||

### Respostas
* ```202 ACCEPTED``` Sucesso
```JSON
{
    "id": 18,
    "nome": "GandalfTehGrey",
    "email": "gendelf@jogotrivia.trivia",
    "dataCadastro": 1568562701089,
    "ativo": true
}
```
* ```400 BAD REQUEST``` Nome nulo ou vazio
```JSON
Nome inválido
```
* ```400 BAD REQUEST``` E-mail inválido
```JSON
E-mail inválido
```
* ```400 BAD REQUEST``` Usuário já cadastrado
```JSON
Usuario já cadastrado
```

## Atualizar Usuario
* **Endpoint:** ```/usuarioService```
* **Método:** ```PUT```
### Parâmetros

* Objeto JSON do usuário
```JSON
{
    "id": 18,
    "nome": "GandalfTehGrey",
    "hashSenha": "th3Sh1re2",
    "email": "gendelf@jogotrivia.trivia",
    "ativo": true
}
```
|Parâmetro|Obrigatório|Padrão|Observação|
|-|-|-|-|
|id|Sim|||
|nome|Sim|||
|hashSenha|Sim||Apesar do nome do campo ser **hash**Senha, o conteúdo deve ser enviado em plain text.|
|email|Sim|||
|ativo|Não|```false```||

### Respostas
* ```202 ACCEPTED``` Sucesso
```JSON
{
    "id": 18,
    "nome": "GandalfTehGrey",
    "email": "gendelf@jogotrivia.trivia",
    "dataCadastro": 1568562701089,
    "ativo": true
}
```
* ```400 BAD REQUEST``` ID inexistente
```JSON
Usuário não encontrado
```
* ```400 BAD REQUEST``` Nome nulo ou vazio
```JSON
Nome inválido
```
* ```400 BAD REQUEST``` E-mail inválido
```JSON
E-mail inválido
```

## Autenticar Usuario
* **Endpoint:** ```/usuarioService/autenticar```
* **Método:** ```POST```
### Parâmetros

* Objeto JSON do usuário
```JSON
{
    "hashSenha": "th3Sh1re",
    "email": "gendelf@jogotrivia.trivia"
}
```
|Parâmetro|Obrigatório|Padrão|Observação|
|-|-|-|-|
|hashSenha|Sim||Apesar do nome do campo ser **hash**Senha, o conteúdo deve ser enviado em plain text.|
|email|Sim|||

### Respostas
* ```202 ACCEPTED``` Sucesso
```JSON
{
    "usuario": {
        "id": 18,
        "nome": "GandalfTehGrey",
        "email": "gendelf@jogotrivia.trivia",
        "dataCadastro": 1568562701089,
        "ativo": true
    },
    "token": "sfs46lrmj922hpl0bfmfslq1ad",
    "dataCriacao": 1568776630979,
    "dataExpiracao": 1568863030979
}
```
* ```401 UNAUTHORISED``` E-mail não encontrado ou senha incorreta
```JSON
Usuário ou senha incorretos
```

# QuestaoService
## Cadastrar Questão
* **Endpoint:** ```/questaoService```
* **Método:** ```POST```
### Parâmetros

* Objeto JSON da Questão, incluindo as opções
```JSON
{
    "textoPergunta": "Quantos cocos uma andorinha carrega?",
    "tempoDisponivel": 10,
    "opcoes": [
        {
            "texto": "1",
            "removivel": false
        },
        {
            "texto": "0",
            "removivel": true
        },
        {
            "texto": "Europeias ou americanas?",
            "removivel": false,
            "correta":true
        },
        {
            "texto": "Guarapari Búzios",
            "removivel": true
        }
    ]
}
```
* Questão

|Parâmetro|Obrigatório|Padrão|Observação|
|-|-|-|-|
|textoPergunta|Sim|||
| tempoDisponivel |Sim||Em segundos|
| opcoes| Sim||Conjunto de 4 opções. Apenas uma delas deve ter o atributo ```correta: true```|

* Opção

|Parâmetro|Obrigatório|Padrão|Observação|
|-|-|-|-|
|texto|Sim||
| removivel |Não|```false```|Identifica se a opção deve ser ocultada caso a ajuda *bomba* seja utilizada.|
| correta |Não|```false```|Identifica se é uma opção correta.|

### Respostas
* ```202 ACCEPTED``` Sucesso
```JSON
{
    "id": 1,
    "textoPergunta": "Quantos cocos uma andorinha carrega?",
    "tempoDisponivel": 10,
    "tempoBonus": 5,
    "opcoes": [
        {
            "id": 2,
            "texto": "1",
            "removivel": false,
            "correta": false
        },
        {
            "id": 3,
            "texto": "0",
            "removivel": true,
            "correta": false
        },
        {
            "id": 4,
            "texto": "Europeias ou americanas?",
            "removivel": false,
            "correta": true
        },
        {
            "id": 5,
            "texto": "Guarapari Búzios",
            "removivel": true,
            "correta": false
        }
    ],
    "qtdOpcoesRemoviveis": 2,
    "opcaoCorreta": {
        "id": 4,
        "texto": "Europeias ou americanas?",
        "removivel": false,
        "correta": true
    }
}
```
* ```400 BAD REQUEST``` A questão tem mais de 1 opção correta
```JSON
A questão só pode ter 1 opção correta
```
* ```400 BAD REQUEST``` A questão tem 0 opções corretas
```JSON
A questão precisa ter uma opção correta
```
* ```400 BAD REQUEST``` Tem número de opções diferente de 4
```JSON
A questão precisa ter 4 opções
```