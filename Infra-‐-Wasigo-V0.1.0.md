# PROYECTO WASIGO – ARQUITECTURA DEVOPS (AKS)

## Objetivo
Levantar una infraestructura cloud-native estable en Azure como base para continuar el desarrollo de módulos de seguridad y ciberseguridad de la aplicación WasiGo.

## Stack Tecnológico Local
- Azure CLI
- Terraform
- kubectl
- Helm
- Ansible
- Docker Desktop

## Infraestructura en Azure
- Azure Kubernetes Service (AKS)
  - 1 nodo Standard_B2s
- Azure Container Registry (ACR) Basic
- Azure Database for PostgreSQL
  - Flexible Server
  - Burstable B1ms
- Redis (vía Helm)

## Red, Optimización y Despliegue
- Nginx Ingress Controller
- PgBouncer
- Docker Multi-stage builds
- CI/CD con GitHub Actions o GitLab CI

## Observabilidad
- Prometheus
- Grafana
- Loki

## Estrategia de Costos
- Apagado del cluster AKS con `az aks stop`
- Uso de instancias Burstable
- Eliminación completa de recursos con `terraform destroy`

## Estado Actual del Proyecto
- Infraestructura funcional y estable
- Backend operativo sobre Kubernetes
- Base preparada para integración de módulos de seguridad
- Pendiente implementación de controles avanzados de ciberseguridad