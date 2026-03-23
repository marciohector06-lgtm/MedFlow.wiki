# API MedFlow

**Como rodar o projeto:**
1. `docker-compose up -d` (Sobe o banco no Docker)
2. `npm install` (Baixa os pacotes)
3. `node server.js` (Roda a API na porta 3333)
4. `npx prisma db push` (Cria as tabelas para um container vazio)

---

## Rotas (http://localhost:3333)

### Usuários
* `GET /usuarios` - Lista todo mundo
* `POST /usuarios` - Cadastra. Body: { "nome", "email", "senha", "cargo" }

### Pacientes
* `GET /pacientes` - Lista pacientes
* `POST /pacientes` - Cadastra. Body: { "nome", "cpf", "telefone" }

### Procedimentos
* `POST /procedimentos` - Cadastra serviço. Body: { "nome", "tempo_estimado" }

### Atendimentos
* `GET /atendimentos` - Puxa a fila (já vem com os dados cruzados)
* `POST /atendimentos` - Abre a ficha. Body: { "tipo", "prioridade", "paciente_id", "procedimento_id" }
* `PUT /atendimentos/:id` - Médico puxa a ficha. Body: { "medico_id", "status" }

---

## Avisos Importantes (Leiam antes de codar!)

* Formato dos Dados: Todas as requisições POST e PUT precisam ter o cabeçalho configurado como Content-Type: application/json.
* Regra do Banco de Dados: Não tentem criar um atendimento com o ID de um paciente ou procedimento que não existe. O banco é relacional e blindado, ele vai barrar a requisição. Cadastrem o paciente e o serviço primeiro.
* Para a Integração do WhatsApp: Quando forem disparar a mensagem, usem a rota GET /atendimentos. O JSON de resposta já faz o JOIN automático e traz o telefone e o nome do paciente embutidos dentro do objeto. É só capturar e disparar.
* Deu erro? Se o servidor não subir ou der erro de conexão com o Prisma, verifiquem se o Docker de vocês está realmente rodando a imagem do PostgreSQL.