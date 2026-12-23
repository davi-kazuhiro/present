# Pontos de atenção

Defeitos, limitações e armadilhas encontrados na leitura do código em 23/12/2026. Eles **não foram reproduzidos** com o banco rodando: confirme antes de corrigir. Ao resolver um item, remova-o daqui.

## Chamadas e presença

- **Aprovar um pedido após o encerramento não dá presença.** O encerramento grava a falta. `approveManualCheckIn` encontra essa linha, marca o pedido como aprovado e retorna `alreadyRecorded: true`, mas `presente` continua 0. A interface só mostra pedidos com a chamada aberta, então o caso surge se o prazo vencer antes da aprovação.
- **Aluno removido ainda recebe avisos.** `listStudentNotifications` e `getStudentSession` não filtram `turma_alunos.status = 'active'`. O check-in em si é recusado.
- **A frequência pode passar de 100%.** As presenças de alunos removidos contam no numerador, mas não no denominador (`baseClassSelect` e `listClassSessions`).
- **Duas chamadas abertas são possíveis em requisições simultâneas.** `openClassSession` consulta e depois insere, sem trava nem restrição no banco.
- **`closeClassSession` não usa transação**, ao contrário de `autoCloseExpiredSessions`.
- **`/sessions/:chamadaId/requests/:requestId/approve` ignora `chamadaId`.** Só `requestId` e o dono da turma são verificados.
- **A localização é declarada pelo cliente.** Um aluno pode falsificar o GPS, e `GET /sessions/student/:chamadaId` devolve a posição do professor. O antifraude está no roadmap do README.

## API

- **Regra de negócio vira HTTP 500** nas rotas sem `try/catch`, como abrir chamada, matricular aluno e entrar por convite. A mensagem chega ao cliente; o status é que está errado.
- **O `errorHandler` expõe `err.message`**, incluindo mensagens do MySQL.
- **Não há limite de tentativas** em login e cadastro, e o CORS aceita qualquer origem.
- **`GET .../available-students` lista nome e e-mail de todos os alunos do sistema** para qualquer professor. O frontend não usa essa rota.
- **As mensagens de validação do Zod saem em inglês**, pois os schemas não definem texto próprio.

## Fuso horário

`toMysqlDateTime` grava em UTC, mas o `mysql2` lê `DATETIME` como hora local. No Brasil (UTC−3), o refresh token vale cerca de 3 horas a mais que o configurado. Os prazos das chamadas não têm esse problema: são gravados e comparados com `NOW()`.

`openClassSession` devolve `expiresAt` como `String(Date)`, e não em ISO. `LiveAttendanceModal` não consegue interpretar esse formato e usa a duração até o próximo carregamento.

## Frontend

- **O convite se perde sem login.** `/join/:token` redireciona o visitante para `/login` sem guardar o destino. Depois de entrar, o aluno precisa abrir o link de novo.
- **Em desenvolvimento, o convite conta dois usos**, porque o `StrictMode` executa o efeito de `JoinClassPage` duas vezes.
- **Domingo não aparece no calendário**, embora o formulário de turma permita escolhê-lo.
- **Service worker com origem única:** ele ignora só `/api/` e `/auth`. Se a API passar a ser servida na mesma origem do frontend, os `GET` de `/classes` e `/sessions` serão cacheados e as telas ficarão desatualizadas.
- **Classes sem efeito:** `success-200`, `success-700`, `success-800`, `danger-200` e `danger-700`, usadas em `StudentClassPage`, `StudentCheckinModal` e `LiveAttendanceModal`; `muted`, `muted-foreground` e `font-display`, em `features/StudentTurmas/`. Nenhuma existe no tema.
- **O QR code do convite vem de `api.qrserver.com`**, um serviço externo que recebe o link.
- **Há duas exportações CSV diferentes:** a de `TeacherClassPage` usa `;` e escapa os valores; a de `AttendanceDetailPage` usa `,` sem escapar, e quebra se um nome tiver vírgula.
- **O lint falha** em `react-hooks/set-state-in-effect` nas telas que carregam dados no `useEffect`.

## Código sem uso

Não use como referência nem suponha que está ativo:

| Item | Situação |
|---|---|
| `pages/StudentDashboardPage.jsx` | Sem rota; o painel do aluno é `StudentTurmas` |
| `features/dashboard/`: `AttendanceDistributionCard`, `RecentAttendancesCard`, `TodayClassesCard`, `OpenAttendanceButton` e seus filhos (`Chart`, `DonutLegendItem`, `AttendanceListItem`, `ClassListItem`, `StatusBadge`) | Nenhuma tela monta |
| `components/common/`: `Input`, `Divider`, `IconButton` | Sem uso ativo |
| `layout/Header/Header.jsx` | Sem uso, e importa `IconButton` como exportação nomeada, que não existe |
| `LoginButton.jsx`, `SidebarItem.jsx` | Arquivos vazios |
| `mocks/`, `App.css`, `hooks/use-mobile.jsx` | Não importados |
| `zustand`, `react-hook-form`, `zod` (no frontend) | Instalados, nunca importados |
| `recharts` | Importado só por `Chart.jsx`, que não é usado |

O README cita parte disso como ativo: o painel do professor com aulas do dia, distribuição de presenças e chamadas recentes, além de Zustand, React Hook Form, Zod e Recharts no frontend. Hoje o painel mostra três métricas, a lista de turmas e o formulário de criação.
