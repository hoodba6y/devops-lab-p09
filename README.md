# Лабораторная П09. Основы Kubernetes (minikube, Deployment, Service, Rolling Update)

## Задание
«Куберизировать» приложение Flask+Redis из предыдущей лабораторной работы и выполнить обновление версии (Rolling Update):
1. Развернуть на виртуальной машине однонодовый кластер Kubernetes (`minikube`, ресурсы VM увеличены до 4 CPU и 4 ГБ RAM);
2. Собрать образ `flask:v1` и загрузить образ `redis:alpine` внутрь `minikube`;
3. Написать Kubernetes-манифесты для Deployment (`flask-app` с 5 репликами и `redis` с 1 репликой) и Service (`service-devops` типа `LoadBalancer` и `redis` типа `ClusterIP`);
4. Применить манифесты и активировать `minikube tunnel --bind-address 10.0.2.15`;
5. Проверить балансировку трафика между репликами по имени пода (`socket.gethostname()`);
6. Обновить приложение до версии `v5` и выполнить Rolling Update (`kubectl set image`), проследив за процессом пересоздания подов.

## Окружение
- Хост: macOS (Apple Silicon), гипервизор VirtualBox
- Виртуальная машина `u6`: Ubuntu Server 24.04.5 LTS (`aarch64`), 4 CPU, 4 ГБ RAM, пользователь `runner`
- `kubectl` + `minikube` (`--driver=docker`)
- Проброс портов в VirtualBox: `127.0.0.1:8000 → 10.0.2.15:8000`

### Отличия от методички
- Архитектура VM — `aarch64` (`arm64`), поэтому установлены бинарные пакеты `kubectl` и `minikube` для `arm64`.
- В манифесте [`redis.yml`](flask_redis_k8s/redis.yml) в `spec.selector.matchLabels` указаны обе метки `app: flask-app` и `svc: db` (а в [`flask.yml`](flask_redis_k8s/flask.yml) — `app: flask-app` и `svc: front`), чтобы селекторы двух Deployment не пересекались.

## Файлы репозитория
- `flask_redis/`: исходный код и Dockerfile приложения Flask (`app.py`, `Dockerfile`, `requirements.txt`)
- `flask_redis_k8s/`: манифесты Kubernetes:
  - [`flask.yml`](flask_redis_k8s/flask.yml): Deployment `flask-app` (5 реплик)
  - [`flask-service.yml`](flask_redis_k8s/flask-service.yml): Service `service-devops` (`LoadBalancer`, порт `8000 → 5000`, `externalIPs: [10.0.2.15]`)
  - [`redis.yml`](flask_redis_k8s/redis.yml): Deployment `redis` (1 реплика)
  - [`redis-service.yml`](flask_redis_k8s/redis-service.yml): Service `redis` (`ClusterIP`, порт `6379`)
- `screenshots/`: скриншоты этапов выполнения

## 1. Установка и запуск Minikube
Установлены `kubectl` и `minikube` (`arm64`), отключён swap (`sudo swapoff -a`), запущен кластер `minikube start --driver=docker`. Проверены статус кластера, ноды и системный сервис `kubernetes`:

![Статус Minikube и k8s](screenshots/01-minikube-status.png)

## 2. Подготовка образов контейнеров
В `app.py` добавлен механизм повторных попыток подключения к Redis (retry loop) и вывод имени пода (`socket.gethostname()`). Образ `flask:v1` собран непосредственно в среде `minikube` (`minikube image build -t flask:v1 flask_redis/`), а `redis:alpine` загружен в кластер (`minikube image load redis:alpine`).

![Структура каталога и образы в minikube](screenshots/02-tree-images.png)

## 3. Применение манифестов и проверка балансировки
Манифесты применены командой `kubectl apply -f flask_redis_k8s/`. Все 5 реплик `flask-app` и 1 под `redis` перешли в состояние `1/1 Running`, сервис `service-devops` получил внешний IP `10.0.2.15`.

![Применение манифестов](screenshots/03-apply-pods-services.png)

В отдельном процессе запущен `minikube tunnel --bind-address 10.0.2.15`. Последовательные HTTP-запросы к `10.0.2.15:8000` показывают инкремент общего счётчика в Redis и распределение запросов между разными подами `flask-app-*`:

![Балансировка запросов через tunnel](screenshots/04-tunnel-curl.png)

Открытие страницы в браузере на хосте (`http://127.0.0.1:8000`, версия `v1`):

![Браузер v1](screenshots/05-browser-v1.png)

## 4. Обновление приложения (Rolling Update → `v5`)
В `app.py` текст ответа обновлён на `Hello World VERSION 5!`, собран новый образ `flask:v5` (`minikube image build -t flask:v5 flask_redis/`), затем выполнена команда:

```bash
kubectl set image deployments/flask-app flask=flask:v5
```

После завершения `kubectl rollout status deployment flask-app` все 5 подов пересозданы с новым хэшем ReplicaSet:

![Rolling Update v5](screenshots/06-rolling-update.png)

В выводе `kubectl describe deployment flask-app` видно, что стратегия `RollingUpdate` поэтапно масштабировала новый ReplicaSet до 5 реплик и уменьшила старый до 0:

![Describe Deployment](screenshots/07-describe-deployment.png)

Проверка обновлённого сервиса в браузере (`http://127.0.0.1:8000`):

![Браузер v5](screenshots/08-browser-v5.png)
