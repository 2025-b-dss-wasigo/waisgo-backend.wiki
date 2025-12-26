# PROYECTO WASIGO – ARQUITECTURA DEVOPS (AKS)  
---

## Objetivo
Evolucionar la infraestructura validada en V0.1.0 hacia un entorno funcional,
integrando servicios externos reales (base de datos) y una gestión adecuada
de configuración y secretos en Kubernetes.

---

## Alcance de la Versión V0.2.0
- Integración de base de datos PostgreSQL gestionada en Azure
- Gestión de variables de entorno mediante ConfigMap y Secret
- Despliegue del backend en AKS con conexión real a la base de datos
- Mantener control de costos y simplicidad arquitectónica

---

## Decisión Arquitectónica Clave
### PostgreSQL gestionado (Azure PostgreSQL Flexible Server)

Se utiliza PostgreSQL como servicio administrado **fuera de Kubernetes**.

**Justificación:**
- Menor complejidad operativa (sin StatefulSets)
- Menor consumo de recursos del nodo AKS
- Mejor alineación con entornos académicos y Azure for Students
- Enfoque en DevOps y no en administración de bases de datos

---

## Arquitectura V0.2.0

- **AKS**
  - Ejecuta únicamente el backend (stateless)
- **ACR**
  - Almacena la imagen Docker del backend
- **Azure PostgreSQL Flexible Server**
  - Base de datos principal del sistema
- **Kubernetes**
  - `Deployment` para el backend
  - `Service (ClusterIP)`
  - `ConfigMap` para configuración no sensible
  - `Secret` para credenciales y secretos

---

## Gestión de Configuración
- Variables no sensibles: `ConfigMap`
- Variables sensibles: `Secret`
- Eliminación completa del uso de `.env` en producción
- Configuración inyectada en runtime

---

## Flujo de Despliegue V0.2.0
1. Backend dockerizado y publicado en ACR
2. Creación de PostgreSQL Flexible Server en Azure
3. Definición de `Secret` con credenciales de base de datos
4. Definición de `ConfigMap` con parámetros de configuración
5. Actualización del `Deployment` del backend
6. Backend desplegado y conectado a PostgreSQL
7. Validación mediante logs y estado del Pod

---

## Estrategia de Costos
- Uso de instancias Burstable (`B1ms`, `B2s`)
- Apagado manual del cluster AKS cuando no esté en uso (`az aks stop`)
- Infraestructura mínima necesaria para desarrollo y pruebas

---

## Estado Esperado al Final de V0.2.0
- Backend ejecutándose correctamente en AKS
- Conexión exitosa a PostgreSQL en Azure
- Gestión correcta de configuración y secretos
- Base sólida para futuras iteraciones (Redis, Ingress, CI/CD)
