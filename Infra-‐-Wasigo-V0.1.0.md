# PROYECTO WASIGO – ARQUITECTURA DEVOPS (AKS) V0.1.1

## Objetivo
Levantar una infraestructura cloud-native **soberana, escalable y optimizada en costos** en Azure, centralizando los servicios de datos, almacenamiento y observabilidad dentro de Kubernetes para demostrar una arquitectura **production-ready**, segura y trazable, alineada a buenas prácticas DevOps y GitOps para la aplicación WasiGo.

---

## Stack Tecnológico Local (Control)
* **Azure CLI & Terraform:** Gestión de nube e Infraestructura como Código (IaC).
* **kubectl & Helm:** Orquestación y despliegue de aplicaciones en el clúster.
* **Docker Desktop:** Construcción y empaquetado de imágenes multi-stage.
* **Lens / K9s:** (Interfaz UI/CLI) Torre de control local para monitoreo en tiempo real del clúster.
* **DBeaver / pgAdmin:** Gestión visual de bases de datos PostgreSQL.

---

## Infraestructura en Azure (Provisionada con Terraform)
* **Azure Kubernetes Service (AKS):**
  * 1 nodo **Standard_D2as_v5** (2 vCPU, 8 GB RAM).
  * OS Disk: **Standard SSD LRS** (32GB) optimizado para costos.
  * Diseño preparado para **escalado horizontal de nodos**.
* **Azure Container Registry (ACR):**
  * Nivel **Basic** para almacenamiento privado de imágenes Docker.
* **Managed Disks (Persistencia):**
  * Discos **Standard SSD** (32GB).
  * Separación lógica de persistencia:
    * PostgreSQL
    * MinIO
* **Red:**
  * 1 IP Pública Estática (**Standard SKU**) para el Ingress Controller.

---

## Servicios dentro de AKS (Self-Managed / Diseño Escalable)
* **PostgreSQL (CloudNativePG):**
  * Base de datos relacional gestionada por operador.
  * Persistencia mediante PVC.
  * Backups lógicos programados vía CronJob.
* **MinIO (S3 Compatible):**
  * Almacenamiento de objetos para imágenes de usuarios (.jpg, .png).
  * Despliegue single-tenant optimizado para bajo consumo.
* **Redis (Helm):**
  * Caché y gestión de sesiones.
  * Autenticación habilitada.
* **PgBouncer:**
  * Pool de conexiones optimizado.
  * Inyectado como sidecar por el operador.
* **Horizontal Pod Autoscaler (HPA):**
  * Escalado automático de Pods según métricas de CPU/RAM.
  * Preparado para escenarios productivos.

---

## Gestión, Red y Despliegue (GitOps & Operación)
* **ArgoCD:** Orquestador de despliegue continuo basado en GitOps.
* **Nginx Ingress Controller:** Gestión de tráfico entrante y balanceo de carga.
* **Cert-Manager:** Automatización de certificados SSL (HTTPS) con Let’s Encrypt.
* **Reloader:** Reinicio automático de Pods ante cambios en Secrets o ConfigMaps.
* **Kubernetes Secrets / Sealed Secrets:**
  * Gestión segura de credenciales (Google Maps, pasarela de pagos).
* **RBAC & ServiceAccounts:**
  * Control de acceso por namespaces.
  * Principio de menor privilegio.
* **Ansible:**
  * Automatización post-provisión del clúster (bootstrap).
  * Tareas operativas day-2 (backups, validaciones, restores).

---

## Observabilidad, Trazabilidad y Seguridad
* **Grafana Agent (Flow Mode):**
  * Métricas (Prometheus-compatible).
  * Logs (Loki).
  * Trazas distribuidas (Tempo).
* **OpenTelemetry:**
  * Instrumentación del backend.
  * Trazabilidad end-to-end (request → servicio → base de datos).
* **Trivy Operator:**
  * Escaneo continuo de vulnerabilidades.
* **Falco (Roadmap):**
  * Detección de comportamientos anómalos en tiempo real.
* **Network Policies:**
  * Aislamiento de tráfico entre servicios.
  * Modelo *deny-all* + reglas explícitas.

---

## Estrategia de Costos (Azure for Students)
* **Suspensión Programada del Clúster:**
  * Apagado fuera del horario de desarrollo mediante `az aks stop`.
* **Optimización de Nodo:**
  * Uso de **Standard_D2as_v5** para mayor RAM con costo controlado.
* **Consolidación de Servicios:**
  * Eliminación de dependencias PaaS externas.
* **Discos Económicos:**
  * Uso de Standard SSD LRS.
* **Presupuesto Estimado:**
  * **$25 – $30 USD/mes** (entorno académico y portafolio).

---

## Criterios de Producción Cubiertos
* Escalabilidad horizontal (HPA + diseño multi-nodo).
* Persistencia duradera y recuperación básica (backups).
* Observabilidad completa (métricas, logs y trazas).
* Seguridad (TLS, RBAC, escaneo de vulnerabilidades, aislamiento de red).
* Automatización total (IaC + GitOps).
* Optimización de costos.

---

## Limitaciones Conocidas (V0.1.x)
* Clúster de un solo nodo (SPOF controlado).
* Alta disponibilidad lógica limitada por el entorno académico.
* Enfoque en diseño productivo más que en carga real.

---

## Estado Actual del Proyecto
* [x] Diseño de arquitectura optimizada **V0.1.1** finalizado.
* [x] Definición de stack tecnológico con enfoque productivo.
* [x] Estrategia de costos validada.
* [ ] **Siguiente Paso:** Ejecución de Terraform y despliegue base de AKS + ArgoCD.

---

*Proyecto académico y de portafolio – Equipo de Infraestructura WasiGo – 2024/2025*
