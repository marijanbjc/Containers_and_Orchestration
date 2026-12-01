# ЛР 3. PostgreSQL в Kubernetes

Шаги 1–3. [Методичка](https://github.com/Tasenko03/Containers-Orch/blob/d1512dd/lab3/docs/lab3.pdf)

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
