# Л08. Docker compose
Многоконтейнерные приложения с использованием Compose

Практика:

Создать два стека:
1. Flask+redis– веб-приложение со счетчиком входов
2. Prometheus+grafana– сервер мониторинга

собираем веб-приложение (flask+redis)

структура каталога compose
```
├── app.py
├── compose.yaml
├── dockerfile
└── requirements.txt
```
app.py
```
import time
import redis
from flask import Flask

app = Flask(__name__)
cache = redis.Redis(host='redis', port=6379)

def get_hit_count():
    return cache.incr('hits')

@app.route('/')
def hello():
    count = get_hit_count()
    return 'Hello World! I have been seen {} times.\n'.format(count)
```
compose.yaml
```
---
services:
  web:
    build: .
    ports:
      - "8000:5000"
  redis:
    image: "redis:alpine"
```
dockerfile
```
#syntax=docker/dockerfile:1
FROM python:3.10-alpine
WORKDIR /code
ENV FLASK_APP=app.py
ENV FLASK_RUN_HOST=0.0.0.0
RUN apk add --no-cache gcc musl-dev linux-headers
COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt
EXPOSE 5000
COPY app.py .
CMD ["flask", "run", "--debug"]
```
requirements.txt
```
flask
redis
```
Проверяем

![img](file_lab8/compose1.PNG)
![img](file_lab8/compose2.PNG)
![img](file_lab8/compose3.PNG)
![img](file_lab8/compose4.PNG)

собираем мониторинг (prometheus+grafana)

структура каталога prom
```
├── compose.yaml
├── grafana
│   └── datasource.yml
├── prometheus
│   └── prometheus.yml
```
compose.yaml
```
services:
  prometheus:
    image: prom/prometheus
    container_name: prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
    ports:
      - 9090:9090
    restart: unless-stopped
    volumes:
    - ./prometheus:/etc/prometheus
    - prom_data:/prometheus
  grafana:
    image: grafana/grafana
    container_name: grafana
    ports:
      - 3000:3000
    restart: unless-stopped
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=grafana
    volumes:
      - ./grafana:/etc/grafana/provisioning/datasources
      - grafana_data:/var/lib/grafana
volumes:
  prom_data:
  grafana_data:
```
datasource.yml
```
apiVersion: 1

datasources:
- name: Prometheus
  type: prometheus
  url: http://prometheus:9090
  isDefault: true
  access: proxy
  editable: true
```
prometheus.yml
```
global:
  scrape_interval: 5s
  scrape_timeout: 3s
  evaluation_interval: 15s
alerting:
  alertmanagers:
  - static_configs:
    - targets: []
    scheme: http
    timeout: 10s
    api_version: v2
scrape_configs:
- job_name: prometheus
  honor_timestamps: true
  scrape_interval: 15s
  scrape_timeout: 10s
  metrics_path: /metrics
  scheme: http
  static_configs:
  - targets:
    - localhost:9090
```
Проверяем
![img](file_lab8/prom1.PNG)
![img](file_lab8/prom2.PNG)
![img](file_lab8/prom3.PNG)

добавляем в compose.yaml описание нового контейнера - blackbox
```
---
services:
  prometheus:
    image: prom/prometheus
    container_name: prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
    ports:
      - 9090:9090
    restart: unless-stopped
    volumes:
    - ./prometheus:/etc/prometheus
    - prom_data:/prometheus
  grafana:
    image: grafana/grafana
    container_name: grafana
    ports:
      - 3000:3000
    restart: unless-stopped
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=grafana
    volumes:
      - ./grafana:/etc/grafana/provisioning/datasources
      - grafana_data:/var/lib/grafana
  
  blackbox:
    image: prom/blackbox-exporter
    container_name: blackbox
    ports:
      - 9115:9115
      
volumes:
  prom_data:
  grafana_data:
```
обновляем prometheus
```
---
global:
  scrape_interval: 5s
  scrape_timeout: 3s
  evaluation_interval: 15s
alerting:
  alertmanagers:
  - static_configs:
    - targets: []
    scheme: http
    timeout: 10s
    api_version: v2
scrape_configs:
- job_name: prometheus
  honor_timestamps: true
  scrape_interval: 15s
  scrape_timeout: 10s
  metrics_path: /metrics
  scheme: http
  static_configs:
  - targets:
    - localhost:9090

- job_name: blackbox-http 
  metrics_path: /probe 
  params: 
    module: [http_2xx] 
  static_configs: 
    - targets: 
      - http://10.0.2.15:8000
      - https://etis.psu.ru 
      - https://student.psu.ru 
  relabel_configs: 
    - source_labels: [__address__] 
      target_label: __param_target 
    - source_labels: [__param_target] 
      target_label: instance 
    - target_label: __address__ 
      replacement: blackbox:9115
```
проверяем
![img](file_lab8/prom4.PNG)
![img](file_lab8/prom5.PNG)
![img](file_lab8/prom6.PNG)
![img](file_lab8/prom7.PNG)

### Доп. задание
● Добавить в flask приложение endpoint для нативной выдачи Prometheus
метрик

● Добавить в Prometheus сбор этих метри

● Добавить в Grafana график кол-ва посещений сайта в секунду/минуту

(app.py) добавляем в приложение endpoint для метрик
```
import time
import redis
from flask import Flask, make_response
import socket

app = Flask(__name__)
cache = redis.Redis(host='redis', port=6379)

def get_hit_count() -> int:
    return int(cache.get('hits') or 0)

def  incr_hit_count() -> int:
    return cache.incr('hits')

@app.route('/metrics')
def metrics():
    metrics = f'''
# HELP view_count Flask-Redis-App visit counter
# TYPE view_count counter
view_count{{service="Flask-Redis-App"}} {get_hit_count()}
''' #sic double quotes in label
    response = make_response(metrics, 200)
    response.mimetype = "text/plain"
    return response

@app.route('/')
def hello():
    incr_hit_count()
    count = get_hit_count()
    return 'Hello World! I have been seen {} times. My name is: {}\n'.format(count, socket.gethostname())
```
проверяем
![img](file_lab8/res1.PNG)
![img](file_lab8/res2.PNG)

добавляем цель в prometheus.yaml
```
global:
  scrape_interval: 5s
  scrape_timeout: 3s
  evaluation_interval: 15s
alerting:
  alertmanagers:
  - static_configs:
    - targets: []
    scheme: http
    timeout: 10s
    api_version: v2
scrape_configs:
- job_name: prometheus
  honor_timestamps: true
  scrape_interval: 15s
  scrape_timeout: 10s
  metrics_path: /metrics
  scheme: http
  static_configs:
  - targets:
    - localhost:9090

- job_name: view_total
  metrics_path: /metrics
  scrape_interval: 15s
  scrape_timeout: 10s
  static_configs:
  - targets: [ '10.0.2.15:8000' ]
    labels:
      service: 'Flask-Redis-App'
      
- job_name: blackbox-http 
  metrics_path: /probe 
  params: 
    module: [http_2xx] 
  static_configs: 
    - targets: 
      - http://10.0.2.15:8000
      - https://etis.psu.ru 
      - https://student.psu.ru 
  relabel_configs: 
    - source_labels: [__address__] 
      target_label: __param_target 
    - source_labels: [__param_target] 
      target_label: instance 
    - target_label: __address__ 
      replacement: blackbox:9115
```
проверяем
![img](file_lab8/res3.PNG)


