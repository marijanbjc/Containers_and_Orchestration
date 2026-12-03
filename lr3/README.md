# ЛР 3. PostgreSQL в Kubernetes

Шаги 1–3.

## Создание ресурсов

ConfigMap задаёт `POSTGRES_DB`, Secret — `POSTGRES_USER` и `POSTGRES_PASSWORD`. Deployment запускает один Pod с `postgres:14`. Service типа `NodePort` доступен в кластере по адресу `postgres-service:5432`.

Команды выполняются из корня репозитория в Bash с `kubectl`, `openssl` и подключением к кластеру. Пароль генерируется при создании Secret.

```bash
(
  set -eo pipefail
  kubectl create -f lr3/pg_configmap.yml
  pg_password=$(openssl rand -hex 24)
  sed "s/POSTGRES_PASSWORD: \"\"/POSTGRES_PASSWORD: \"$pg_password\"/" lr3/pg_secret.yml \
    | kubectl create -f -
  kubectl create -f lr3/pg_service.yml
  kubectl create -f lr3/pg_deployment.yml
)
```

## Проверка

```bash
kubectl rollout status deployment/postgres --timeout=180s
kubectl get configmap/postgres-configmap secret/postgres-secret \
  service/postgres-service deployment/postgres
kubectl get pods -l app=postgres
kubectl describe configmap/postgres-configmap
kubectl describe secret/postgres-secret
kubectl describe service/postgres-service
kubectl describe deployment/postgres

kubectl exec deployment/postgres -- sh -ec '
  PGPASSWORD="$POSTGRES_PASSWORD" psql -w -h postgres-service \
    -U "$POSTGRES_USER" -d "$POSTGRES_DB" -v ON_ERROR_STOP=1 \
    -c "SELECT current_user, current_database(), 1 AS ok;"
'
```

- [x] Живой прогон в kind с Kubernetes `v1.34.0`.

```text
configmap/postgres-configmap created
secret/postgres-secret created
service/postgres-service created
deployment.apps/postgres created
deployment "postgres" successfully rolled out

NAME                        READY   STATUS    RESTARTS   AGE
postgres-697f4bf648-vrrgq   1/1     Running   0          66s
Endpoints:                10.244.0.5:5432

 current_user | current_database | ok
--------------+------------------+----
 lab3_user    | postgres         |  1
(1 row)
```

## Дополнительные вопросы

**Важен ли порядок создания ресурсов?** Service и Deployment можно создать в любом порядке. Контейнер запустится после появления ConfigMap и Secret, на которые ссылается Deployment.

**Что будет при масштабировании PostgreSQL до 0 и обратно до 1?** При нуле реплик Pod удалится. Постоянного тома нет, поэтому новый Pod создаст пустую БД, а Nextcloud потеряет доступ к прежним таблицам.

![Проверка PostgreSQL](postgres-verification.png)

---

# Продолжение: Nextcloud (шаги 4–5, часть 3)

Стенд для этой части поднят заново в kind с Kubernetes `v1.37.0`. PostgreSQL создаётся командами из раздела выше.

## Nextcloud

Все объекты Nextcloud лежат в одном файле [nextcloud.yml](nextcloud.yml) через разделитель `---`. Отличия от примера из методички:

- Переменные `NEXTCLOUD_UPDATE`, `ALLOW_EMPTY_PASSWORD`, `POSTGRES_HOST`, `NEXTCLOUD_TRUSTED_DOMAINS` и `NEXTCLOUD_ADMIN_USER` перенесены из Deployment в `nextcloud-configmap`. Туда же добавлена `POSTGRES_DB`.
- Логин и пароль базы (`POSTGRES_USER`, `POSTGRES_PASSWORD`) лежат в `nextcloud-secret` рядом с паролем администратора. Deployment подключает `nextcloud-configmap` и `nextcloud-secret` целиком через `envFrom` и не ссылается на ConfigMap и Secret PostgreSQL. Минус такой схемы: пароль базы хранится в двух Secret, и при его смене нужно обновить оба.
- Добавлены пробы, у каждой своя задача:
  - `startupProbe` и `livenessProbe` проверяют только, что Apache принимает соединения на порту `http`. Startup даёт до 10 минут на первую установку, которая идёт до старта Apache. Liveness перезапускает контейнер, если Apache перестал отвечать. От базы она не зависит: при сбое PostgreSQL перезапуск контейнера ничего не исправит.
  - `readinessProbe` запрашивает `/status.php` и требует в ответе `"installed":true`. Пока Nextcloud не установлен или не может работать с базой, Pod не получает трафик из Service. Одного кода ответа мало: неустановленный Nextcloud тоже отвечает 200, только с `"installed":false`.
  - Readiness обращается к `http://localhost` изнутри контейнера. HTTP-проба kubelet пошла бы по IP пода, которого нет в доверенных доменах, и установленный Nextcloud ответил бы на `/status.php` кодом 400. `localhost` Nextcloud считает доверенным всегда.
- Init-контейнер `wait-for-postgres` ждёт, пока PostgreSQL ответит на `SELECT 1`. Автоустановка Nextcloud делает 11 попыток с паузой 10 секунд. Если база за это время не поднялась, контейнер падает, а `version.php` уже лежит в `emptyDir`. После перезапуска entrypoint образа видит этот файл, пропускает установку и запускает неустановленный Nextcloud.
- Лимит памяти поднят с 256Mi до 1Gi, а `/var/www/html` вынесен в том `emptyDir`. Почему - в разделе «Что пошло не так».

Пароль администратора генерируется при создании Secret, как и пароль PostgreSQL. Пароль базы копируется в `nextcloud-secret` из `postgres-secret`, поэтому `postgres-secret` должен уже существовать.

```bash
(
  set -eo pipefail
  nc_password=$(openssl rand -hex 16)
  pg_password=$(kubectl get secret postgres-secret -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 -d)
  test -n "$pg_password"
  sed -e "s/NEXTCLOUD_ADMIN_PASSWORD: \"\"/NEXTCLOUD_ADMIN_PASSWORD: \"$nc_password\"/" \
      -e "s/POSTGRES_PASSWORD: \"\"/POSTGRES_PASSWORD: \"$pg_password\"/" lr3/nextcloud.yml \
    | kubectl create -f -
)
```

### Проверка

```bash
kubectl rollout status deployment/nextcloud --timeout=600s
kubectl get configmap/nextcloud-configmap secret/nextcloud-secret deployment/nextcloud
kubectl get pods -l app=nextcloud
kubectl describe configmap/nextcloud-configmap
kubectl describe secret/nextcloud-secret     # значения скрыты, видны только размеры в байтах
kubectl describe deployment/nextcloud        # пробы и источники переменных окружения
kubectl logs deployment/nextcloud            # ход самоустановки Nextcloud

kubectl exec deployment/nextcloud -- curl -fsS -H 'Host: localhost' http://localhost/status.php
```

После установки `status.php` возвращает JSON с `"installed":true`.

- [x] Живой прогон в kind с Kubernetes `v1.37.0`.

```text
configmap/nextcloud-configmap created
secret/nextcloud-secret created
deployment.apps/nextcloud created
deployment "nextcloud" successfully rolled out

NAME                         READY   STATUS    RESTARTS   AGE
nextcloud-547b554bd7-zjg9s   1/1     Running   0          21s
postgres-b8bdcc774-nsrv9     1/1     Running   0          24s

{"installed":true,"maintenance":false,"needsDbUpgrade":false,"version":"34.0.6.2",...}

$ kubectl logs deployment/nextcloud
Initializing nextcloud 34.0.6.2 ...
New nextcloud instance
Installing with PostgreSQL database
Starting nextcloud installation
Nextcloud was successfully installed
Setting trusted domains…
System config value trusted_domains => 1 set to string 127.0.0.1
System config value trusted_domains => 2 set to string localhost
Initializing finished
... AH00163: Apache/2.4.71 (Debian) PHP/8.5.13 configured -- resuming normal operations
... "GET /status.php HTTP/1.1" 200 1053 "-" "kube-probe/1.37"
```

### Что пошло не так

Первый запуск шел с лимитами из методички: 256Mi памяти и без тома. Nextcloud установился, но при первом входе в веб-интерфейс начал строить превью файлов, и контейнер завершился с `OOMKilled`.

Kubernetes перезапустил контейнер, а вместе с контейнером пропала его файловая система, включая `config.php`. Nextcloud решил, что установлен впервые, и начал установку заново в базу, где уже были его таблицы. Таблицы принадлежали пользователю БД, созданному первой установкой, поэтому установка падала с ошибкой:

```text
SQLSTATE[42501]: Insufficient privilege: 7 ERROR:  permission denied for table oc_migrations
```

Исправления:

- лимит памяти поднят до 1Gi;
- `/var/www/html` смонтирован в `emptyDir`. Такой том живёт, пока жив Pod, поэтому перезапуск контейнера (из-за OOM или liveness-пробы) больше не стирает `config.php`.

Чтобы начать с чистой базы, Nextcloud удалён, PostgreSQL отмасштабирован до 0 и обратно до 1, и всё создано заново командами выше.

## Подключение извне

```bash
kubectl expose deployment nextcloud --type=NodePort --port=80
kubectl port-forward service/nextcloud 8080:80
```

В kind порт NodePort не проброшен на хост, поэтому вместо `minikube service nextcloud` используется `kubectl port-forward`. Nextcloud открывается на http://localhost:8080. Логин - `lab3_admin`, пароль выводит команда:

```bash
kubectl get secret nextcloud-secret -o jsonpath='{.data.NEXTCLOUD_ADMIN_PASSWORD}' | base64 -d; echo
```

![Nextcloud после входа](nextcloud-dashboard.png)

## Дашборд (шаг 3*)

Команда `minikube dashboard` есть только в minikube. В kind Kubernetes Dashboard ставится официальным манифестом, а для входа создаётся ServiceAccount из [dashboard-admin.yml](dashboard-admin.yml). Роль `cluster-admin` даёт полный доступ к кластеру, поэтому так можно делать только на локальном стенде.

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml
kubectl create -f lr3/dashboard-admin.yml
kubectl -n kubernetes-dashboard rollout status deployment/kubernetes-dashboard --timeout=300s
kubectl -n kubernetes-dashboard create token admin-user
kubectl -n kubernetes-dashboard port-forward service/kubernetes-dashboard 8443:443
```

Дашборд открывается на https://localhost:8443. Сертификат самоподписанный, браузер предупредит о нём. Для входа выбирается вариант Token и вставляется вывод `create token`. В пространстве имён `default` видны все созданные ранее объекты: Deployment, Pod, Service, ConfigMap и Secret для PostgreSQL и Nextcloud.

![Kubernetes Dashboard](k8s-dashboard.png)

## Дополнительные вопросы: проверка на стенде

**Порядок создания ресурсов.** Deployment Nextcloud ссылается только на свои ConfigMap и Secret, но PostgreSQL всё равно создают первым: при создании `nextcloud-secret` в него копируется пароль из `postgres-secret`. Если база ещё не готова, init-контейнер Nextcloud её подождёт.

**Масштабирование PostgreSQL до 0 и обратно до 1.**

```bash
kubectl scale deployment/postgres --replicas=0
kubectl scale deployment/postgres --replicas=1
```

- До масштабирования в базе была 131 таблица Nextcloud, после — 0.
- Вместе с базой пропала роль `oc_admin`. Её Nextcloud создал при установке и записал в `config.php`. В логе PostgreSQL каждое подключение заканчивается ошибкой `FATAL:  password authentication failed for user "oc_admin"`.
- Nextcloud отвечает `Internal Server Error` и на страницы, и на `/status.php`.
- Readiness-проба получает 500 и выводит Pod из Service (`0/1`, endpoint `ready=false`).
- В этом прогоне liveness тоже проверяла `/status.php` и перезапускала контейнер. Перезапуск не помогал: `config.php` лежит в `emptyDir` и переживает перезапуск контейнера, поэтому Nextcloud по-прежнему считал себя установленным и ходил в базу под несуществующей ролью. После этого liveness переведена на проверку порта Apache, чтобы сбой базы не вызывал бесполезных перезапусков.

Сам Nextcloud не восстановится. Его можно только переустановить с нуля, пересоздав Pod: `kubectl rollout restart deployment/nextcloud`. Вместе с Pod удаляется `emptyDir`, и установка начинается заново в пустую базу. Пользователи и файлы при этом теряются.

Чтобы данные переживали замену подов, постоянный том нужен обоим приложениям. PersistentVolumeClaim для PostgreSQL сохранит базу. Но `emptyDir` Nextcloud удаляется вместе с Pod, а с ним `config.php` и загруженные файлы. Новый Pod начнёт установку заново в базу, где уже есть таблицы Nextcloud, как в разделе «Что пошло не так». Поэтому для `/var/www/html` нужен свой PersistentVolumeClaim.

![Nextcloud после масштабирования PostgreSQL](nextcloud-after-scale.png)
