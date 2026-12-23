# Arquitetura

```
Navegador (React, PWA) ──HTTP/JSON + Bearer JWT──> Express 5 ──mysql2──> MySQL 8
```

Não há WebSocket nem push: as telas se atualizam por polling (veja [frontend.md](frontend.md#polling)).

## Backend

### Camadas

| Pasta em `backend/src/` | Papel |
|---|---|
| `index.ts` | Inicialização: banco, rotina de encerramento, servidor |
| `app.ts` | Monta o Express: CORS aberto, JSON, rotas, 404 e tratamento de erro |
| `config/env.ts` | Valida as variáveis de ambiente com Zod; falha ao iniciar se forem inválidas |
| `routes/` | Encadeia middlewares, chama o serviço e formata a resposta |
| `services/` | Regras de negócio e SQL |
| `validators/` | Schemas Zod do corpo da requisição |
| `middleware/` | `requireAuth`, `requireRole`, `validateBody`, `asyncHandler`, `errorHandler` |
| `db/mysql.ts` | Pool, criação do schema e funções `run`, `get`, `all`, `transaction` |
| `utils/` | Datas, senhas, papéis e tokens |

Uma rota típica segue esta ordem:

```ts
router.post(
  '/open',
  requireAuth,                      // preenche req.user = { id, role }
  requireRole(['professor']),
  validateBody(OpenSessionSchema),  // substitui req.body pelos dados validados
  asyncHandler(async (req, res) => {
    const session = await openClassSession({ /* ... */ })
    return res.json({ success: true, session })
  })
)
```

Dentro de `transaction(async (client) => ...)`, passe `client` como último argumento de `run`, `get` e `all`. Sem ele, a consulta usa outra conexão do pool e fica fora da transação.

### Inicialização

1. `initDb()` cria o banco se ele não existir, aplica os `CREATE TABLE` de `database/present_db.sql` e completa colunas ausentes. Detalhes em [banco-de-dados.md](banco-de-dados.md#como-o-schema-é-aplicado).
2. `autoCloseExpiredSessions()` encerra as chamadas vencidas, na partida e depois a cada 60 segundos.
3. O servidor passa a escutar em `PORT`.

`.env` e `DB_INIT_SCRIPT` são resolvidos a partir do diretório atual, então inicie o backend de dentro de `backend/`.

### Variáveis de ambiente

| Variável | Padrão | Observação |
|---|---|---|
| `PORT` | `8800` | |
| `MYSQL_HOST`, `MYSQL_PORT` | `127.0.0.1`, `3306` | |
| `MYSQL_USER`, `MYSQL_PASSWORD` | `root`, vazio | O usuário precisa poder criar banco e tabelas |
| `MYSQL_DATABASE` | `present` | |
| `DB_INIT_SCRIPT` | `../database/present_db.sql` | |
| `JWT_ACCESS_SECRET` | sem padrão | Obrigatória, mínimo de 16 caracteres |
| `ACCESS_TOKEN_TTL_SECONDS` | `900` | 15 minutos |
| `REFRESH_TOKEN_TTL_SECONDS` | `604800` | 7 dias |

No frontend há só `VITE_API_URL` (padrão `http://localhost:8800`).

## Autenticação

- **Access token:** JWT com `sub` (`usuarios.id`), `role` e `tokenType: 'access'`. A cada requisição, `requireAuth` busca o usuário no banco e usa o papel de lá, não o do token.
- **Refresh token:** valor aleatório opaco. O banco guarda só o hash SHA-256, em `auth_refresh_tokens`. Cada uso revoga o token e emite outro (rotação).
- **Senhas:** bcrypt, custo 10.
- **No navegador:** os dois tokens e o usuário ficam no `localStorage` (`services/auth.storage.js`).

Quando a API responde 401, o interceptor em `frontend/src/services/api.js` faz **um** refresh, enfileira as requisições simultâneas e repete todas com o token novo. Se o refresh falhar, limpa a sessão e vai para `/login`.

## Fluxos principais

### Abrir chamada

1. `TeacherClassPage` lê o GPS do professor com `getPrecisePosition`.
2. `POST /sessions/open` grava posição, raio e prazo (`aberta_ate`).
3. O professor acompanha respostas e pedidos no `LiveAttendanceModal`, por polling.

### Check-in

1. `StudentTurmas` consulta `GET /sessions/notifications` por polling e mostra o aviso de chamada aberta.
2. `StudentCheckinModal` lê o GPS do aluno e exibe distância e raio.
3. `POST /sessions/check-in`: o backend recalcula a distância por Haversine e grava a presença ou recusa.
4. Fora do raio, `POST /sessions/manual-request` cria o pedido, e o professor o aprova em `POST /sessions/:chamadaId/requests/:requestId/approve`.

### Encerrar

A chamada termina por ação do professor, por prazo vencido ou quando todos os matriculados respondem. As regras de cada caso estão em [regras-de-negocio.md](regras-de-negocio.md#encerramento).
