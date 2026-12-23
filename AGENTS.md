# Present: guia para agentes

Sistema de chamada acadêmica com validação de presença por geolocalização. O professor abre a chamada, o aluno faz check-in pelo celular e o backend confere a distância entre os dois. Fora do raio, o aluno pede presença manual e o professor aprova.

Este arquivo é o ponto de entrada. Leia o documento da área em que for mexer:

| Documento | Leia quando for |
|---|---|
| [docs/arquitetura.md](docs/arquitetura.md) | Entender camadas, autenticação e fluxos de ponta a ponta |
| [docs/regras-de-negocio.md](docs/regras-de-negocio.md) | Mexer em chamada, check-in, matrícula, convite ou frequência |
| [docs/api.md](docs/api.md) | Criar, alterar ou consumir um endpoint |
| [docs/banco-de-dados.md](docs/banco-de-dados.md) | Escrever SQL ou mudar o schema |
| [docs/frontend.md](docs/frontend.md) | Mexer em telas, componentes, estilos ou PWA |
| [docs/pontos-de-atencao.md](docs/pontos-de-atencao.md) | Investigar um bug ou antes de reutilizar código existente |

O [README.md](README.md) cobre produto, pesquisa com usuários e modelo de negócio.

## Estrutura

```
backend/    API REST: Express 5, TypeScript, mysql2 (SQL direto, sem ORM), Zod, JWT
frontend/   SPA/PWA: React 19 em JavaScript (JSX), Vite 8, Tailwind CSS 4, React Router 7
database/   present_db.sql, o schema aplicado pelo backend ao iniciar
docs/       documentação técnica
```

São dois pacotes npm independentes. Não há `package.json` na raiz: rode os comandos dentro de `backend/` ou `frontend/`.

## Comandos

| Onde | Comando | O que faz |
|---|---|---|
| `backend/` | `npm run dev` | API em `http://localhost:8800`, com reload |
| `backend/` | `npm start` | API sem reload (também roda via `tsx`; não há build) |
| `backend/` | `npx tsc --noEmit` | Checagem de tipos (não há script npm para isso) |
| `frontend/` | `npm run dev` | App em `http://localhost:3000`; abre o navegador |
| `frontend/` | `npm run build` | Build de produção |
| `frontend/` | `npm run lint` | ESLint |

Antes da primeira execução, copie `.env.example` para `.env` em cada pacote e rode `npm install`. O backend exige um MySQL 8 acessível e `JWT_ACCESS_SECRET` com pelo menos 16 caracteres.

## Como verificar uma mudança

Não existem testes automatizados nem CI. Use:

1. Backend: `npx tsc --noEmit` deve passar sem erros.
2. Frontend: `npm run build` deve passar.
3. Frontend: `npm run lint` **já falha** hoje, com 8 erros e 4 avisos (12/2026). Não introduza novos.
4. Teste o fluxo afetado com o app rodando. O GPS só funciona em `localhost` ou HTTPS; simule a posição pelas ferramentas de desenvolvedor do navegador.

## Convenções

- **Idioma:** textos de interface, mensagens de erro, tabelas e colunas em português. Funções e variáveis em inglês, com termos do domínio em português (`turmaId`, `chamadaId`, `alunoId`).
- **Commits:** em português, com prefixo `feat:`, `fix:`, `refactor:` ou `docs:`.
- **Estilo:** sem ponto e vírgula, aspas simples, 2 espaços.
- **Backend:** rota (`routes/`) só orquestra; regra e SQL ficam em `services/`; entrada é validada por schema Zod em `validators/`.
- **Frontend:** toda chamada HTTP passa por `src/services/`. Telas ficam em `pages/`, pedaços de tela em `features/<domínio>/` e componentes genéricos em `components/common/`.

## Regras que não podem ser quebradas

1. **A presença é decidida no backend.** A distância calculada no frontend serve só para exibição.
2. **Todo acesso é verificado por dono.** Filtre a turma por `professor_id`, ou exija matrícula com `status = 'active'` para o aluno.
3. **`usuarios.id` não é `alunos.id` nem `professores.id`.** O token traz `usuarios.id`; converta com `getAlunoId` ou `getProfessorId`.
4. **SQL sempre parametrizado** com `?`, usando `run`, `get`, `all` e `transaction` de `backend/src/db/mysql.ts`.
5. **Coluna nova exige duas edições:** o `CREATE TABLE` em `database/present_db.sql` e um `ensureColumn` em `mysql.ts`. Sem a segunda, bancos existentes não recebem a coluna.
6. **Nunca versione `.env`.**

## Glossário

| Termo | Significado |
|---|---|
| Turma, matéria, class | A mesma entidade: tabela `turmas`, rotas `/classes`. A interface alterna entre "turma" e "matéria" |
| Chamada, session, attendance | A mesma entidade: tabela `chamadas`, rotas `/sessions`, "attendance" no frontend. Não é sessão de login |
| Check-in | Resposta do aluno à chamada, validada por GPS |
| Solicitação, manual request | Pedido de presença manual: tabela `chamada_solicitacoes` |
| Papel, role, tipo | `aluno` ou `professor`. `student` e `teacher` são aceitos na entrada e normalizados |
