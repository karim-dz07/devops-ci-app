# devops-ci-app

Учебное приложение Flask. GET / возвращает сведения о версии, GET /health проверяет состояние. Для локального запуска установите зависимости через `python -m pip install -r app/requirements.txt -r requirements-dev.txt`, затем выполните `python -m pytest -q` и `gunicorn --bind 127.0.0.1:5000 app.app:app`.

В .github/workflows/ci.yml идут Pylint, pytest, сборка и проверка запущенного контейнера. Только push в main публикует ghcr.io/karim-dz07/devops-ci-app с тегами SHA и latest.
