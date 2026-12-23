# API

Base local: `http://localhost:8800`. Corpo e resposta em JSON. Rotas em `backend/src/routes/`, validação em `backend/src/validators/`.

## Convenções

- Sucesso: `{ "success": true, ...dados }`. Erro: `{ "success": false, "error": "mensagem" }`.
- Rotas protegidas exigem `Authorization: Bearer <accessToken>`.
- O corpo usa nomes em português (`turmaId`, `raioMetros`). A resposta mistura os dois idiomas, e a turma traz campos duplicados (`nome` e `name`, `cor` e `color`).

| Status | Quando |
|---|---|
| 400 | Corpo inválido, ou regra violada em cadastro, check-in e pedido manual |
| 401 | Token ausente ou inválido, login ou refresh recusado |
| 403 | Papel sem permissão |
| 404 | Rota inexistente, ou turma não encontrada nos `GET` de detalhe |
| 500 | Qualquer outro erro lançado por um serviço, **inclusive regra de negócio** |

## Geral

| Método e rota | Resposta |
|---|---|
| `GET /health` | `{ ok: true }` |

## `/auth`

| Método e rota | Acesso | Corpo | Resposta |
|---|---|---|---|
| `POST /auth/register` | Público | `name`, `email`, `password` (mín. 6), `role` | `user`, `tokens` |
| `POST /auth/login` | Público | `email`, `password` | `user`, `tokens` |
| `POST /auth/refresh` | Público | `refreshToken` | `user`, `tokens` (o token anterior é revogado) |
| `POST /auth/logout` | Público | `refreshToken` | só `success` |
| `GET /auth/me` | Autenticado | | `user` |

`user` é `{ id, name, email, role }`, com `id` em string. `tokens` é `{ accessToken, refreshToken }`.

## `/classes`

| Método e rota | Papel | Resposta |
|---|---|---|
| `GET /classes/teacher` | professor | `classes` |
| `POST /classes/teacher` | professor | 201, `class` |
| `GET /classes/teacher/:turmaId` | professor | `class` |
| `GET /classes/teacher/:turmaId/students` | professor | `students` ativos |
| `GET /classes/teacher/:turmaId/available-students` | professor | `students`: todos os alunos do sistema fora da turma |
| `POST /classes/teacher/:turmaId/students` | professor | Corpo `email`. 201, `student` |
| `DELETE /classes/teacher/:turmaId/students/:alunoId` | professor | `removed` |
| `GET /classes/teacher/:turmaId/invite-link` | professor | `invite` (cria se não houver) |
| `POST /classes/teacher/:turmaId/invite-link/regenerate` | professor | `invite` |
| `GET /classes/student` | aluno | `classes` |
| `GET /classes/student/:turmaId` | aluno | `class` |
| `POST /classes/join/:token` | aluno | 201, `enrollment` |

Corpo de `POST /classes/teacher`:

```json
{
  "nome": "5A",
  "disciplina": "Experiência Criativa",
  "curso": "Ciência da Computação",
  "descricao": "opcional",
  "cor": "#2563eb",
  "turno": "Noite",
  "horaInicio": "19:00",
  "horaFim": "21:00",
  "horarios": [{ "diaSemana": 2, "horaInicio": "19:00", "horaFim": "21:00" }]
}
```

`turno` aceita `Manhã`, `Tarde`, `Noite` ou `Integral`.

A turma é montada por `mapClass` em `classesService.ts`. Principais campos: `id`, `name`, `subject`, `course`, `color`, `schedules`, `section` (o turno), `enrolledCount`, `attendancesDone`, `semesterRate` e `openSessionId`. Para o aluno, há também `professorName` e `activeSession` (`{ id, expiresAt, radiusMeters, answered }` ou `null`), enquanto `enrolledCount` vem 0 e `openSessionId` vem `null`.

## `/sessions`

| Método e rota | Papel | Resposta |
|---|---|---|
| `POST /sessions/open` | professor | `session` |
| `POST /sessions/:chamadaId/close` | professor | `session` |
| `GET /sessions/teacher/classes/:turmaId` | professor | `sessions` |
| `GET /sessions/teacher/classes/:turmaId/:chamadaId` | professor | `attendance`, `students` |
| `GET /sessions/teacher/classes/:turmaId/:chamadaId/requests` | professor | `requests` pendentes |
| `POST /sessions/:chamadaId/requests/:requestId/approve` | professor | `approval` |
| `POST /sessions/check-in` | aluno | `checkIn` |
| `POST /sessions/manual-request` | aluno | `request` (colunas em snake_case) |
| `GET /sessions/notifications` | aluno | `notifications`: chamadas abertas não respondidas |
| `GET /sessions/student/:chamadaId` | aluno | `session` |
| `GET /sessions/student/classes/:turmaId` | aluno | `sessions` |

| Corpo de | Campos |
|---|---|
| `open` | `turmaId`, `latitude`, `longitude`; opcionais `titulo`, `conteudo`, `raioMetros` (5 a 200), `duracaoMinutos` (1 a 30) |
| `check-in` | `chamadaId`, `latitude`, `longitude` |
| `manual-request` | `chamadaId`; opcionais `latitude`, `longitude` |

Nas listas, booleanos como `isOpen`, `present` e `responded` podem vir como `0` ou `1`. Trate com `Boolean()`. Prefira `secondsLeft`, calculado pelo banco, a comparar `expiresAt` com o relógio do cliente.

## Como adicionar um endpoint

1. Schema em `validators/`, se houver corpo.
2. Função no serviço, verificando dono da turma ou matrícula ativa.
3. Rota com `requireAuth`, `requireRole`, `validateBody` e `asyncHandler`.
4. Para um erro de regra não virar 500, trate-o com `try/catch` na rota, como em `/sessions/check-in`.
5. Função em `frontend/src/services/`.
6. Linha nova neste arquivo.
