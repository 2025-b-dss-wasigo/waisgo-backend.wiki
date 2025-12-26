# PROYECTO WASIGO – ARQUITECTURA DEVOPS (AKS) V0.1.0

## Objetivo
Levantar una infraestructura cloud-native **soberana y optimizada en costos** en Azure, centralizando los servicios de datos y almacenamiento dentro de Kubernetes para maximizar el control, el aprendizaje DevOps y la seguridad de la aplicación WasiGo.

---

## Stack Tecnológico Local (Control)
* **Azure CLI & Terraform:** Gestión de nube e Infraestructura como Código (IaC).
* **kubectl & Helm:** Orquestación y despliegue de aplicaciones en el clúster.
* **Docker Desktop:** Construcción y empaquetado de imágenes multi-stage.
* **Lens / K9s:** (**Interfaz UI/CLI**) Torre de control local para monitoreo en tiempo real del clúster.
* **DBeaver / pgAdmin:** Gestión visual de bases de datos PostgreSQL.

---

## Infraestructura en Azure (Provisionada con Terraform)
* **Azure Kubernetes Service (AKS):**
    * 1 nodo **Standard_B2s** (2 vCPU, 4GB RAM).
    * OS Disk: **Standard SSD LRS** (32GB) para optimización de presupuesto.
* **Azure Container Registry (ACR):** Nivel **Basic** para almacenamiento privado de imágenes Docker.
* **Managed Disks (Persistencia):** 1 disco **Standard SSD** (32GB) dedicado a la persistencia de datos (Postgres y MinIO).
* **Red:** 1 IP Pública Estática (Standard SKU) para el Ingress Controller.

---

## Servicios dentro de AKS (Self-Managed / Alta Disponibilidad)
* **PostgreSQL (vía CloudNativePG):** Motor de base de datos relacional gestionado por operador con persistencia en disco.
* **MinIO (S3 Compatible):** (**Interfaz Web**) Servidor de objetos para imágenes (.jpg, .png) de usuarios.
* **Redis (vía Helm):** Sistema de caché y gestión de sesiones en memoria.
* **PgBouncer:** Pool de conexiones optimizado (inyectado como sidecar por el operador).

---

## Gestión, Red y Despliegue (GitOps & UI)
* **ArgoCD:** (**Interfaz Web**) Orquestador de despliegue continuo (CD) basado en el modelo GitOps.
* **Nginx Ingress Controller:** Gestión de tráfico entrante y balanceo de carga.
* **Cert-Manager:** Automatización de certificados SSL (**HTTPS**) gratuitos mediante Let's Encrypt.
* **Reloader:** Reinicio automático de Pods tras actualizaciones en Secrets o ConfigMaps.
* **Kubernetes Secrets:** Almacenamiento seguro de API Keys (Google Maps y Pasarela de Pagos).

---

## Ciberseguridad y Observabilidad (Roadmap V0.2.0)
* **Falco:** Detección de intrusos y comportamientos anómalos en tiempo real.
* **Trivy Operator:** Escaneo constante de vulnerabilidades en imágenes y configuración.
* **Stack LGP (Slim):** Loki (Logs), Grafana (Dashboards) y Prometheus (Métricas) en versiones optimizadas para baja RAM.

---

## Estrategia de Costos (Plan Azure for Students)
* **Suspensión Programada:** Apagado total del clúster con `az aks stop` fuera de horas de desarrollo.
* **Consolidación de Servicios:** Ahorro del 60% al evitar servicios PaaS externos (Postgres/Storage gestionados).
* **Discos Económicos:** Uso de Standard SSD LRS en lugar de Premium SSD.
* **Presupuesto Estimado:** **$20.00 - $25.00 USD/mes** (Extensión de vida de créditos a ~4-5 meses).

---

## Estado Actual del Proyecto
* [x] Diseño de arquitectura optimizada V0.1.0 finalizado.
* [x] Definición de stack tecnológico con interfaces visuales (Argo, MinIO, pgAdmin).
* [x] Estrategia de persistencia de datos validada.
* [ ] **Siguiente Paso:** Ejecución de Terraform para provisión de infraestructura base.

---
*Generado por el Equipo de Infraestructura WasiGo - 2024*