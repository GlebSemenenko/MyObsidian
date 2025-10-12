
- Docker-compose.yaml - это файл, позволяет управлять контейнерами докер из программы.

---
#### Составление Docker-compose.yaml

Указываем версию формата файла, сейчас это поле устарело
- version: '3.8'

```
version: '3.8'
```

---
Определяем контейнеры, которые будут использоваться в приложении.
- services
```
services:
	web:
		image: inginx:latest
```

---
Настраиваем сети для приложения 
- networks
- [[Сети в Docker]]
```
networks:
	my_network:
		driver: bridge
```

---
Команда запуска по умолчанию #todo 
- command
---
Тома
- volumes
- [[Docker Volumes]]
```
```

---
Переменные окружения
- enviroment
```
```

---
Порты
- ports
 ---
Зависимости 
- depends_on
---
Контекст сборки

---
#### Docker-compose.yaml на все случаи жизни

```
version: '3.8'

services:
  postgres:
    image: postgres:latest
    restart: always
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: mydb
    ports:
      - "5432:5432"

  clickhouse:
    image: yandex/clickhouse-server:latest
    restart: always
    ports:
      - "8123:8123"
      - "9000:9000"
    volumes:
      - clickhouse_data:/var/lib/clickhouse

  kafka:
    image: wurstmeister/kafka:latest
    restart: always
    environment:
      KAFKA_ADVERTISED_LISTENERS: INSIDE://kafka:9092,OUTSIDE://localhost:9094
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: INSIDE:PLAINTEXT,OUTSIDE:PLAINTEXT
      KAFKA_LISTENERS: INSIDE://0.0.0.0:9092,OUTSIDE://0.0.0.0:9094
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
    ports:
      - "9094:9094"
    depends_on:
      - zookeeper

  zookeeper:
    image: wurstmeister/zookeeper:latest
    restart: always
    ports:
      - "2181:2181"

  redis:
    image: redis:latest
    restart: always
    ports:
      - "6379:6379"

volumes:
  clickhouse_data:

```