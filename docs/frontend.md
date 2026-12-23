# Frontend

React 19 em JavaScript (JSX, sem TypeScript), Vite 8, Tailwind CSS 4 e React Router 7. O código está em `frontend/src/`.

## Rotas

Definidas em `App.jsx`.

| Caminho | Acesso | Página |
|---|---|---|
| `/login` | Visitante | `LoginPage` |
| `/cadastro` | Visitante | `RegisterPage` |
| `/dashboard/teacher` | professor | `TeacherDashboardPage` |
| `/teacher/classes/:id` | professor | `TeacherClassPage` |
| `/teacher/classes/:id/attendances/:attendanceId` | professor | `AttendanceDetailPage` |
| `/dashboard/student` | aluno | `StudentTurmas` |
| `/student/classes/:id` | aluno | `StudentClassPage` |
| `/join/:token` | aluno | `JoinClassPage` |

- `ProtectedRoute` redireciona pelo papel; `GuestRoute` tira do login quem já entrou. Eles são conveniência de navegação: a autorização real está na API.
- Calendário e Configurações não são rotas. São `?view=calendario` e `?view=configuracoes` no painel, tratados pelo `AppLayout`. O calendário só aparece se a página passar a prop `calendar`.

## Pastas

| Pasta | Conteúdo |
|---|---|
| `pages/` | Uma tela por rota, com estado e carregamento de dados. `StudentCheckinModal` também está aqui |
| `features/auth/` | Formulários de login e cadastro |
| `features/classes/` | Partes da tela da turma: cabeçalho, alunos, convite, chamadas e modais |
| `features/dashboardProfessor/` | Lista e formulário de turmas do professor |
| `features/dashboard/` | Cabeçalho e métricas. Boa parte está sem uso, veja [código sem uso](pontos-de-atencao.md#código-sem-uso) |
| `features/StudentTurmas/` | Lista de turmas do aluno |
| `features/calendar/` | Calendário semanal, compartilhado pelos dois papéis |
| `layout/` | `AppLayout`, `Sidebar` (desktop), `BottomNav` (abaixo de `lg`), `Footer` |
| `components/common/` | Componentes genéricos |
| `services/` | HTTP e sessão |
| `utils/geolocation.js` | Leitura de GPS |

## Estado e dados

- Só `useState` e `useEffect`, com estado na página e props para baixo. Não há store global nem biblioteca de cache.
- Em `classes.service.js`, **leituras** lançam exceção e **escritas** retornam `{ success, error }`. As exceções são `getInviteLink` e `regenerateInviteLink`, que lançam. Use `try/catch` nas que lançam e teste `result.success` nas demais.
- `getCurrentUser()` lê o usuário do `localStorage` e já normaliza o papel.

### Polling

| Tela | Intervalo | O que atualiza |
|---|---|---|
| `StudentTurmas` | 5 s, e ao focar ou reconectar | Turmas e chamadas abertas |
| `TeacherClassPage`, com chamada aberta | 5 s | Lista de chamadas e presentes |
| `TeacherClassPage`, com chamada aberta | 2 s | Pedidos manuais |

`StudentClassPage` não faz polling: carrega uma vez e após o check-in.

## Geolocalização

`getPrecisePosition({ timeoutMs, desiredAccuracy, minSamples })` observa o GPS e resolve quando há ao menos `minSamples` leituras e a precisão chega a `desiredAccuracy` metros. Ao esgotar o tempo, devolve a melhor leitura obtida, **mesmo imprecisa**, e só rejeita se não houver nenhuma. As telas usam 20 m e 5 s.

`StudentCheckinModal` aceita `mockDistance` (em metros) para simular a distância durante o desenvolvimento. Nenhuma tela passa essa prop, e ela não deve ir para produção.

## Estilos

- Tailwind CSS 4, configurado no bloco `@theme` de `src/index.css`. Não existe `tailwind.config.js`.
- Use os tokens do projeto em vez de cores fixas: `bg-bg-card`, `text-text-primary`, `text-text-secondary`, `border-border-default`, `bg-primary-*`, `shadow-card`.
- `success`, `warning`, `danger` e `info` só têm os tons **50, 100, 400, 600 e 900**. Outros, como `success-700`, não geram CSS nem erro.
- Padrão de cartão: `rounded-lg border border-border-default bg-bg-card p-5 shadow-card`.
- Padrão de espaçamento de página: `px-7 py-6 pb-12 max-sm:px-4`.
- Cor da turma é dado do usuário e vai em `style`, não em classe.

**Ícones:** prefira `lucide-react`. Font Awesome (`fa-solid ...`) e Tabler (`ti ti-...`) também são usados e vêm de CDN no `index.html`.

## Aliases de importação

`vite.config.js` define `@` para `src/`, além de `@components`, `@pages`, `@hooks`, `@services` e `@utils`. A maior parte do código usa caminhos relativos.

## PWA

`public/manifest.webmanifest` e `public/sw.js`. O service worker só é registrado em produção.

- **Navegação:** rede primeiro, cache como reserva.
- **Demais `GET` da mesma origem:** cache primeiro. Ao alterar arquivos fixos de `public/`, mude `CACHE_NAME` em `sw.js`.
- **API:** não é cacheada enquanto estiver em outra origem. Veja o [risco com origem única](pontos-de-atencao.md#frontend).
