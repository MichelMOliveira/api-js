# API de Transferências

Esta API permite realizar operações de registro, login, consulta de usuários e transferências de valores entre usuários. O objetivo é servir como base para aprendizado de testes e automação de APIs.

## Tecnologias
- Node.js
- Express
- Swagger (documentação)

## Instalação

1. Clone o repositório ou copie os arquivos para seu ambiente.
2. Instale as dependências:
   ```powershell
   npm install express swagger-ui-express
   ```

## Estrutura de Diretórios
```
controller/        # Rotas e lógica de entrada
service/           # Regras de negócio
model/             # Dados em memória
app.js             # Configuração da aplicação
server.js          # Inicialização do servidor
swagger.json       # Documentação Swagger
```

## Como executar

```powershell
node server.js
```
A API estará disponível em `http://localhost:3000`.

## Documentação Swagger

Acesse a documentação interativa em:
```
http://localhost:3000/api-docs
```

## Endpoints

- `POST /users/register` — Registro de usuário
- `POST /users/login` — Login de usuário
- `GET /users` — Listar usuários
- `POST /transfers` — Realizar transferência
- `GET /transfers` — Listar transferências

## Regras de Negócio
- Login exige usuário e senha.
- Não é permitido registrar usuários duplicados.
- Transferências para destinatários não favorecidos só podem ser realizadas se o valor for menor que R$ 5.000,00.

## Testes
Para testar com Supertest, importe o `app.js` em seu arquivo de teste sem executar o método `listen()`.

---

API criada para fins de estudo e automação de testes.
