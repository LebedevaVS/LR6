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
```

## Скриншоты

### История веток и последние изменения
![История веток](screenshots/log.png)
![Последние изменения](screenshots/log_p.png)

### Работа в ветке feature
![Коммит в feature](screenshots/feature_commit.png)

### Работа в ветке master
![Коммит в master](screenshots/master_commit.png)

### Конфликт при слиянии
![Конфликт](screenshots/conflict.png)

### Разрешение конфликта и граф истории
![Слияние](screenshots/merge.png)

## История операций

```
861619d 2026-12-25 Лебедева В.С. Группа-4542в docs: update report
2a70922 2026-12-25 Лебедева В.С. Группа-4542в Revert "docs: add note 3"
fa560b2 2026-12-25 Лебедева В.С. Группа-4542в docs: add note 3
29221f2 2026-12-25 Лебедева В.С. Группа-4542в docs: add note 2
cfb9c53 2026-12-25 Лебедева В.С. Группа-4542в docs: add note 1
04e6901 2026-12-25 Лебедева В.С. Группа-4542в merge: resolve conflict in mergefile
eefc5e9 2026-12-25 Лебедева В.С. Группа-4542в master: add different line to mergefile
bc7c2fc 2026-12-25 Лебедева В.С. Группа-4542в feature: add line to mergefile
de465c1 2026-12-25 LebedevaVS Create web_file.txt
921f53b 2026-11-21 Kurtyanik Обновление информации
c08a654 2026-11-21 Kurtyanik Файл создан пустым
3c6e913 2020-11-21 Kurtyanik Initial commit
```