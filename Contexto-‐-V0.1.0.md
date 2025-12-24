# WasiGo Backend – Mapa de Actividades y Estado del Proyecto

**Proyecto:** WasiGo Backend (NestJS)  
**Autor:** Ariel Justin Amaguaña Toapanta  
**Versión:** V0.2.x  
**Última actualización:** Diciembre 2025  

Este documento describe:
- Qué funcionalidades **ya están implementadas**
- Qué funcionalidades **faltan por implementar**
- A qué **reglas de negocio (RN-XXX)** se relaciona cada actividad

---

## 1. Registro, Autenticación y Seguridad

### ✅ Implementado
- [x] Registro de usuario
- [x] Validación estricta de campos (nombre, apellido, celular, contraseña)
- [x] Validación de correo institucional `@epn.edu.ec`  
  → RN-001
- [x] Hash de contraseñas con bcrypt  
  → RN-001
- [x] Asignación automática de alias `Pasajero####`  
  → RN-002
- [x] Estado inicial `NO_VERIFICADO`  
  → RN-003
- [x] Login con JWE (JOSE)
- [x] Protección contra brute-force (bloqueo temporal)
- [x] Auditoría de intentos de login  
  → RN-031
- [x] Guards globales (`JweAuthGuard`, `RolesGuard`)
- [x] Decoradores `@Public()` y `@Roles()`
- [x] Verificación de correo electrónico  
  → RN-005, RN-006
- [x] Eliminación automática de cuentas no verificadas (3 días)  
  → RN-003
- [x] Recuperación de contraseña por correo  
  → RN-034
- [x] Logout con invalidación de token
- [x] Rate limiting (nestjs/throttler)
---

### ⬜ Pendiente

- [ ] Refresh tokens

---

## 2. Verificación de Cuenta y OTP

### ✅ Implementado
- [x] Campo `estadoVerificacion` en usuario
- [x] Roles `USER`, `PASAJERO`, `CONDUCTOR`, `ADMIN`
- [x] Generación de OTP para verificación  
  → RN-005, RN-023
- [x] Expiración de OTP (15 minutos)  
  → RN-005
- [x] Límite de reenvíos de OTP  
  → RN-005
- [x] Validación de OTP  
  → RN-024
- [x] Cambio automático de rol `USER → PASAJERO`  
  → RN-006

---

### ⬜ Pendiente

- [ ] OTP para inicio de viaje  
  → RN-024
- [ ] Manejo de "No show" con OTP  
  → RN-025, RN-026

---

## 3. Mail / Notificaciones

### ✅ Implementado
- [x] Dependencia `nodemailer` instalada
- [x] Implementación de `MailModule`  
  → RN-037
- [x] Email de verificación de cuenta  
  → RN-005

---

### ⬜ Pendiente
- [ ] Email de aprobación/rechazo de conductor  
  → RN-008
- [ ] Email por cancelaciones de viaje  
  → RN-014, RN-015
- [ ] Email por problemas de retiro de fondos  
  → RN-022

---

## 4. Gestión de Conductores y Vehículos

### ✅ Implementado
- [x] Rol `CONDUCTOR` definido

---

### ⬜ Pendiente
- [ ] Solicitud para ser conductor  
  → RN-007
- [ ] Subida de documentos (licencia, matrícula)  
  → RN-007
- [ ] Entidad Vehículo
- [ ] Validación de placa única  
  → RN-007
- [ ] Aprobación/rechazo manual por administrador  
  → RN-008
- [ ] Cambio automático de alias a `Conductor####`  
  → RN-009
- [ ] Actualización de vehículo (con nueva aprobación)  
  → RN-010

---

## 5. Gestión de Rutas

### ✅ Implementado
- [x] Control de acceso por rol (solo conductores)

---

### ⬜ Pendiente
- [ ] Creación de rutas CAMPUS–CASA  
  → RN-011
- [ ] Validación de asientos disponibles  
  → RN-011
- [ ] Búsqueda de rutas por destino y horario  
  → RN-012
- [ ] Búsqueda por radio de 1 km  
  → RN-012
- [ ] Modificación de ruta al agregar reservas  
  → RN-013
- [ ] Cancelación de rutas por conductor  
  → RN-014

---

## 6. Reservas de Asientos

### ✅ Implementado
- [x] Rol `PASAJERO` definido

---

### ⬜ Pendiente
- [ ] Reserva de asiento  
  → RN-014
- [ ] Control de cupos por ruta  
  → RN-011
- [ ] Cancelación por pasajero  
  → RN-015
- [ ] Marcado de conductor ausente  
  → RN-016

---

## 7. Pagos

### ✅ Implementado
- [x] SDK de PayPal instalado

---

### ⬜ Pendiente
- [ ] Pago con PayPal  
  → RN-018
- [ ] Pago con tarjeta  
  → RN-018
- [ ] Pago en efectivo  
  → RN-019
- [ ] Gestión de cuenta común  
  → RN-020
- [ ] Reversiones automáticas  
  → RN-018
- [ ] Retiro mensual de fondos  
  → RN-021
- [ ] Manejo de cuenta PayPal inválida  
  → RN-022

---

## 8. Sistema de Calificaciones

### ⬜ Pendiente
- [ ] Calificación de conductor  
  → RN-027
- [ ] Calificación de pasajero  
  → RN-027
- [ ] Cálculo de promedio  
  → RN-028
- [ ] Bloqueo por calificación < 3.0  
  → RN-029

---

## 9. Administración

### ✅ Implementado
- [x] Rol `ADMIN`
- [x] Auditoría de acciones del sistema

---

### ⬜ Pendiente
- [ ] Panel administrativo
- [ ] Gestión de roles  
  → RN-030
- [ ] Revisión de solicitudes de conductor  
  → RN-008
- [ ] Visualización de rutas y transacciones  
  → RN-030
- [ ] Historial de acciones administrativas  
  → RN-031

---

## 10. Perfil y Gestión de Cuenta

### ✅ Implementado
- [x] Estructura base de usuario

---

### ⬜ Pendiente
- [ ] Edición de perfil  
  → RN-032
- [ ] Cambio de contraseña  
  → RN-034
- [ ] Baja de cuenta  
  → RN-033
- [ ] Validación de viajes activos antes de la baja  
  → RN-033

---

## 11. Infraestructura y Calidad

### ✅ Implementado
- [x] Docker para desarrollo
- [x] PostgreSQL + TypeORM
- [x] Auditoría centralizada

---

### ⬜ Pendiente
- [ ] Migraciones TypeORM
- [ ] Desactivar `synchronize: true`
- [ ] Integración de Redis (OTP / cache)
- [ ] Tests unitarios
- [ ] Tests e2e
- [ ] Logging estructurado
- [ ] Configuración de headers de seguridad (Helmet)

---

## ✅ Conclusión

El backend de WasiGo se encuentra en una **fase sólida de core técnico**, con autenticación, seguridad y auditoría ya implementadas.

Las funcionalidades pendientes corresponden a **módulos de negocio**, los cuales ya están completamente definidos en la planificación y reglas de negocio, y pueden ser implementados de forma incremental sin necesidad de rediseñar la arquitectura actual.