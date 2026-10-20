
- Настройка git
```bash
git config --global user.name ["Name"] // установить имя
git config --global user.email ["email.adres"] // установить email
```

- Создание репозитория
```bash
git init [project_name] // создать репозиторий
git clone [url] // клонирует репозиторий
git remote -v // посмотреть репозиторий в котором я сейчас
```

- Работа с ветками
```bash
git status // список изменений, которые можно закомитить
git diff // посмотреть различяия в файлай 

git add . / [file name] // подготовить файлы к коммиту, добавляет изменения в staging area : ты выбираешь, что пойдёт в следующий коммит

git checkout [branchname] // переключиться на ветку
git checkout -b [branchname] // создать + переключиться на ветку 


git commit -m ["comment"] // сохраняем изменения сохраняет **staged**-изменения в локальную историю репозитория как новый коммит
git commit -am ["comment"] // add + сохраняем изменения 
git push origin -branchName // залить изменения в удаленный репозиторий

git fetch // забирает изменения с удалённого репозитория, но не влияет на текущую ветку и рабочие файлы

git pull // забирает изменения и сразу **сливает** их с текущей веткой это `fetch + merge`.

git log // история коммитов 
git log-follow
git diff
git show [commit]

git branch // посмотреть в какой я ветке
git branch -a // посмотреть все ветки
git branch -d // удалить ветку

git revert <commit> // откатить коммит

git merge <branchName> // слияние с с веткой
```

- Прочее
``` bash
git rebase 
git merge
git reset
git log-fllow

git stash
git stash drop
git stash pop

git ls-files-other-ignored exclude-standart // показывает игнорируемые файлы в проекте
  
```

- Cherry Pick - переносим выборочно коммиты из одной ветки в другую.
```bash
git cherry-pick <commit_hash>
```

- Pull \ Merge Request