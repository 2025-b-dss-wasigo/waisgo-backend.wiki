# PROYECTO WASIGO – ARQUITECTURA DEVOPS (AKS) V0.1.2

## Objetivo
Levantar una infraestructura cloud-native soberana, segura y optimizada en costos sobre Azure, utilizando Kubernetes como plano de control principal y un enfoque GitOps, con el objetivo de demostrar una arquitectura production-ready, trazable y alineada a buenas prácticas DevOps para la aplicación WasiGo, diferenciando claramente los modos de operación de desarrollo y producción académica sin duplicar infraestructura.

## Enfoque de Entornos (DEV y Producción Académica)
El proyecto adopta un modelo de **arquitectura única con modos de operación diferenciados**, evitando la duplicación de entornos para optimizar costos en un contexto académico.

### Modo Desarrollo (DEV)
- Clúster activo únicamente durante sesiones de desarrollo.
- Servicios desplegados con configuraciones flexibles.
- Migraciones de base de datos ejecutadas de forma controlada por el desarrollador.
- Observabilidad básica orientada a debugging.
- Permite iteración rápida y validación funcional.

### Modo Producción Académica (DEMO / DEFENSA)
- Misma infraestructura y mismos manifiestos que el entorno de desarrollo.
- Configuración estable y congelada.
- Acceso restringido y sin intervención manual directa.
- Enfoque en reproducibilidad, seguridad y trazabilidad.
- Demostración de readiness productivo sin carga real.

Este enfoque garantiza replicabilidad, consistencia arquitectónica y control de costos.

## Stack Tecnológico Local (Control)
- Azure CLI & Terraform: Gestión de nube e Infraestructura como Código (IaC).
- kubectl & Helm: Orquestación y despliegue de aplicaciones dentro del clúster.
- Docker Desktop: Construcción de imágenes Docker multi-stage del backend.
- Lens / K9s: Observabilidad operativa y control del estado del clúster.
- DBeaver / pgAdmin: Gestión y validación de bases de datos PostgreSQL.

## Infraestructura en Azure (Provisionada con Terraform)
- Azure Kubernetes Service (AKS):
  - Clúster con 1 nodo Standard_D2as_v5 (2 vCPU, 8 GB RAM).
  - Disco del sistema operativo Standard SSD LRS (32GB).
  - Diseño preparado para escalado horizontal.
- Azure Container Registry (ACR):
  - Nivel Basic para almacenamiento privado de imágenes Docker.
- Managed Disks:
  - Discos Standard SSD (32GB).
  - Separación lógica de persistencia:
    - PostgreSQL
    - MinIO
- Red:
  - IP Pública Estática Standard SKU para el Ingress Controller.

## Servicios dentro de AKS (Self-Managed)
- PostgreSQL (CloudNativePG):
  - Base de datos relacional gestionada por operador.
  - Persistencia mediante Persistent Volume Claims.
  - Separación de roles para aplicación y migraciones.
  - Diseño replicable entre desarrollo y producción académica.
- MinIO (S3 Compatible):
  - Almacenamiento de objetos para recursos de la aplicación.
  - Despliegue single-tenant optimizado para bajo consumo.
- Redis:
  - Caché y gestión de sesiones.
  - Autenticación habilitada.
- Horizontal Pod Autoscaler (HPA):
  - Preparado para escalado automático basado en métricas.
  - Activación diferida según fase del proyecto.

## Gestión, Red y Despliegue (GitOps & Operación)
- ArgoCD:
  - Orquestación de despliegues mediante GitOps.
  - Repositorio Git como fuente única de verdad.
- Nginx Ingress Controller:
  - Gestión de tráfico entrante y balanceo de carga.
- Cert-Manager:
  - Automatización de certificados TLS con Let’s Encrypt.
- Kubernetes Secrets y Sealed Secrets:
  - Gestión segura de credenciales y secretos sensibles.
  - Compatibilidad con repositorios públicos.
- RBAC y ServiceAccounts:
  - Control de acceso por namespaces.
  - Principio de menor privilegio.
- Ansible:
  - Automatización post-provisión del clúster.
  - Tareas operativas day-2 (validaciones, mantenimiento).

## Observabilidad, Seguridad y Trazabilidad
- Grafana Agent (Flow Mode):
  - Recolección de métricas, logs y trazas.
- OpenTelemetry:
  - Instrumentación del backend.
  - Trazabilidad end-to-end (request → servicio → base de datos).
- Trivy Operator:
  - Escaneo continuo de vulnerabilidades.
- Network Policies:
  - Aislamiento de tráfico entre servicios.
  - Modelo deny-all con reglas explícitas.
- Falco (Roadmap):
  - Detección de comportamientos anómalos en tiempo real.

## Estrategia de Costos
- Uso de un único clúster para todas las fases del proyecto.
- Apagado programado del clúster fuera del horario de trabajo.
- Eliminación de dependencias PaaS externas.
- Uso de discos Standard SSD LRS.
- Presupuesto estimado: 25 – 30 USD mensuales.

## Criterios de Producción Cubiertos
- Arquitectura cloud-native reproducible.
- Seguridad mediante TLS, RBAC y gestión de secretos.
- Persistencia y separación de responsabilidades en base de datos.
- Automatización completa mediante IaC y GitOps.
- Observabilidad y trazabilidad integradas.
- Optimización de costos sin comprometer buenas prácticas.

## Limitaciones Conocidas
- Clúster de un solo nodo (SPOF controlado).
- Alta disponibilidad lógica limitada por el entorno académico.
- Enfoque en diseño y operación más que en carga real.

## Estado Actual del Proyecto
- [x] Arquitectura base AKS validada.
- [x] Exposición segura del backend con TLS.
- [x] Integración de GitOps con ArgoCD.
- [x] Gestión segura de secretos con Sealed Secrets.
- [ ] Implementación de PostgreSQL con CloudNativePG.
- [ ] Ejecución de migraciones y hardening de base de datos.
- [ ] Integración completa del backend con persistencia real.

Proyecto académico y de portafolio – Equipo de Infraestructura WasiGo – 2024/2025
