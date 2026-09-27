# 🛠️ Homelab & Proxmox Scripts

[![Bash](https://img.shields.io/badge/Language-Bash-4EAA25?style=flat&logo=gnu-bash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Linux](https://img.shields.io/badge/OS-Linux-FCC624?style=flat&logo=linux&logoColor=black)](https://www.kernel.org/)
[![Proxmox](https://img.shields.io/badge/Platform-Proxmox_VE-E57000?style=flat&logo=proxmox&logoColor=white)](https://www.proxmox.com/)

Набор легковесных Bash-скриптов для быстрой настройки серверов и автоматизации создания LXC-контейнеров в Proxmox VE. 

---

## ⚡ Быстрый запуск (Установка в 1 клик)

Вы можете запускать скрипты напрямую из GitHub без клонирования репозитория. Выберите нужный скрипт и скопируйте команду в терминал:

### 1. Настройка нового сервера (`homelab.sh`)
*Интерактивная базовая настройка Linux: создание пользователя, добавление SSH-ключа, настройка прав sudo и установка базовых утилит (htop, git, qemu-guest-agent).*
```bash
curl -fsSL https://raw.githubusercontent.com/bostev/create-homelab/main/homelab.sh | sudo bash
```

### 2. Создание LXC Ubuntu + Docker (`secure-vps-minimal.sh`)
*Интерактивное создание контейнера Ubuntu 22.04 в Proxmox с выбором ресурсов (CPU, RAM, Диск) и автоматическим включением поддержки Docker (nesting, keyctl).*
```bash
curl -fsSL https://raw.githubusercontent.com/bostev/create-homelab/main/secure-vps-minimal.sh | bash
```

### 3. Быстрый LXC с Python (`create-python-lxc.sh`)
*Автоматическое (в 1 клик) создание контейнера Debian 12 в Proxmox с уже установленным окружением Python 3, pip, venv и pipx.*
```bash
curl -fsSL https://raw.githubusercontent.com/bostev/create-homelab/main/create-python-lxc.sh | bash
```

### 4. Развертывание Docker-окружения (`setup_container.sh`)
*Генерация готового Docker-окружения для Python-скрипта (Dockerfile, docker-compose.yml, main.py) и его автоматический запуск.*
```bash
curl -fsSL https://raw.githubusercontent.com/bostev/create-homelab/main/setup_container.sh | bash
```

---

## 🚀 Что делает каждый скрипт?

| Файл | Описание и функционал | Среда запуска |
| :--- | :--- | :--- |
| **`homelab.sh`** | Запрашивает пароль и SSH-ключ, создает надежного пользователя, настраивает sudo без пароля, устанавливает базовый софт. Отличный старт для голой ОС. | Любой Linux (с root) |
| **`secure-vps-minimal.sh`** | Умный скрипт для Proxmox. Сам скачает шаблон Ubuntu, спросит ID, hostname, пароль и ресурсы. Умеет сразу включать фичи для работы Docker внутри LXC. | Proxmox VE |
| **`create-python-lxc.sh`** | Максимально быстрый скрипт для Proxmox. Берет следующий свободный ID, скачивает Debian 12 и разворачивает Python-среду без лишних вопросов. | Proxmox VE |
| **`setup_container.sh`** | Создает папку `app`, пишет туда все необходимые файлы для запуска Python в Docker и поднимает контейнер через `docker compose up -d`. | Любой Linux (с Docker) |

---

## 📥 Альтернативный способ (Локальный запуск)

Если вы хотите сначала посмотреть или отредактировать код:

```bash
git clone https://github.com/bostev/create-homelab.git
cd create-homelab
chmod +x *.sh

# Запуск, например, настройки сервера:
sudo ./homelab.sh
```

---

## 📋 Системные требования

* **ОС:** Debian 11/12 или Ubuntu 20.04/22.04 LTS.
* **Proxmox:** VE 7.x или 8.x (для скриптов создания LXC).
* **Права:** Для выполнения требуется пользователь с правами `root` или `sudo`.
