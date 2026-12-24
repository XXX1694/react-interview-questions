# Git и командная работа: вопросы на собеседовании

Lock-файлы npm при конфликтах, кнопки merge на GitHub, husky и lint-staged, .git-blame-ignore-revs, Changesets, preview-деплои, утёкшие ключи .env. Junior · 18 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/frontend-git-workflow/)** · [Все темы по React](../README.ru.md#все-темы)

### 1. После `git switch feat/search` dev-сервер Vite падает из-за отсутствующего модуля. Что переключение изменило (коммиты, ветка, `HEAD`), а что оставило как было?

`git switch` направил **`HEAD`** на ветку `feat/search` и переписал все отслеживаемые файлы, которые отличаются в её последнем коммите, включая `package.json` и lock-файл, а неотслеживаемые и игнорируемые папки вроде `node_modules/` остались ровно такими же.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/after-git-switch-feat-search-the-vite-dev-server-fails-on-a-missing-module/)

### 2. Что запускает кнопка Sync Changes в VS Code и чем различаются `git fetch`, `git pull` и `git pull --rebase`?

Sync Changes делает pull, а затем push; под капотом **`git fetch`** только скачивает коммиты и сдвигает `origin/main`, `git pull` скачивает и мержит их в вашу ветку, а `git pull --rebase` скачивает и переигрывает ваши локальные коммиты сверху.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/what-does-vs-codes-sync-changes-button-run/)

### 3. GitHub предлагает Create a merge commit, Squash and merge и Rebase and merge. Что каждая кнопка делает с историей `main` и когда какую выбирать?

Merge-коммит сохраняет все коммиты ветки и добавляет коммит, соединяющий две истории, **squash and merge** превращает весь pull request в один новый коммит в `main`, а rebase and merge переигрывает каждый коммит ветки поверх `main` с новыми хешами и без merge-коммита.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/github-offers-create-a-merge-commit-squash-and-merge-and-rebase-and-merge/)

### 4. Обе ветки правили `Checkout.tsx`: одна переименовала проп `onPay` в `onSubmit`, другая добавила новое место вызова. Как разрешить конфликт?

Разрешайте по **смыслу**: результат должен везде использовать новое имя пропа, в том числе в месте вызова, которое добавила другая ветка, поэтому сохраните оба изменения, переименуйте новое использование, удалите маркеры и дайте `tsc` и тестам это подтвердить.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/both-branches-edited-checkout-tsx/)

### 5. Посреди рефакторинга нужно переключиться на ветку хотфикса. Какой флаг `git stash` заодно заберёт `node_modules` и как перенести фикс из `main` через `git cherry-pick`?

**`git stash -u`** откладывает отслеживаемые изменения и новые неотслеживаемые файлы, а `--all` берёт ещё и игнорируемые, то есть утащит в stash весь `node_modules/` и `dist/`, поэтому его избегают. После переключения `git cherry-pick -x <sha>` копирует один коммит с фиксом из `main`.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/mid-refactor-you-must-switch-to-a-hotfix-branch/)

### 6. Какие файлы React-проекта идут в `.gitignore`, как с этим связаны `.env`-файлы и как перестать коммитить `.DS_Store` в каждом репозитории?

Игнорируйте установленное и собранное вроде `node_modules/`, `dist/`, `.next/` и `coverage/`, а также локальные env-файлы вроде `.env.local`, коммитьте **lock-файл** и `.env.example`, а мусор ОС вроде `.DS_Store` уберите в глобальный файл исключений, а не в каждый проект.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/which-files-of-a-react-project-go-into-gitignore-where-do-env-files-fit/)

### 7. После merge конфликтуют и `package.json`, и `package-lock.json`. Как их разрешить и почему не удалить lock-файл и не переустановить всё?

Поправьте `package.json` вручную, сохранив зависимости обеих сторон, затем запустите `npm install --package-lock-only`: npm прочитает конфликтный lock-файл, сольёт обе стороны и запишет чистый. Если же удалить **lock-файл**, всё дерево зависимостей обновится до сегодняшних самых свежих версий.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/#q-76207)

### 8. Каждый раз начиная с ветки ниже: что делает каждая команда с коммитами и файлами и какая из них выбрасывает работу?

```shell
# feat/search, three local commits, none pushed yet:
#   c3 wip              <- HEAD
#   b2 add debounce
#   a1 add search box
# origin/feat/search still points at the commit before a1

git reset --soft HEAD~3                 # A
git reset --hard origin/feat/search     # B
git revert --no-commit HEAD~3..HEAD     # C
git restore --source=HEAD~3 -- src/     # D
```

A отменяет три коммита, оставляя все их изменения в индексе, готовыми стать одним коммитом; B, **жёсткий reset** на `origin/feat/search`, выбрасывает их; C индексирует обратные изменения трёх коммитов без коммита; D возвращает прежнее содержимое только файлам в `src/` и не двигает ни одну ветку.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/#q-76208)

### 9. Ревьюеры оставили замечания к двум коммитам вашего PR. Как ответить на них коммитами `--fixup` и `--autosquash` и что увидят ревьюеры после форс-пуша?

Коммитьте каждое исправление через **`git commit --fixup=<sha>`**, нацеленный на коммит, который оно правит, и пушьте, чтобы ревьюеры видели маленькие добавки; после одобрения `git rebase -i --autosquash origin/main` вклеит их на место, а `git push --force-with-lease` опубликует чистую историю.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/reviewers-left-comments-on-two-commits-of-your-pr/)

### 10. Вы сделали `git commit --amend` и запушили, а потом заметили, что amend выкинул `src/hooks/useCart.ts`. Как найти коммит, каким он был до amend?

Amend записывает новый коммит и оставляет старый в репозитории, поэтому **`git reflog`** показывает его записью сразу под `commit (amend)`, а `git restore --source=HEAD@{1} src/hooks/useCart.ts` возвращает файл для следующего коммита.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/#q-76210)

### 11. Vitest-тест итоговой суммы корзины начал падать после недели активных мержей. Как найти коммит через `git bisect run`, если зависимости меняются от коммита к коммиту?

Запустите **`git bisect run`** со скриптом, который сначала ставит ровно те зависимости, что у извлечённого коммита, через `pnpm install --frozen-lockfile`, а затем гоняет один упавший тест; его код выхода говорит Git «хороший» или «плохой», и диапазон на каждом шаге делится пополам.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/#q-76211)

### 12. Как в pnpm-монорепозитории с публикуемыми пакетами Changesets соотносятся с Conventional Commits в вопросе версий и changelog?

С **Changesets** автор кладёт в pull request маленький файл `.changeset/*.md`, где указаны каждый изменённый пакет, тип повышения версии и фраза для changelog, а Conventional Commits выводят то же самое из тем коммитов вроде `feat:`, `fix:` и `!`.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/in-a-pnpm-monorepo-of-published-packages-how-do-changesets-compare/)

### 13. Ваш PR обновляет 40 эталонных скриншотов Playwright вместе с рефакторингом CSS. Как сделать его пригодным для ревью и что ещё проверяют в PR фронтенда?

Положите пересозданные **эталоны** в отдельный коммит с объяснением, почему они изменились, дайте ссылку на preview-деплой и приложите снимки «до» и «после» для важных экранов, чтобы ревьюер оценивал пиксели осознанно, а не пролистывал 40 картинок.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/your-pr-updates-40-playwright-screenshot-baselines-along-with-a-css-refactor/)

### 14. React-приложение деплоится в прод при каждом merge в `main`. Почему такие команды предпочитают trunk-based development с фича-флагами долгоживущим веткам GitFlow?

Когда каждый merge уходит в прод, **trunk-based development** обходится дешевле всего: ветки живут день-два, недоделанный UI вливается за фича-флагом, а у каждого pull request есть preview-деплой, тогда как ветки `develop` и release из GitFlow добавляют мержи, которые непрерывному деплою не нужны.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/a-react-app-deploys-to-production-on-every-merge-to-main/)

### 15. Вы добавляете Prettier, husky и lint-staged в репозиторий трёхлетней давности. Как влить массовое переформатирование, не испортив `git blame`, и что должен запускать хук?

Влейте переформатирование одним коммитом, в котором больше ничего нет, внесите его хеш в **`.git-blame-ignore-revs`**, чтобы `git blame` и GitHub его пропускали, а pre-commit хук пусть через lint-staged запускает Prettier и ESLint только на проиндексированных файлах.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/you-add-prettier-husky-and-lint-staged-to-a-three-year-old-repository/)

### 16. Что такое preview-деплои для pull request и что нужно сделать правильно, чтобы они были безопасными и полезными?

**Preview-деплой** собирает каждый pull request в отдельную копию сайта по уникальному URL, и ревьюеры, QA и дизайнеры прокликивают изменение, а не представляют его по диффу; безопасным он остаётся, только пока превью не видят продовых секретов и данных.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/#q-76216)

### 17. Закоммитили и запушили `.env` с секретным ключом Stripe и `VITE_MAPS_KEY`. Что делать и почему ключ с префиксом `VITE_` и так был публичным?

**Сначала перевыпустите секрет Stripe**: он остаётся в истории каждого клона, а удаляющий коммит лишь прячет его из последней версии; затем вычистите `.env` из истории. Ключ `VITE_` был публичным с самого начала: Vite встраивает каждую переменную `VITE_` в бандл.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/#q-76217)

### 18. PR #142 с новой страницей оформления заказа откатили в `main`, когда упала конверсия. Позже из той же ветки влили фикс, но в проде всё ещё старый checkout. Почему?

```shell
git switch main
git merge --no-ff feat/checkout-v2      # PR #142: eight commits
git revert -m 1 HEAD                    # conversion dropped: back it out
git push                                # deploys the old checkout

git switch feat/checkout-v2
git commit -am "fix: widen the mobile breakpoint to 400px"
git switch main
git merge feat/checkout-v2              # src/styles/breakpoints.css | 2 +-
```

**Revert** убрал код нового checkout, но оставил восемь его коммитов в истории `main`, поэтому Git считает их слитыми, и поздний merge приносит только фикс брейкпоинта; деплой так и продолжает отдавать старый checkout.

[Полный ответ →](https://irbisa.com/ru/topic/frontend-git-workflow/#q-76218)
