# ✅ TodoList com Node.js e Mongoose

[![Testes](https://github.com/LeonardoCarrilho/todolist-mongoose/actions/workflows/ci.yml/badge.svg)](https://github.com/LeonardoCarrilho/todolist-mongoose/actions/workflows/ci.yml)

Lista de tarefas com várias listas personalizadas, feita com **Node.js, Express, EJS, MongoDB e Mongoose**.

🔗 **Ao vivo:** https://todolist-mongoose.vercel.app

## Funcionalidades
- Lista padrão "hoje" criada com itens de boas-vindas
- Adicionar, concluir e excluir tarefas
- Listas personalizadas pela URL com **parâmetros de rota** (`/compras-do-mes`, `/trabalho`...)
- Itens como subdocumentos do Mongoose; exclusão com `$pull`
- Testes de integração com banco em memória (`mongodb-memory-server`)

## Como rodar
Precisa de um MongoDB local ou no Atlas.
```bash
npm install
MONGODB_URI="mongodb://127.0.0.1:27017/todolist" npm start
```
Acesse http://localhost:3000

Testes (não precisam de MongoDB instalado): `npm test`

## Variáveis de ambiente
Veja `.env.example`: `MONGODB_URI` (obrigatória para rodar fora dos testes). Os testes rodam a cada push no GitHub Actions.

## Limitações conhecidas
- Sem contas de usuário: as listas são públicas e qualquer pessoa com a URL pode alterá-las.
- Não é possível renomear nem reordenar tarefas.

Projeto do módulo 40 do curso Full Stack Turbo (TipsCode).

## Deploy na Vercel
O arquivo `vercel.json` e a pasta `api/` fazem o projeto rodar como função serverless na Vercel. Na Vercel, configure `MONGODB_URI` (MongoDB Atlas) nas variáveis de ambiente do projeto.
