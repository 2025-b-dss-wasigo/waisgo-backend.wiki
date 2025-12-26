# PROYECTO WASIGO – ARQUITECTURA DEVOPS (AKS) V0.1.2

## Objetivo
Levantar una infraestructura cloud-native soberana, segura y optimizada en costos sobre Azure, utilizando Kubernetes como plano de control principal y un enfoque GitOps, con el objetivo de demostrar una arquitectura production-ready, trazable y alineada a buenas prácticas DevOps para la aplicación WasiGo.

## Stack Tecnológico Local (Control)
* Azure CLI & Terraform: Aprovisionamiento de infraestructura en Azure mediante Infraestructura como Código (IaC).
* kubectl & Helm: Operación y despliegue de recursos dentro del clúster Kubernetes.
* Docker Desktop: Construcción de imágenes Docker multi-stage para el backend.
* Lens / K9s: Observabilidad operativa y control del estado del clúster en tiempo real.
* DBeaver / pgAdmin: Gestión y validación de bases de datos PostgreSQL.

## Infraestructura en Azure (Provisionada con Terraform)
* Azure Kubernetes Service (AKS):
  * Clúster con 1 nodo Standard_D2as_v5 (2 vCPU, 8 GB RAM).
  * Sistema operativo con disco Standard SSD LRS (32GB).
  * Diseño preparado para escalado horizontal futuro.
* Azure Container Registry (ACR):
  * Registro privado de imágenes Docker (SKU Basic).
* Red:
  * IP pública estática Standard SKU dedicada al Ingress Controller.
* Persistencia (Diseño):
  * Uso de Managed Disks Standard SSD para servicios de datos (PostgreSQL, MinIO).

## Gestión de Tráfico, Seguridad Perimetral y GitOps
* ArgoCD:
  * Orquestación completa del despliegue bajo el modelo GitOps.
  * El estado del clúster se deriva exclusivamente del repositorio Git.
* Nginx Ingress Controller:
  * Gestión del tráfico entrante HTTP/HTTPS.
* Cert-Manager + Let’s Encrypt:
  * Emisión automática de certificados TLS.
  * HTTPS funcional y validado para el backend.
* GitOps real:
  * No se aplican manifests manualmente en producción.
  * ArgoCD actúa como única fuente de verdad.

## Gestión de Configuración y Secretos
* ConfigMaps:
  * Variables de entorno no sensibles del backend.
* Sealed Secrets (Bitnami):
  * Controller desplegado en el clúster.
  * Secretos versionados en Git en formato cifrado.
  * Descifrado exclusivo dentro del clúster Kubernetes.
* Principio aplicado:
  * Git nunca contiene credenciales en texto plano.
  * Separación estricta entre configuración y secretos.

## Backend (Aplicación)
* Backend real desplegado en AKS:
  * Imagen almacenada en ACR.
  * Despliegue gestionado por ArgoCD.
* Inyección de configuración:
  * ConfigMap + Secret (derivado de SealedSecret).
* Estado actual del backend:
  * La aplicación arranca correctamente.
  * Los módulos y dependencias se inicializan sin errores.
  * El backend reintenta la conexión a la base de datos, la cual aún no está desplegada.
* Conclusión técnica:
  * El comportamiento es correcto y esperado en una arquitectura cloud-native.

## Servicios dentro de AKS (Estado Actual)
* PostgreSQL (CloudNativePG):
  * Definido arquitectónicamente.
  * Pendiente de implementación.
* Redis:
  * Definido como caché y gestor de sesiones.
  * Pendiente de implementación.
* MinIO (S3 Compatible):
  * Definido como almacenamiento de objetos.
  * Pendiente de implementación.
* PgBouncer:
  * Considerado como optimizador de conexiones PostgreSQL.
  * Pendiente.
* Horizontal Pod Autoscaler (HPA):
  * Definido para fases posteriores.
  * Pendiente de implementación.

## Observabilidad, Trazabilidad y Seguridad (Roadmap)
* Observabilidad:
  * Grafana Agent (Flow Mode) para métricas, logs y trazas.
  * Loki y Tempo definidos como backend de observabilidad.
* Trazabilidad:
  * Instrumentación del backend con OpenTelemetry (pendiente).
* Seguridad:
  * TLS perimetral implementado.
  * RBAC básico activo.
  * Trivy Operator y Falco definidos como siguientes fases.
  * Network Policies planificadas bajo modelo deny-all.

## Estrategia de Costos (Azure for Students)
* Optimización activa de costos:
  * Uso de un nodo con alta relación RAM/precio.
* Suspensión del clúster fuera del horario de desarrollo:
  * az aks stop / az aks start.
* Consolidación de servicios:
  * Preferencia por soluciones auto-gestionadas en Kubernetes.
* Presupuesto estimado:
  * 25 – 30 USD mensuales (entorno académico y portafolio).

## Criterios de Producción Cubiertos (A la Fecha)
* Infraestructura como Código (Terraform).
* Despliegue GitOps (ArgoCD).
* Seguridad perimetral con TLS.
* Gestión segura de secretos.
* Backend real desplegado en Kubernetes.
* Diseño preparado para escalabilidad y observabilidad.

## Limitaciones Conocidas (V0.1.x)
* Clúster de un solo nodo (SPOF controlado).
* Alta disponibilidad limitada por el entorno académico.
* Servicios de datos aún no desplegados.
* Enfoque en arquitectura y buenas prácticas más que en carga real.

## Estado Actual del Proyecto
* [x] Infraestructura base en Azure provisionada con Terraform.
* [x] AKS operativo con Ingress y HTTPS funcional.
* [x] GitOps implementado con ArgoCD.
* [x] Backend real desplegado y configurado de forma segura.
* [x] Gestión de secretos con Sealed Secrets.
* [ ] Siguiente Paso: Implementación de PostgreSQL mediante CloudNativePG.
* [ ] Integración de Redis y estabilización completa del backend.
* [ ] Observabilidad, probes y escalabilidad automática.

Proyecto académico y de portafolio – Equipo de Infraestructura WasiGo – 2024/2025
