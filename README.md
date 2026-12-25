# LR6 — Лабораторная работа №6

**Выполнила:** Лебедева В.С., группа 4542в  
**Репозиторий:** https://github.com/LebedevaVS/LR6

## Цель работы
Изучение базовых возможностей системы управления версиями, опыт работы с Git API, опыт работы с локальным и удалённым репозиторием.

## Лог команд

```bash
git config --global user.name "Лебедева В.С. Группа-4542в"
git config --global user.email "fox_ter2019@mail.ru"
git clone https://github.com/LebedevaVS/LR6.git
git pull origin master
git branch -a
git log --oneline --all --graph --decorate
git log -p -3
git checkout -b feature
git add mergefile.txt
git commit -m "feature: add line to mergefile"
git checkout master
git add mergefile.txt
git commit -m "master: add different line to mergefile"
git merge feature
git add mergefile.txt
git commit -m "merge: resolve conflict in mergefile"
git branch -d feature
git revert HEAD --no-edit
git checkout -b report
