# devops-ci-app

Учебное приложение Flask. GET / возвращает сведения о версии, GET /health проверяет состояние. Для локального запуска установите зависимости через `python -m pip install -r app/requirements.txt -r requirements-dev.txt`, затем выполните `python -m pytest -q` и `gunicorn --bind 127.0.0.1:5000 app.app:app`.

В .github/workflows/ci.yml идут Pylint, pytest, сборка и проверка запущенного контейнера. Только push в main публикует ghcr.io/karim-dz07/devops-ci-app с тегами SHA и latest.

## Доставка

После публикации на main задание deploy использует временный self-hosted runner с меткой devops-vm. Нужны Ansible, коллекции из ansible/requirements.yml, проверенный known_hosts и отдельная пара ~/.ssh/devops_vm. Требуется одобрение workflow для всех внешних участников. Не запускайте сторонний код на этом runner. После практики отключите runner.

Запуск передаёт SHA через -e и проверяет JSON через Nginx. Перед ручным повтором определите нужный SHA, иначе Ansible выберет исходную версию из group_vars. Для отката merge-коммита создайте ветку и используйте git revert -m 1 с SHA слияния, затем откройте PR в main.
