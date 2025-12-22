# Reglas de Negocio - WasiGo

Este documento define las reglas de negocio que rigen el funcionamiento de la plataforma de carpooling WasiGo.

***

## 1. Reglas de Registro y Autenticación

### RN-001: Validación de campos de registro

- **Nombre y Apellido:** mínimo 3 caracteres, máximo 15 caracteres, solo letras.
- **Celular:** exactamente 10 dígitos, debe comenzar con "09".
- **Correo:** dominio obligatorio @epn.edu.ec, máximo 30 caracteres, debe ser único en el sistema.
- **Contraseña:** mínimo 7 caracteres, máximo 20 caracteres, debe contener letras mayúsculas, minúsculas, números y al menos un carácter especial (`/*.@-_#`).

### RN-002: Asignación automática de alias

- El sistema asigna automáticamente un alias único al momento del registro.
- Formato inicial: `Pasajero####` (ejemplo: Pasajero9201).
- El alias no puede ser modificado por el usuario.

### RN-003: Eliminación de cuentas no verificadas

- Las cuentas que no se verifiquen en un plazo de **3 días** serán eliminadas automáticamente del sistema.

### RN-004: Edición de correo antes de verificación

- Los usuarios pueden editar su correo electrónico **únicamente si aún no han verificado** su cuenta.
- Una vez verificada, el correo no puede ser modificado.

***

## 2. Reglas de Verificación

### RN-005: Código de verificación

- El código de verificación tiene una validez de **15 minutos**.
- El usuario puede solicitar el reenvío del código hasta un máximo de **3 intentos**.
- Después de expirar, se debe solicitar un nuevo código.

### RN-006: Transición de roles por verificación

- Al verificar exitosamente el correo electrónico, el usuario pasa del rol **Usuario** al rol **Pasajero**.

***

## 3. Reglas de Solicitud de Conductor

### RN-007: Requisitos para solicitar ser conductor

- Solo usuarios con rol **Pasajero** pueden solicitar ser conductor.
- Documentos obligatorios:
    - Foto de licencia frontal (max 2 MB, formatos: png, jpg, pdf)
    - Foto de matrícula frontal (max 2 MB, formatos: png, jpg, pdf)
    - Cuenta PayPal válida
- Datos del vehículo obligatorios:
    - Marca (min 2, max 15 caracteres)
    - Modelo (min 2, max 15 caracteres)
    - Color (min 3, max 10 caracteres)
    - Placa (7 caracteres: 3 letras + 4 números, única)
    - Asientos disponibles (min 1, max 6, excluyendo conductor)

### RN-008: Proceso de aprobación/rechazo

- La solicitud debe ser **revisada y aprobada manualmente** por un administrador.
- Si es **rechazada**, se notifica al usuario el motivo **por correo electrónico**.
- El usuario puede volver a solicitar después de **7 días**.

### RN-009: Cambio de alias al aprobar conductor

- Al aprobar la solicitud, el sistema actualiza automáticamente el alias a formato `Conductor####` (ejemplo: Conductor9201).

### RN-010: Actualización de datos del vehículo

- Requiere enviar nueva documentación y **aprobación administrativa**.

***

## 4. Reglas de Creación de Rutas

### RN-011: Creación de rutas por conductores

- Solo usuarios con rol **Conductor** pueden crear rutas.
- Datos obligatorios:
    - Lugar de salida: Campus Principal o Sede El Bosque
    - Fecha del viaje
    - Hora de salida
    - Punto de destino
    - Asientos disponibles
    - Mensaje adicional (opcional)

### RN-012: Búsqueda de rutas por pasajeros

- Búsqueda por lugar de salida, hora de salida y punto de destino.
- El sistema muestra rutas disponibles en un **radio de 1 km** del destino buscado.

### RN-013: Modificación de ruta por reservas

- La ruta se modifica para incluir el punto de destino del pasajero.

***

## 5. Reglas de Cancelación

### RN-014: Cancelación por conductor

- Cancelación con **menos de 2 horas**:
    - Penalización de **-1 estrella**
    - Reversión automática de pagos
- Cancelación con más de 2 horas:
    - Sin penalización
    - Reversión automática de pagos

### RN-015: Cancelación por pasajero

- Hasta **1 hora antes**: reembolso del 100%.
- Después de ese límite: **sin reembolso**.

### RN-016: Conductor ausente

- Después de **30 minutos**:
    - Reversión automática de pagos
    - Penalización al conductor

***

## 6. Reglas de Pagos

### RN-017: Métodos de pago disponibles

- Efectivo
- PayPal
- Tarjetas de crédito/débito

### RN-018: Flujo de pago digital

- Pago previo a la confirmación.
- Reversiones en **24–48 horas**.

### RN-019: Flujo de pago en efectivo

- Pago al iniciar el viaje junto con OTP.
- Incumplimiento:
    - Bloqueo de reservas
    - Suspensión tras **7 días**

### RN-020: Cuenta común y distribución

- Depósito en cuenta común.
- Transferencia mensual a conductores.

### RN-021: Monto mínimo para retiro

- Monto mínimo: **$5 USD**.

### RN-022: Cuenta PayPal inválida

- Notificación **por correo electrónico**.
- 2 intentos con 7 días de diferencia.
- Fondos retenidos hasta corrección.

***

## 7. Reglas de Códigos OTP

### RN-023: Generación y validez

- OTP único visible hasta **2 horas después** de la salida.

### RN-024: Entrega y validación

- Entrega obligatoria antes de iniciar viaje.

### RN-025: No show

- Después de **30 minutos**:
    - Conductor recibe **50%**
    - Reversión al pasajero (si pago digital)

### RN-026: Inicio parcial

- Viaje inicia solo con pasajeros que entregaron OTP.

***

## 8. Reglas de Calificaciones

### RN-027: Calificación bidireccional

- Escala de **1 a 5 estrellas**.

### RN-028: Plazo de calificación

- Hasta **24 horas** después del viaje.

### RN-029: Restricción por baja calificación

- Conductores < 3.0: bloqueo de creación de rutas.
- Pasajeros < 3.0: bloqueo de reservas.

***

## 9. Reglas de Administración

### RN-030: Funciones del administrador

- Aprobar/rechazar solicitudes de conductor.
- Gestionar roles.
- Visualizar rutas y transacciones.
- Definir políticas del sistema.

### RN-031: Auditoría

- Todas las acciones administrativas quedan registradas.

***

## 10. Reglas de Gestión de Cuenta

### RN-032: Edición de perfil

- Editable: Nombre, Apellido, Celular, Contraseña, Foto.
- No editable: Alias, Correo institucional.

### RN-033: Baja de cuenta

- Cancelación previa de viajes.
- Fondos según reglas vigentes.

### RN-034: Recuperación de contraseña

- Proceso mediante correo electrónico.

***

## 11. Reglas de Visualización de Información

### RN-035: Información previa a reserva

- Alias del conductor
- Calificación
- Asientos
- Hora
- Mensaje adicional

### RN-036: Información desbloqueada tras reservar

- Nombre real del conductor
- Foto
- Datos del vehículo
- Número de contacto del conductor

***

## 12. Reglas de Notificaciones

### RN-037: Canal de notificación

- Todas las notificaciones se realizan **exclusivamente por correo electrónico**.

Incluye:
- Verificación de cuenta
- Aprobación o rechazo de conductor
- Cancelaciones
- Problemas de retiro de fondos

***

**Última actualización:** Diciembre 2025  
**Versión:** 1.1
