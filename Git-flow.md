<html>
<body>
<!--StartFragment--><!-- obsidian --><h1 data-heading="Git Flow — Руководство для разработчиков">Git Flow — Руководство для разработчиков</h1>
<h2 data-heading="Введение">Введение</h2>
<p>Данное руководство описывает единый стандарт работы с Git на проекте. Документ обязателен к прочтению для всех разработчиков перед началом работы.</p>
<p><strong>Ключевые принципы:</strong></p>
<ul>
<li><strong>Чистая история коммитов</strong> — линейная история без merge-коммитов</li>
<li><strong>Изолированная разработка</strong> — каждая задача в отдельном worktree</li>
<li><strong>Rebase вместо merge</strong> — всегда</li>
<li><strong>Обязательный code review</strong> — ни один код не попадает в <code>main</code> без ревью</li>
<li><strong>Conventional Commits</strong> — единый формат именования коммитов (<a href="https://www.conventionalcommits.org/en/v1.0.0/" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://www.conventionalcommits.org/en/v1.0.0/" data-tooltip-position="top">спецификация</a>)</li>
</ul>
<h2 data-heading="Настройка Git">Настройка Git</h2>
<p>Перед началом работы настройте Git. Имя и email должны совпадать с вашим GitHub-аккаунтом.</p>
<h3 data-heading="Обязательные настройки">Обязательные настройки</h3>
<pre><code class="language-bash">git config --global user.name "Имя Фамилия"
git config --global user.email "your@email.com"
</code></pre>
<h3 data-heading="Рекомендуемые настройки">Рекомендуемые настройки</h3>
<pre><code class="language-bash"># Автоматический rebase при git pull (вместо merge-коммита)
git config --global pull.rebase true

# Автоочистка локальных ссылок на удалённые ветки при fetch
git config --global fetch.prune true
</code></pre>
<blockquote>
<p><strong>Что делает <code>pull.rebase</code>?</strong> При <code>git pull</code> вместо создания merge-коммита Git автоматически переносит (rebase) ваши локальные коммиты поверх удалённых изменений. Это сохраняет линейную историю.</p>
</blockquote>
<h3 data-heading="Настройки для проекта">Настройки для проекта</h3>
<p>Если вы работаете с несколькими проектами под разными аккаунтами, используйте <code>--local</code> вместо <code>--global</code> — настройки будут применяться только к текущему репозиторию:</p>
<pre><code class="language-bash">git config --local user.name "Имя Фамилия"
git config --local user.email "your@email.com"
</code></pre>
<h3 data-heading=".gitignore">.gitignore</h3>
<p>Добавьте директорию worktrees в <code>.gitignore</code> проекта:</p>
<pre><code>.worktrees/
</code></pre>
<h3 data-heading="Проверка настроек">Проверка настроек</h3>
<pre><code class="language-bash">git config --list
</code></pre>
<h2 data-heading="Рабочий процесс с Worktrees">Рабочий процесс с Worktrees</h2>
<h3 data-heading="Что такое worktree">Что такое worktree</h3>
<p>Git worktree позволяет иметь несколько рабочих директорий одного репозитория одновременно. Каждая директория привязана к своей ветке. Это даёт возможность параллельно работать над несколькими задачами без <code>git stash</code> или переключения веток.</p>
<h3 data-heading="Именование веток">Именование веток</h3>
<p>Шаблон:</p>
<pre><code>&#x3C;name>/&#x3C;issue_type>/&#x3C;issue_number>-&#x3C;issue-title-slug>
</code></pre>
<ul>
<li><code>name</code> — ваше имя (имя и фамилия слитно, в нижнем регистре), например <code>romanbulgakov</code></li>
<li><code>issue_type</code> — тип задачи из issue (поле type, уточняйте через <code>gh issue view</code>)</li>
<li><code>issue_number</code> — номер issue из GitHub</li>
<li><code>issue-title-slug</code> — краткое название задачи через дефис, в нижнем регистре</li>
</ul>
<p><strong>Пример:</strong> Issue #1, тип Feature, название "Server: configure base setup"</p>
<pre><code>romanbulgakov/feature/1-server-configure-base-setup
</code></pre>
<h3 data-heading="Создание worktree">Создание worktree</h3>
<ol>
<li>Убедитесь что <code>main</code> актуален (<code>fetch</code> + <code>rebase</code>)</li>
<li>Создайте worktree с новой веткой от <code>origin/main</code></li>
<li>Перейдите в worktree</li>
</ol>
<pre><code class="language-bash">git worktree add .worktrees/&#x3C;worktree-name> -b &#x3C;branch-name> origin/main
</code></pre>
<h3 data-heading="Валидация worktree">Валидация worktree</h3>
<p>После создания worktree проверьте окружение:</p>
<ul class="contains-task-list">
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox"><code>user.name</code> и <code>user.email</code> корректны и совпадают с GitHub-аккаунтом</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">Ветка актуальна относительно <code>origin/main</code></li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">Нужные untracked-файлы присутствуют (см. Symlinks)</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">Зависимости установлены или слинкованы</li>
</ul>
<h3 data-heading="Symlinks для общих файлов">Symlinks для общих файлов</h3>
<p>Worktree содержит только файлы из git. Файлы, которые не трекаются, нужно слинковать из основного проекта:</p>
<pre><code class="language-bash">ln -s ../../&#x3C;source> .worktrees/&#x3C;worktree>/&#x3C;target>
</code></pre>
<p>Файлы для линковки:</p>
<blockquote>
<p><strong>TODO:</strong> Отредактируйте список под ваш проект</p>
</blockquote>
<ul>
<li><code>node_modules</code></li>
<li><code>.env</code></li>
<li><code>.venv</code></li>
</ul>
<h3 data-heading="Очистка после завершения задачи">Очистка после завершения задачи</h3>
<p>После мержа PR удалите worktree, локальную ветку и обновите <code>main</code>:</p>
<pre><code class="language-bash">git worktree remove .worktrees/&#x3C;worktree-name>
</code></pre>
<h2 data-heading="Conventional Commits">Conventional Commits</h2>
<p>Все коммиты должны следовать спецификации <a href="https://www.conventionalcommits.org/en/v1.0.0/" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://www.conventionalcommits.org/en/v1.0.0/" data-tooltip-position="top">Conventional Commits</a>.</p>
<h3 data-heading="Шаблон">Шаблон</h3>
<pre><code>&#x3C;type>[optional scope]: &#x3C;description> (#&#x3C;issue_number>)

[optional body]

[optional footer(s)]
</code></pre>
<h3 data-heading="Типы коммитов">Типы коммитов</h3>

Тип | Описание
-- | --
feat | Новая функциональность
fix | Исправление бага
docs | Изменения в документации
style | Форматирование, пропущенные точки с запятой и т.п. (не влияет на логику)
refactor | Рефакторинг кода (без изменения поведения)
perf | Улучшение производительности
test | Добавление или изменение тестов
build | Изменения системы сборки или зависимостей
ci | Изменения конфигурации CI/CD
chore | Прочие задачи (обновление зависимостей и т.п.)


<h3 data-heading="Полный цикл задачи">Полный цикл задачи</h3>
<ol>
<li>Получить задачу, уточнить тип через <code>gh issue view</code></li>
<li>Обновить <code>main</code> — <code>git fetch origin &#x26;&#x26; git rebase origin/main main</code></li>
<li>Создать worktree — <code>git worktree add .worktrees/&#x3C;name> -b &#x3C;branch> origin/main</code></li>
<li>Валидация worktree — config, актуальность, symlinks, зависимости</li>
<li>Работать, коммитить по Conventional Commits</li>
<li>Push ветки — <code>git push -u origin &#x3C;branch></code></li>
<li>Создать PR на <code>main</code> — <code>gh pr create</code></li>
<li>Code review — минимум 1 approve</li>
<li>CI зелёный → squash merge</li>
<li>Очистка — <code>git worktree remove .worktrees/&#x3C;name></code></li>
</ol>
<h3 data-heading="Чеклист перед мержем">Чеклист перед мержем</h3>
<ul class="contains-task-list">
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">Заголовок PR содержит номер тикета: <code>[#N] ...</code></li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">Все коммиты следуют Conventional Commits</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">Минимум 1 human approve получен</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">CI проверки пройдены</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">Squash and merge</li>
</ul><!--EndFragment-->
</body>
</html># Git Flow — Руководство для разработчиков

## Введение

Данное руководство описывает единый стандарт работы с Git на проекте. Документ обязателен к прочтению для всех разработчиков перед началом работы.

**Ключевые принципы:**

- **Чистая история коммитов** — линейная история без merge-коммитов
- **Изолированная разработка** — каждая задача в отдельном worktree
- **Rebase вместо merge** — всегда
- **Обязательный code review** — ни один код не попадает в `main` без ревью
- **Conventional Commits** — единый формат именования коммитов ([[спецификация](https://www.conventionalcommits.org/en/v1.0.0/)](https://www.conventionalcommits.org/en/v1.0.0/))

## Настройка Git

Перед началом работы настройте Git. Имя и email должны совпадать с вашим GitHub-аккаунтом.

### Обязательные настройки

```bash
git config --global user.name "Имя Фамилия"
git config --global user.email "your@email.com"
```

### Рекомендуемые настройки

```bash
# Автоматический rebase при git pull (вместо merge-коммита)
git config --global pull.rebase true

# Автоочистка локальных ссылок на удалённые ветки при fetch
git config --global fetch.prune true
```

> **Что делает `pull.rebase`?** При `git pull` вместо создания merge-коммита Git автоматически переносит (rebase) ваши локальные коммиты поверх удалённых изменений. Это сохраняет линейную историю.

### Настройки для проекта

Если вы работаете с несколькими проектами под разными аккаунтами, используйте `--local` вместо `--global` — настройки будут применяться только к текущему репозиторию:

```bash
git config --local user.name "Имя Фамилия"
git config --local user.email "your@email.com"
```

### .gitignore

Добавьте директорию worktrees в `.gitignore` проекта:

```
.worktrees/
```

### Проверка настроек

```bash
git config --list
```

## Рабочий процесс с Worktrees

### Что такое worktree

Git worktree позволяет иметь несколько рабочих директорий одного репозитория одновременно. Каждая директория привязана к своей ветке. Это даёт возможность параллельно работать над несколькими задачами без `git stash` или переключения веток.

### Именование веток

Шаблон:

```
<name>/<issue_type>/<issue_number>-<issue-title-slug>
```

- `name` — ваше имя (имя и фамилия слитно, в нижнем регистре), например `romanbulgakov`
- `issue_type` — тип задачи из issue (поле type, уточняйте через `gh issue view`)
- `issue_number` — номер issue из GitHub
- `issue-title-slug` — краткое название задачи через дефис, в нижнем регистре

**Пример:** Issue #1, тип Feature, название "Server: configure base setup"

```
romanbulgakov/feature/1-server-configure-base-setup
```

### Создание worktree

1. Убедитесь что `main` актуален (`fetch` + `rebase`)
2. Создайте worktree с новой веткой от `origin/main`
3. Перейдите в worktree

```bash
git worktree add .worktrees/<worktree-name> -b <branch-name> origin/main
```

### Валидация worktree

После создания worktree проверьте окружение:

- [ ] `user.name` и `user.email` корректны и совпадают с GitHub-аккаунтом
- [ ] Ветка актуальна относительно `origin/main`
- [ ] Нужные untracked-файлы присутствуют (см. Symlinks)
- [ ] Зависимости установлены или слинкованы

### Symlinks для общих файлов

Worktree содержит только файлы из git. Файлы, которые не трекаются, нужно слинковать из основного проекта:

```bash
ln -s ../../<source> .worktrees/<worktree>/<target>
```

Файлы для линковки:

> **TODO:** Отредактируйте список под ваш проект

- `node_modules`
- `.env`
- `.venv`

### Очистка после завершения задачи

После мержа PR удалите worktree, локальную ветку и обновите `main`:

```bash
git worktree remove .worktrees/<worktree-name>
```

## [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)

Все коммиты должны следовать спецификации [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

### Шаблон

```
<type>[optional scope]: <description> (#<issue_number>)

[optional body]

[optional footer(s)]
```

### Типы коммитов

| Тип | Описание |
|---|---|
| `feat` | Новая функциональность |
| `fix` | Исправление бага |
| `docs` | Изменения в документации |
| `style` | Форматирование, пропущенные точки с запятой и т.п. (не влияет на логику) |
| `refactor` | Рефакторинг кода (без изменения поведения) |
| `perf` | Улучшение производительности |
| `test` | Добавление или изменение тестов |
| `build` | Изменения системы сборки или зависимостей |
| `ci` | Изменения конфигурации CI/CD |
| `chore` | Прочие задачи (обновление зависимостей и т.п.) |

### Правила

- Язык коммитов — **только английский** (description, body, footer)
- `type` — обязателен
- `scope` — опциональный, в скобках, уточняет область изменений (например `auth`, `api`, `ui`)
- `description` — краткое описание, с маленькой буквы, без точки в конце
- `#issue_number` — номер задачи в конце description, обязателен
- `body` — опциональное, через пустую строку от description, содержит подробное описание изменений
- `footer` — опциональный, через пустую строку от body, для `BREAKING CHANGE:`, `Co-Authored-By:` и т.п.
- `BREAKING CHANGE` — обозначается через `!` после type/scope или через footer `BREAKING CHANGE:`

### Примеры

```
feat: add user authentication endpoint (#1)
```

```
fix(api): handle null response from payment gateway (#15)
```

```
feat(auth)!: migrate to OAuth 2.0 (#42)

Migrated from session-based authentication to OAuth 2.0.
Legacy session tokens are no longer supported.

BREAKING CHANGE: removed session-based auth endpoints
```

```
refactor: extract validation logic into separate module (#8)

Extracted validation logic from controllers into a separate module
for reuse and simplified testing.

Co-Authored-By: Claude <noreply@anthropic.com>
```

## Pull Requests

### Создание PR

PR открывается только на ветку `main`. Исключение — сложные задачи, где допускается создание под-ветки от feature-ветки и PR на неё (см. раздел Ветвление).

### Заголовок PR

Шаблон:

```
[#<issue_number>] Краткое осмысленное описание
```

**Пример:**

```
[#1] Server: configure base setup
```

### Описание PR

- Подробное описание внесённых изменений
- Что было сделано и зачем
- AI co-authored допускается — указывайте `Co-Authored-By` в описании коммита

### Требования для мержа

- [ ] Минимум **1 human approve** — обязателен
- [ ] Все CI проверки пройдены (зелёные)
- [ ] **Squash and merge** — обязателен
- [ ] Ветка удаляется после мержа

> Прямой push в `main` запрещён. Любые изменения попадают в `main` только через Pull Request.

## Ветвление

### Структура веток

На проекте используется только ветка `main` и рабочие ветки (feature, bug и т.д.). Промежуточных веток (`dev`, `stage`, `test`) нет — все PR открываются напрямую на `main`.

### Стандартный сценарий

```
main ─────────────────────────────────────────►
       \                                  /
        └── feature/1-auth-setup ────────┘ (squash merge)
```

1. Создаёте ветку от `main`
2. Работаете, коммитите
3. Открываете PR на `main`
4. После review и прохождения CI — squash merge

### Сложные задачи

Если задача слишком большая для одного PR, допускается создание под-веток от feature-ветки. Под-ветки именуются по тому же шаблону, PR оформляются по тем же правилам.

```
main ──────────────────────────────────────────────────────────►
       \                                                  /
        └── romanbulgakov/feature/1-auth-setup ──────────┘ (squash merge)
              \                              /
               └── romanbulgakov/feature/2-auth-oauth ──┘ (PR на feature-ветку)
```

1. Создаёте основную feature-ветку от `main`
2. Создаёте под-ветку от feature-ветки (по тому же шаблону именования)
3. PR под-ветки открываете на feature-ветку (не на `main`)
4. После мержа всех под-веток — один PR feature-ветки на `main`

## Деплой

### Текущий процесс

Деплой запускается автоматически при каждом push в `main`. Каждый merge PR = деплой.

### Планы

- Миграция на tag-based триггер деплоя
- Настройка GitHub Deployments для репозиториев проекта

## Быстрая шпаргалка

### Шаблоны

| Что | Шаблон |
|---|---|
| Ветка | `<name>/<type>/<number>-<slug>` |
| Коммит | `<type>[scope]: <description> (#<number>)` |
| PR заголовок | `[#<number>] Описание` |

### Полный цикл задачи

1. Получить задачу, уточнить тип через `gh issue view`
2. Обновить `main` — `git fetch origin && git rebase origin/main main`
3. Создать worktree — `git worktree add .worktrees/<name> -b <branch> origin/main`
4. Валидация worktree — config, актуальность, symlinks, зависимости
5. Работать, коммитить по Conventional Commits
6. Push ветки — `git push -u origin <branch>`
7. Создать PR на `main` — `gh pr create`
8. Code review — минимум 1 approve
9. CI зелёный → squash merge
10. Очистка — `git worktree remove .worktrees/<name>`

### Чеклист перед мержем

- [ ] Заголовок PR содержит номер тикета: `[#N] ...`
- [ ] Все коммиты следуют Conventional Commits
- [ ] Минимум 1 human approve получен
- [ ] CI проверки пройдены
- [ ] Squash and merge