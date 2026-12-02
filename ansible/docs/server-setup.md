## 10. Ansible

**Расположение проекта:** `ansible/`

**Управляющий узел:** WSL (Ubuntu) на Windows.
**Управляемый узел:** Виртуальная машина Ubuntu Server (IP: 192.168.56.103).

**Inventory:**
- `inventory/bootstrap.ini` — первичный запуск (пользователь `student`, вход по паролю).
- `inventory/prod.ini` — повторные запуски (пользователь `devops`, вход по SSH-ключу).

**Учётные записи:**
- `bootstrap` — `student` (используется только для первого запуска).
- `prod` — `devops` (создается автоматически, имеет sudo без пароля).

**Роли и их ответственность:**
- `base` — обновление пакетов, установка Docker Engine из официального репозитория.
- `ssh` — создание пользователя `devops`, копирование SSH-ключа, отключение парольной аутентификации, настройка UFW.
- `nginx` — установка Nginx, настройка reverse proxy на порт приложения.
- `app` — скачивание образа из GHCR, запуск контейнера, health-check.

**Адрес образа GHCR:** `ghcr.io/veronikadmitrieva1402-spec/devops-ci-app`
**Полный SHA:** `fed58c9a0f321e4021766b6fb41960f395dd3538`
**Порт контейнера:** 5000 (внутренний), 80 (внешний через Nginx).
**Health endpoint:** `http://192.168.56.103/health`

**Команды:**
- Первичный запуск: `ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass`
- Повторный запуск: `ansible-playbook site.yml --ask-become-pass`
- Read-only аудит: `ansible-playbook verify.yml`
