# WasiGo Backend – Roadmap Técnico Completo y Estado del Proyecto

**Proyecto:** WasiGo Backend (NestJS)  
**Autor:** Ariel Justin Amaguaña Toapanta  
**Versión:** V0.2.x  
**Última actualización:** Diciembre 2025  

Este documento consolida en un solo lugar:

- El **estado real** del backend
- Las **fases de implementación** en orden correcto
- Las **actividades realizadas y pendientes**
- La **trazabilidad con las Reglas de Negocio (RN-XXX)**

> Principio rector  
> **Cada fase desbloquea la siguiente.**  
> No se implementa una fase sin cerrar la anterior.

---

## Resumen del Estado Actual

### Redis:

Redis se encuentra integrado de forma limitada para OTP; su uso como cache y throttling se realizará en FASE 10.

### Modulos:

DriversModule, RoutesModule, BookingsModule y PaymentsModule existen como estructura base y serán implementados progresivamente según el roadmap.

### Core técnico implementado
- Autenticación (JWE, brute-force, guards)
- Usuarios y roles
- Auditoría
- Validaciones estrictas
- Infraestructura base (Docker, PostgreSQL)

### No implementado aún (pero planificado)
- Mail
- OTP
- Verificación
- Conductores
- Rutas
- Reservas
- Pagos
- Administración
- Calificaciones

Redis está integrado únicamente para OTP y control temporal (expiración y reintentos).
No se utiliza aún como cache general ni para rate limiting.

---

## Roadmap por Fases

---

## FASE 0 – Congelar y documentar el Core

### Objetivo
Asegurar que el core técnico ya implementado quede estable y documentado antes de crecer.

### Alcance
No se agregan funcionalidades nuevas.

### Checklist
- [Check] Congelar AuthModule
- [Check] Congelar UsersModule
- [Check] Congelar AuditModule
- [Check] Revisar variables de entorno (.env)
- [Check] Eliminar secretos hardcodeados
- [Check] Documentar endpoints existentes (registro, login)
- [Check] Documentar guards y roles
- [Check] Documentar estado real de Redis (no integrado)
- [ ] Mantener `synchronize: true` solo en desarrollo

### Reglas RN
RN-001, RN-002, RN-003, RN-031

### Resultado
Core estable, documentado y listo para crecer.

---

## FASE 1 – MailModule (Habilitador Base)

### Objetivo
Implementar el sistema de correos para habilitar verificación, OTP y notificaciones.

### Alcance
Solo envío de correos, sin validaciones de negocio.

### Checklist
- [Check] Crear MailModule
- [Check] Crear MailService
- [Check] Configurar SMTP por variables de entorno
- [Check] Implementar función genérica `sendMail()`
- [Check] Template correo de verificación
- [Check] Template correo de notificación genérica
- [Check] Manejo de errores de envío

### Reglas RN
RN-005, RN-008, RN-014, RN-015, RN-022, RN-037

### Resultado
Sistema de correos funcional.

---

## FASE 2 – OTP y Verificación de Cuenta

### Contexto actual

OtpModule es un módulo técnico reutilizable.
VerificationModule orquesta el flujo de negocio de verificación.

### Objetivo
Completar el onboarding del usuario.

### Alcance
Verificación de correo y cambio de rol.

### Checklist
- [Check] Crear OtpModule
- [Check] Generar OTP (15 minutos)
- [Check] Límite de reenvíos
- [Check] Validar OTP
- [Check] Cambio de rol USER → PASAJERO
- [Check] Eliminación de cuentas no verificadas (3 días)
- [Check] Envío de OTP por MailModule

### Reglas RN
RN-003, RN-005, RN-006, RN-023, RN-024

### Resultado
Usuarios verificados y habilitados.

---

## FASE 3 – Perfil y Recuperación

### Objetivo
Cerrar el ciclo básico de gestión de cuenta.

### Alcance
Perfil, contraseña y sesión.

### Checklist
- [Check] Editar perfil
- [Check] Cambio de contraseña autenticado
- [Check] Recuperación de contraseña por correo
- [Check] Logout (revocación de token)
- [Check] Invalidación por `jti`

### Reglas RN
RN-032, RN-034

### Resultado
Gestión de usuario completa.

---

## FASE 4 – Conductores y Vehículos

### Objetivo
Habilitar la oferta de viajes.

### Alcance
Solicitud, revisión y aprobación.

### Checklist
- [ ] Solicitud para ser conductor
- [ ] Subida de documentos
- [ ] Entidad Vehículo
- [ ] Validación de placa única
- [ ] Aprobación/rechazo por administrador
- [ ] Cambio de alias a Conductor####

### Reglas RN
RN-007, RN-008, RN-009, RN-010

### Resultado
Conductores activos y validados.

---

## FASE 5 – Rutas

### Objetivo
Permitir la creación y búsqueda de rutas.

### Alcance
Rutas CAMPUS–CASA.

### Checklist
- [ ] Crear ruta
- [ ] Validar asientos disponibles
- [ ] Buscar rutas por destino y horario
- [ ] Filtro por radio de 1 km
- [ ] Cancelación de rutas por conductor

### Reglas RN
RN-011, RN-012, RN-013, RN-014

### Resultado
Marketplace de rutas activo.

---

## FASE 6 – Reservas y OTP de Viaje

### Objetivo
Completar el flujo operativo del viaje.

### Alcance
Reservas, OTP y manejo de incidencias.

### Checklist
- [ ] Reserva de asiento
- [ ] Control de cupos
- [ ] OTP para inicio de viaje
- [ ] Manejo de No-show
- [ ] Conductor ausente
- [ ] Cancelación por pasajero

### Reglas RN
RN-014, RN-015, RN-016, RN-023, RN-024, RN-025, RN-026

### Resultado
Viajes operativos end-to-end.

---

## FASE 7 – Pagos

### Objetivo
Monetizar la plataforma.

### Alcance
Pagos, reversiones y retiros.

### Checklist
- [ ] Pago con PayPal
- [ ] Pago con tarjeta
- [ ] Pago en efectivo
- [ ] Gestión de cuenta común
- [ ] Reversiones automáticas
- [ ] Retiro mensual de fondos
- [ ] Manejo de cuenta PayPal inválida

### Reglas RN
RN-017, RN-018, RN-019, RN-020, RN-021, RN-022

### Resultado
Flujo financiero completo.

---

## FASE 8 – Calificaciones

### Objetivo
Controlar la calidad del ecosistema.

### Alcance
Calificaciones y bloqueos.

### Checklist
- [ ] Calificación de conductor
- [ ] Calificación de pasajero
- [ ] Cálculo de promedios
- [ ] Bloqueo por calificación < 3.0

### Reglas RN
RN-027, RN-028, RN-029

### Resultado
Sistema autorregulado.

---

## FASE 9 – Administración

### Objetivo
Gobierno total del sistema.

### Alcance
Panel administrativo y control.

### Checklist
- [ ] Panel administrativo
- [ ] Gestión de roles
- [ ] Revisión de solicitudes de conductor
- [ ] Visualización de rutas y transacciones
- [ ] Auditoría de acciones administrativas

### Reglas RN
RN-030, RN-031

### Resultado
Administración completa.

---

## FASE 10 – Infraestructura y Calidad

### Objetivo
Preparar el sistema para despliegue y defensa final.

### Alcance
Performance, seguridad y pruebas.

### Checklist
- [ ] Migraciones TypeORM
- [ ] Desactivar `synchronize: true`
- [ ] Integración de Redis (OTP / cache)
- [ ] Throttling
- [ ] Tests unitarios
- [ ] Tests e2e
- [ ] Logging estructurado
- [ ] Helmet y CORS

### Resultado
Backend listo para producción académica.

---

## Conclusión Final

El backend WasiGo se encuentra en una **fase sólida de core técnico**, con autenticación, seguridad y auditoría completamente implementadas.

Las funcionalidades pendientes corresponden a **módulos de negocio**, ya definidos y planificados, que pueden implementarse de forma incremental sin necesidad de rediseñar la arquitectura existente.