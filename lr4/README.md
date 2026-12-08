# лр 4. обработка заказов в kubernetes

перенёс в kubernetes обработку заказов из второй лабораторной. init-контейнер создаёт базу `dwh` и добавляет семь заказов в `shop`. раз в минуту приложение читает заказы через сервис `postgres`, считает итоги по завершённым заказам и сохраняет копию исходных данных в parquet.

## запуск

команды выполняются из корня репозитория. для локального кластера использовал colima.

```sh
colima start lab4 --kubernetes --runtime docker --cpu 2 --memory 3
docker --context colima-lab4 build -t lr4-etl:1 -f lr1/Dockerfile_good lr1
docker --context colima-lab4 build -t lr4-init:1 lr2
kubectl config use-context colima-lab4
```

при первом запуске создайте пространство имён и пароль для базы.

```sh
kubectl create namespace lab4
kubectl -n lab4 create secret generic postgres-secret \
  --from-literal=POSTGRES_PASSWORD="$(openssl rand -hex 24)"
```

если обновляете предыдущую версию лабы, вместо предыдущего блока возьмите пароль из старого секрета. тогда сохранённая на томе база примет подключение.

```sh
password=$(kubectl -n lab4 get secret orders-password -o go-template='{{.data.POSTGRES_PASSWORD | base64decode}}')
kubectl -n lab4 create secret generic postgres-secret --from-literal=POSTGRES_PASSWORD="${password:?}"
unset password
```

etl подключается к той же базе под тем же пользователем. создайте для него отдельный секрет с действующим паролем и примените манифесты.

```sh
password=$(kubectl -n lab4 get secret postgres-secret -o go-template='{{.data.POSTGRES_PASSWORD | base64decode}}')
kubectl -n lab4 create secret generic etl-secret --from-literal=POSTGRES_PASSWORD="${password:?}"
unset password
kubectl -n lab4 apply -f lr4/k8s
kubectl -n lab4 rollout status deployment/postgres
kubectl -n lab4 rollout status deployment/etl
```

`postgres-config` задаёт пользователя и имя базы. `etl-config` задаёт параметры подключения, целевую базу и интервал запуска. init-контейнер и приложение читают `etl-secret`. у postgres есть постоянный том. у приложения свой том `emptyDir` для выгрузок, поэтому они хранятся до удаления пода.

после успешного обновления старые ресурсы можно удалить.

```sh
kubectl -n lab4 delete configmap orders-config
kubectl -n lab4 delete secret orders-password
```

## проверка

```sh
kubectl -n lab4 get deploy,pod -l app.kubernetes.io/part-of=orders
kubectl -n lab4 get configmap/postgres-config configmap/etl-config secret/postgres-secret secret/etl-secret
kubectl -n lab4 get svc
kubectl -n lab4 get pvc -o custom-columns=CLAIM:.metadata.name,STATUS:.status.phase
kubectl -n lab4 logs deploy/etl -c init-db --tail=3
```

![поды, сервис, том и результат инициализации](cluster.png)

```sh
query='select * from customer_totals order by customer'
kubectl -n lab4 exec deploy/postgres -- psql -U admin -d dwh -c "$query"
kubectl -n lab4 exec deploy/etl -c etl -- ls data
```

![итоги по клиентам и файл выгрузки](orders.png)

## очистка

```sh
kubectl delete namespace lab4
colima delete lab4 --data --force
```
