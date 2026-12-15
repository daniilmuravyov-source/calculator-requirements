# Требования к калькулятору (Doorstop)

- `goal/` — GOAL: зачем калькулятор
- `req/` — REQ: ввод, действия, точность и вывод, ошибки, история, чего нет, открытые вопросы
- `tst/` — TST: как проверить каждое REQ, по тем же номерам (REQ014 → TST014)

Проверка дерева: `pip install doorstop`, затем `python -c "from doorstop.cli.main import main; main()"`
