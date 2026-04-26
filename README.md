# Práctica sencilla de monitoreo con Grafana y Prometheus usando Docker

## Objetivo
Levantar un ambiente básico de monitoreo con Docker Compose, usando:

- Prometheus para recolectar métricas.
- Node Exporter para exponer métricas del sistema/contenedor.
- Grafana para visualizar las métricas en un dashboard.

## Requisitos

- Tener Docker instalado.
- Tener Docker Compose instalado o usar `docker compose`.

## Estructura del proyecto

```text
practica-grafana-prometheus/
├── docker-compose.yml
├── prometheus.yml
├── README.md
└── grafana/
    ├── dashboards/
    │   └── monitoreo-basico.json
    └── provisioning/
        ├── dashboards/
        │   └── dashboard.yml
        └── datasources/
            └── datasource.yml
```

## Pasos para ejecutar la práctica

### 1. Abrir terminal en la carpeta del proyecto

```bash
cd practica-grafana-prometheus
```

### 2. Levantar los servicios

```bash
docker compose up -d
```

Si tu versión usa el comando antiguo:

```bash
docker-compose up -d
```

### 3. Verificar contenedores

```bash
docker ps
```

Deben aparecer estos contenedores:

- prometheus
- grafana
- node-exporter

## Accesos

### Prometheus

Abrir en el navegador:

```text
http://localhost:9090
```

Para validar que Prometheus está recolectando datos:

1. Entrar a Status > Targets.
2. Verificar que `prometheus` y `node-exporter` estén en estado `UP`.

### Grafana

Abrir en el navegador:

```text
http://localhost:3000
```

Credenciales:

```text
Usuario: admin
Contraseña: admin
```

Grafana puede pedir cambiar la contraseña al entrar por primera vez. Puedes cambiarla o saltar el paso.

## Dashboard incluido

El proyecto ya incluye un dashboard automático llamado:

```text
Monitoreo básico con Prometheus y Grafana
```

Este dashboard muestra:

- Uso de CPU.
- Uso de memoria RAM.
- Uso de disco.
- Tráfico de red recibido.

## Consultas PromQL de prueba

Puedes probar estas consultas en Prometheus o Grafana:

```promql
up
```

```promql
node_cpu_seconds_total
```

```promql
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100
```

```promql
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

## Apagar la práctica

```bash
docker compose down
```

Si usas el comando antiguo:

```bash
docker-compose down
```

## Resultado esperado

Al finalizar, tendrás un entorno básico de monitoreo funcionando localmente con Prometheus recolectando métricas y Grafana mostrando visualizaciones mediante un dashboard automático.
