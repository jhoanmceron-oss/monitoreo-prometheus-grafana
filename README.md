# Monitoreo con Prometheus y Grafana

Práctica de monitoreo usando Docker Compose con Prometheus, Grafana y Node Exporter.

## Servicios
- **Prometheus** → recolecta métricas (puerto 9090)
- **Grafana** → visualiza las métricas (puerto 3000)
- **Node Exporter** → expone métricas del sistema (puerto 9100)

## Cómo ejecutar
```bash
docker-compose up -d
```

## Acceso
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000 (usuario: admin / contraseña: admin)
