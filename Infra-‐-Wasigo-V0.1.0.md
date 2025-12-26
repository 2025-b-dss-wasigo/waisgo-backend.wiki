# PROYECTO WASIGO – ARQUITECTURA DEVOPS (AKS)

## Objetivo
Levantar una infraestructura cloud-native estable en Azure como base para continuar el desarrollo del backend y la posterior integración de módulos de seguridad y ciberseguridad de la aplicación WasiGo.

---

## Stack Tecnológico Local
- Azure CLI  
- Terraform  
- kubectl  
- Docker Desktop  

> Herramientas como Helm, Ansible y pipelines CI/CD se contemplan para versiones posteriores del proyecto.

---

## Infraestructura en Azure
- **Azure Kubernetes Service (AKS)**
  - 1 nodo `Standard_B2s`
  - Cluster apagable para control de costos
- **Azure Container Registry (ACR) – Basic**
  - Registro privado de imágenes Docker
- **Red y autenticación**
  - Integración AKS ↔ ACR mediante Managed Identity

---

## Arquitectura y Despliegue (V0.1.0)
- Separación de repositorios:
  - `wasigo-infra` → infraestructura y manifiestos Kubernetes
  - `wasigo-backend` → aplicación backend (NestJS)
- Dockerización del backend mediante **multi-stage builds**
- Publicación manual de imágenes en ACR
- Despliegue del backend en AKS mediante:
  - `Deployment`
  - `Service (ClusterIP)`
- Validación del flujo completo:
  - Docker → ACR → AKS

> En esta versión se valida el arranque del contenedor y la correcta inyección de variables de entorno mínimas.  
> La conexión a servicios externos (base de datos, cache, correo, etc.) queda fuera del alcance de V0.1.0.

---

## Observabilidad (Planificada)
- Prometheus  
- Grafana  
- Loki  

> La capa de observabilidad se implementará en una versión posterior del proyecto.

---

## Estrategia de Costos
- Apagado manual del cluster AKS con `az aks stop`
- Uso de instancias Burstable para entornos académicos
- Eliminación completa de recursos con `terraform destroy` cuando sea necesario

---

## Estado Actual del Proyecto (V0.1.0)
- Infraestructura base desplegada y validada en Azure
- Cluster AKS funcional y correctamente integrado con ACR
- Backend dockerizado y desplegado en Kubernetes (flujo validado)
- Control de costos aplicado mediante apagado del cluster
- Base sólida preparada para evolución a V0.2.0

---

## Próxima Iteración – V0.2.0
- Gestión de configuración mediante `ConfigMap` y `Secret`
- Integración de base de datos (PostgreSQL)
- Integración de servicios de cache (Redis)
- Exposición del backend mediante Ingress
- Automatización del build y despliegue con CI/CD