# Regras de negócio

O código está em `backend/src/services/`. Comportamentos que parecem defeitos estão em [pontos-de-atencao.md](pontos-de-atencao.md).

## Cadastro e papéis

- O domínio do e-mail tem prioridade sobre o papel escolhido no formulário: `@aluno.pucpr.edu.br` vira `aluno` e `@pucpr.edu.br` vira `professor`. Nos demais domínios vale a escolha do usuário.
- O cadastro cria `usuarios` e a linha em `alunos` ou `professores` na mesma transação, e já devolve a sessão autenticada.
- O e-mail é único e normalizado para minúsculas.

## Turmas

- Cada turma pertence a um único professor.
- Uma turma tem um ou mais horários semanais em `turma_horarios`. `diaSemana` vai de 0 (domingo) a 6 (sábado), como em `Date.getDay()`.
- Sem `horarios` na criação, o backend cadastra um só, na segunda-feira, com `horaInicio` e `horaFim`.
- `turmas.hora_inicio` e `hora_fim` copiam o primeiro horário da lista.
- Não há edição nem exclusão de turma.

## Matrícula

- O aluno entra por convite ou é adicionado pelo professor, pelo e-mail de uma conta de aluno já existente.
- Remover um aluno é exclusão lógica: `turma_alunos.status` passa a `'removed'`. Matricular de novo volta para `'active'`.
- Consultas de matrícula devem filtrar `status = 'active'`.

## Convites

- Cada turma tem no máximo um convite ativo. Regenerar desativa os anteriores.
- O token é um UUID e o link é `<origem do frontend>/join/<token>`.
- O backend respeita `expira_em` e `max_usos`, mas nenhuma rota preenche esses campos: na prática os convites não expiram.

## Chamada

### Abertura

| Regra | Valor |
|---|---|
| Chamadas abertas por turma | No máximo uma |
| Alunos ativos na turma | Pelo menos um |
| Raio | 5 a 200 m, padrão 20 (a interface oferece 10 a 200, de 10 em 10) |
| Duração | 1 a 30 min, padrão 7 (a interface oferece 7, 10, 15 e 20) |

Uma chamada está **aberta** quando as três condições valem. Use sempre as três:

```sql
aberta_ate > NOW() AND encerrada_em IS NULL AND status = 'open'
```

### Check-in

Condições, na ordem em que são verificadas:

1. A chamada está aberta.
2. O aluno tem matrícula ativa na turma.
3. A distância por Haversine é menor ou igual ao raio. A precisão do GPS não entra na conta.
4. O aluno ainda não tem registro nessa chamada (chave primária `chamada_id, aluno_id`).

### Presença manual

- O aluno só pode pedir com a chamada aberta, com matrícula ativa e sem ter respondido.
- Se a localização enviada estiver dentro do raio, o pedido é recusado e o aluno deve usar o check-in normal. A localização é opcional na API.
- Só é possível um pedido por aluno em cada chamada.
- A aprovação grava a presença com a distância do pedido. Não existe recusa: um pedido ignorado fica `pending`.

### Encerramento

| Motivo | `status` | Registra as faltas |
|---|---|---|
| Professor encerra | `closed` | Sim |
| Prazo vence (rotina de 60 s) | `auto_closed` | Sim |
| Todos os matriculados presentes | `auto_closed` | Não é necessário |

Registrar a falta significa inserir `chamada_alunos` com `presente = 0` para quem não respondeu. Por isso, **existir uma linha em `chamada_alunos` não significa presença**: confira `presente = 1`.

## Frequência

- **Turma, visão do professor:** presenças ÷ (chamadas × alunos ativos).
- **Turma, visão do aluno:** presenças do aluno ÷ total de chamadas da turma, incluindo as abertas e as anteriores à entrada dele.
- **Chamada:** presentes ÷ alunos ativos hoje.

Na lista de chamadas, a cor da taxa é verde a partir de 85%, amarela a partir de 75% e vermelha abaixo disso.

`chamadas.total_matriculados` e `total_respondidos` são contadores recalculados por `refreshSessionCounters`. Eles decidem o encerramento quando todos respondem, mas as telas calculam os números direto das tabelas.
