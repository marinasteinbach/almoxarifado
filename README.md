## Tecnologias

- **Backend:** Node.js, Express, TypeScript, Prisma ORM
- **Banco de dados:** PostgreSQL
- **Frontend:** React, TypeScript, Vite
- **Controle de versao:** Git e GitHub

## Como rodar

Pre-requisitos: Node.js 20+ e PostgreSQL instalado.

1. Crie um banco chamado `almoxarifado` no PostgreSQL.
2. Em `api/`, copie o arquivo `.env.example` para `.env` e ajuste a senha.
3. Backend:
```
cd api
npm install
npx prisma migrate dev
npm run dev
```
4. Frontend (em outro terminal):
```
cd web
npm install
npm run dev
```

## Funcionalidades

- Cadastro, listagem, edicao e remocao de ferramentas
- Filtro por status
- Validacao de dados na API
- Persistencia em banco relacional
