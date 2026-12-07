# Насколько HTTP/3 быстрее HTTP/2 на сети с потерями пакетов?

## Описание проекта

Сравнение производительности HTTP/2 и HTTP/3 в условиях потерь пакетов. Стенд на Docker Compose: nginx с поддержкой HTTP/2 и HTTP/3, клиент с curl, поддерживающим оба протокола, и сайдкар, применяющий потери пакетов через `tc netem` на исходящий интерфейс клиента.

## Запуск

### 1. Сгенерировать самоподписанный сертификат

```
mkdir -p ssl && cd ssl
unset OPENSSL_CONF
export MSYS_NO_PATHCONV=1
openssl req -x509 -newkey rsa:2048 -noenc -days 365 \
  -keyout server.key -out server.crt \
  -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
cd ..

# для Git Bash, на Linux/macOS строки unset и export не потребуются
```

### 2. Поднять стенд

```
docker compose up -d
docker ps
# все три контейнера должны быть в статусе Up
```

### 3. Проверка работы протоколов

```
docker compose exec client curl -k -s -o /dev/null -w "%{http_version}\n" --http2 https://nginx/
# ожидаемый ответ: 2

docker compose exec client curl -k -s -o /dev/null -w "%{http_version}\n" --http3-only https://nginx/
# ожидаемый ответ: 3
```
### 4. Тесты

```
# применить 1% потерь пакетов
docker compose exec netem-client tc qdisc add dev eth0 root netem loss 1%
# проверить применилось ли правило
docker compose exec netem-client tc -s qdisc show dev eth0

# HTTP/2, 10 запросов
docker compose exec client sh -c "for i in 1 2 3 4 5 6 7 8 9 10; do curl -k --http2 -s -o /dev/null -w 'h2 %{time_total}\n' https://nginx/; done"

# HTTP/3, 10 запросов
docker compose exec client sh -c "for i in 1 2 3 4 5 6 7 8 9 10; do curl -k --http3-only -s -o /dev/null -w 'h3 %{time_total}\n' https://nginx/; done"

# изменить потери на 3% и 5%
docker compose exec netem-client tc qdisc change dev eth0 root netem loss 3%
docker compose exec netem-client tc qdisc change dev eth0 root netem loss 5%

# очистить правило после завершения тестов
docker compose exec netem-client tc qdisc del dev eth0 root