# Banco de dados

MySQL 8, InnoDB, acessado com `mysql2` sem ORM. O schema está em `database/present_db.sql`, exceto `auth_refresh_tokens`, criada só em `backend/src/db/mysql.ts`.

## Relações

```
usuarios 1─1 professores 1─N turmas 1─N turma_horarios
                                    1─N convite_links
                                    1─N chamadas 1─N chamada_alunos      N─1 alunos
                                                 1─N chamada_solicitacoes N─1 alunos
usuarios 1─1 alunos ── turma_alunos ── turmas        (N─N)
usuarios 1─N auth_refresh_tokens
```

A relação 1─1 com `usuarios` é mantida pelo código: `usuario_id` tem índice, mas não é único.

## Tabelas

| Tabela | Conteúdo | Colunas importantes |
|---|---|---|
| `usuarios` | Conta de login | `email` único, `senha` (hash bcrypt), `tipo` (`aluno` ou `professor`), `nome` |
| `alunos`, `professores` | Perfil | `usuario_id` |
| `turmas` | Turma | `professor_id`, `nome`, `disciplina`, `curso`, `cor`, `turno`, `hora_inicio`, `hora_fim` |
| `turma_horarios` | Horários semanais | `dia_semana` (0 = domingo), `hora_inicio`, `hora_fim` |
| `turma_alunos` | Matrícula | PK (`turma_id`, `aluno_id`), `status` (`active` ou `removed`) |
| `convite_links` | Convites | `token` único, `ativo`, `usos`, `max_usos`, `expira_em`, `criado_por` (`professores.id`) |
| `chamadas` | Chamada | `latitude`, `longitude`, `raio_metros`, `data_registro` (abertura), `aberta_ate`, `encerrada_em`, `status` (`open`, `closed` ou `auto_closed`) |
| `chamada_alunos` | Resposta ou falta | PK (`chamada_id`, `aluno_id`), `presente`, `distancia_metros`, `data_resposta` |
| `chamada_solicitacoes` | Pedido manual | Único (`chamada_id`, `aluno_id`), `status` (`pending` ou `approved`), `resolved_at` |
| `auth_refresh_tokens` | Refresh tokens | `token_hash` (SHA-256), `expires_at`, `revoked_at` |

Sem uso no código: `turmas.hora_chamada` não é lida nem gravada; `turmas.duracao_chamada` é gravada na criação e nunca lida.

Apagar um usuário aluno remove em cascata as presenças dele. Apagar um professor com turmas é bloqueado (`ON DELETE RESTRICT`).

## Como o schema é aplicado

A cada início do backend, `initDb()`:

1. Cria o banco, se não existir.
2. Lê `present_db.sql` e executa **só os `CREATE TABLE`**, como `CREATE TABLE IF NOT EXISTS`. Ignora `DROP`, `INSERT` e o resto, então reiniciar não apaga dados.
3. Adiciona colunas ausentes com `ensureColumn`.
4. Garante `turma_horarios`, `convite_links` e `auth_refresh_tokens`.

> **Cuidado:** importar `present_db.sql` direto no MySQL executa os `DROP TABLE` e apaga os dados.

O script é dividido em `;`. Não use `;` dentro de comentários ou valores em um `CREATE TABLE`.

## Como mudar o schema

Não há ferramenta de migração.

- **Tabela nova:** adicione o `CREATE TABLE` em `present_db.sql`. Ela será criada no próximo início.
- **Coluna nova:** edite o `CREATE TABLE` **e** adicione `ensureColumn` em `ensureRuntimeSchema()`. Use valor padrão ou `NULL`, porque a tabela pode ter dados.
- **Alterar ou remover coluna, índice ou chave:** nada disso chega a bancos existentes. Exige `ALTER TABLE` manual ou código novo em `ensureRuntimeSchema()`.

`turma_horarios` e `convite_links` estão definidas nos dois arquivos; mantenha-os iguais.

## Consultas

- `run` devolve `{ insertId, affectedRows }`; `get`, uma linha ou `null`; `all`, um array.
- Todas usam `execute` (prepared statement): uma instrução por chamada e valores em `?`. Para `IN`, gere um `?` por item, como em `listSchedulesForClassIds`.
- Colunas `decimal` (latitude, longitude, distância) chegam como string. Converta com `Number()`.
- Compare prazos com `NOW()` no SQL, não com `Date` no Node. Veja [fuso horário](pontos-de-atencao.md#fuso-horário).
