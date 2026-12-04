# Практическое задание 9. Git

## Начальная настройка
Создал папку lab9_git, файл README.md и запушил первый коммит в ветку master.
![Начальная настройка](screenshots/00-initial-setup.png)

## Оценка 3
**1-2. Начальный статус и лог:**
![status log](screenshots/02-status-log.png)

**3. Создание файла sort.c:**
Создал файл sort.c и добавил в него функцию сортировки пузырьком.
![Функция сортировки](screenshots/01-sort-function.png)

**4. Статус untracked:**
![sort untracked](screenshots/03-sort-untracked.png)

**5-6. Добавление в stage:**
![sort staged](screenshots/04-sort-staged.png)

**7-8. Первый коммит и чистый статус:**
![sort committed](screenshots/05-sort-committed.png)

**9-12. Изменение файла и добавление в stage:**
![sort modified](screenshots/06-sort-modified.png)
![sort modified staged](screenshots/07-sort-modified-staged.png)

**13-15. Второй коммит и лог:**
![commit log](screenshots/08-sort-commit-log.png)

**16-17. Пуш в master:**
![push master](screenshots/09-sort-push-master.png)

## Ветки
**1-3. Создание mybranch и переключение:**
![branch create](screenshots/10-branch-create.png)
![branch switch status](screenshots/11-branch-switch-status.png)

**6-8. Создание file1.txt и граф:**
![file1 commit](screenshots/12-file1-commit-graph.png)

**9-10. Возврат в master и лог:**
![switch back master](screenshots/13-switch-back-master-log.png)

**11-12. Создание file2.txt и общий граф:**
![file2 commit](screenshots/14-file2-commit-graph-all.png)

**13-14. Переключение на mybranch (пропал file2):**
![switch mybranch ls](screenshots/15-switch-mybranch-ls.png)

**15. Сравнение веток (diff):**
![diff branches](screenshots/16-diff-branches.png)

**16-17. Пуш обеих веток:**
![push branches](screenshots/17-push-branches.png)

## Оценка 4
**1-4. Добавление main() и просмотр diff:**
![sort main](screenshots/18-sort-main.png)
![diff staged](screenshots/19-diff-staged.png)

**5-7. Добавление в staged и просмотр diff:**
![add diff staged](screenshots/20-add-diff-staged.png)

**8-10. Удаление числа из массива и просмотр diff:**
![remove number](screenshots/21-remove-number.png)
![diff staged removed](screenshots/22-diff-staged-removed.png)

**12. Статус (sort.c дважды):**
![status twice](screenshots/23-status-twice.png)

**13-14. Отмена индексации (restore --staged):**
![restore staged](screenshots/24-restore-staged.png)

**15-16. Коммит и журнал:**
![commit removed log](screenshots/25-commit-removed-log.png)

**17-18. Добавление printf и просмотр файла:**
![hello git added](screenshots/26-hello-git-added.png)

**19-22. Статус, restore и очистка:**
![status before restore](screenshots/27-status-before-restore.png)
![restore file](screenshots/28-restore-file.png)
![status clean](screenshots/29-status-clean-after-restore.png)

**23. Пуш ветки mybranch:**
![push mybranch](screenshots/30-push-mybranch.png)

## Ветки и ff-merge
**1-5. Создание greeting.txt и ветки feature/uppercase:**
![greeting create](screenshots/31-greeting-create-and-switch.png)

**6-9. Изменение на заглавные буквы и граф:**
![uppercase commit](screenshots/32-uppercase-commit-graph.png)

**10-12. Переключение на master, cat и diff:**
![switch master diff](screenshots/33-switch-master-diff-branches.png)

**13-14. Слияние (ff-merge) и проверка:**
![ff merge](screenshots/34-ff-merge.png)

**15-17. Удаление ветки, слияние mybranch и итоговый граф:**
![merge mybranch graph](screenshots/35-merge-mybranch-graph.png)

**18. Пуш изменений в master:**
![push master final](screenshots/36-push-master-final.png)
