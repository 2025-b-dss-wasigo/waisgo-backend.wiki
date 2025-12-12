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

- Solo usuarios con rol **Pasajero** (verificados) pueden solicitar ser conductor.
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
- Si es **rechazada**, se notifica al usuario el motivo por correo electrónico.
- El usuario puede volver a solicitar después de **7 días**.


### RN-009: Cambio de alias al aprobar conductor

- Al aprobar la solicitud, el sistema actualiza automáticamente el alias del usuario a formato `Conductor####` (ejemplo: Conductor9201).


### RN-010: Actualización de datos del vehículo

- Los conductores pueden actualizar información de su vehículo mediante la opción "Actualizar vehículo".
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
    - Asientos disponibles (no puede exceder los asientos registrados del vehículo)
    - Mensaje adicional (opcional)


### RN-012: Búsqueda de rutas por pasajeros

- Los pasajeros buscan rutas mediante: lugar de salida, hora de salida y punto de destino.
- El sistema muestra rutas disponibles en un **radio de 1 km** del destino buscado.


### RN-013: Modificación de ruta por reservas

- Cuando un pasajero reserva un asiento, la ruta se modifica para incluir su punto de destino específico.

***

## 5. Reglas de Cancelación

### RN-014: Cancelación por conductor

- Si el conductor cancela con **menos de 2 horas** de anticipación:
    - Recibe penalización de **-1 estrella** en su calificación.
    - Todos los pagos de los pasajeros se **reversan automáticamente**.
- Si cancela con más de 2 horas, no hay penalización pero los pagos se reversan igual.


### RN-015: Cancelación por pasajero

- Puede cancelar hasta **1 hora antes** de la hora de salida con **reembolso del 100%**.
- Cancelaciones después de ese límite: **no hay reembolso**.


### RN-016: Conductor ausente

- Los pasajeros pueden marcar "Conductor ausente" después de **30 minutos** de la hora de salida.
- Se activa **reversión automática** de todos los pagos.
- El conductor recibe **penalización** en su calificación y puede ser reportado.

***

## 6. Reglas de Pagos

### RN-017: Métodos de pago disponibles

- Efectivo
- PayPal
- Tarjetas de crédito/débito


### RN-018: Flujo de pago digital

- Los pagos mediante **PayPal o Tarjetas** se debitan **antes de confirmar la reserva**.
- Si el viaje se cancela, la reversión se procesa en **24-48 horas**.


### RN-019: Flujo de pago en efectivo

- El pago en efectivo se realiza **al momento de iniciar el viaje**, junto con la entrega del código OTP.
- Si el pasajero no paga:
    - No puede reservar nuevos viajes hasta saldar la deuda.
    - Después de **7 días**, se suspende la cuenta.


### RN-020: Cuenta común y distribución

- Todo el dinero de los viajes se deposita en una **cuenta común**.
- A **fin de mes**, se transfiere a las cuentas PayPal de los conductores proporcionalmente a los viajes realizados.


### RN-021: Monto mínimo para retiro

- El monto mínimo para retirar fondos es **\$5 USD**.
- Montos menores se acumulan para el siguiente mes.


### RN-022: Cuenta PayPal inválida

- Si la cuenta PayPal del conductor es inválida al momento del retiro:
    - Se notifica por correo y en la app.
    - Se realizan **2 intentos** con **7 días de diferencia**.
    - Si ambos fallan, los fondos quedan **retenidos** hasta actualizar una cuenta válida.


### RN-023: Disputa de pago en efectivo

- El usuario afectado puede usar "Reportar problema de pago" para generar un ticket de soporte.
- Ambos usuarios pueden seguir usando la app mientras se resuelve.

***

## 7. Reglas de Códigos OTP

### RN-024: Generación y validez del OTP

- Cada pasajero recibe un **código OTP único** al confirmar su reserva.
- El código es visible en la sección "Mis viajes" hasta **2 horas después** de la hora de salida.


### RN-025: Entrega del OTP

- El pasajero debe entregar el código OTP al conductor **antes de iniciar el viaje**.
- El conductor valida el código en la app para confirmar el abordaje.


### RN-026: Pasajero no entrega OTP ("No show")

- Después de **30 minutos** de la hora de salida, el conductor puede reportar "No show".
- Consecuencias:
    - El conductor recibe el **50% del valor del viaje** desde la cuenta común.
    - Si el pago fue digital, se **reversa al pasajero** después de **1 día**.
    - Si el pago era en efectivo, no hay cargo al pasajero.


### RN-027: Inicio parcial de viaje

- El conductor puede iniciar el viaje **solo con los pasajeros que entregaron su OTP**.
- Los pasajeros que no entregaron OTP:
    - Su pago se **reversa automáticamente**.
    - Su reserva se cancela.

***

## 8. Reglas de Chats

### RN-028: Creación de chat grupal

- Se abre un chat grupal por ruta cuando **al menos un pasajero** reserva un asiento.
- Participan: el conductor y todos los pasajeros con reserva confirmada.


### RN-029: Privacidad en chats

- Se muestra la **información real del conductor** (nombre, foto, datos del vehículo).
- Para los **pasajeros**, solo se muestra el **alias** (ejemplo: Pasajero9201) y foto de perfil.


### RN-030: Cierre de chat

- El chat se cierra **2 horas después** de que el conductor marca llegada a destino.
- O **5 horas después** de la hora de salida programada (lo que ocurra primero).


### RN-031: Almacenamiento de historial

- El historial del chat se almacena por **90 días** como evidencia para reportes.
- Los usuarios pueden acceder a sus chats cerrados en la sección "Historial".

***

## 9. Reglas de Calificaciones

### RN-032: Sistema de calificación bidireccional

- Los conductores califican a los pasajeros.
- Los pasajeros califican a los conductores.
- Escala: 1 a 5 estrellas.


### RN-033: Plazo para calificar

- La calificación es **opcional**.
- Debe realizarse dentro de las **24 horas** posteriores al viaje.
- Si no se califica, se asume experiencia satisfactoria (sin afectar el promedio).


### RN-034: Restricción por baja calificación - Conductores

- Si la calificación promedio del conductor cae por debajo de **3.0 estrellas**:
    - Se **bloquea la creación de nuevas rutas**.
    - El bloqueo se mantiene hasta que soporte revise el caso.


### RN-035: Restricción por baja calificación - Pasajeros

- Si la calificación promedio del pasajero cae por debajo de **3.0 estrellas**:
    - **No puede reservar nuevos viajes**.
    - Debe contactar a soporte para revisión.

***

## 10. Reglas de Reportes e Incidentes

### RN-036: Reportar usuarios

- Cualquier usuario puede reportar a otros usuarios de una ruta.
- Debe proporcionar un **motivo** y seleccionar **1 o más usuarios**.
- El reporte genera un **ticket** para soporte.


### RN-037: Baneo automático por múltiples reportes

- Si un usuario recibe **3 reportes en 30 días**:
    - Se aplica un **baneo automático de 7 días**.
    - Soporte revisa los casos mientras dura el baneo.


### RN-038: Revisión de tickets por soporte

- Soporte revisa el ticket y determina si:
    - El reporte es **válido**: se banea al usuario reportado por tiempo determinado.
    - El reporte es **falso/malicioso**: se emite **advertencia** al usuario que reportó.


### RN-039: Consecuencias de reportes falsos

- Si soporte determina que un reporte fue malicioso:
    - Se emite una **advertencia** al reportante.
    - **Tres advertencias** = baneo de **15 días**.


### RN-040: Usuario baneado con viajes programados

- Todos los viajes del usuario baneado (como pasajero o conductor) se **cancelan automáticamente**.
- Se **reversan los pagos** a los afectados.
- Se notifica a todos los participantes.

***

## 11. Reglas de Administración

### RN-041: Funciones exclusivas de administrador

- Aprobar o rechazar solicitudes de conductor.
- Gestionar roles (asignar, revocar, cambiar).
- Crear usuarios de soporte y administradores.
- Visualizar todas las rutas, transacciones y grupos de chat.
- Definir políticas de baneo, calificaciones mínimas y reglas de cancelación.


### RN-042: Auditoría de acciones administrativas

- Todas las acciones del administrador quedan registradas en un **historial de auditoría**:
    - Cambios de rol
    - Aprobaciones y rechazos
    - Modificaciones de políticas

***

## 12. Reglas de Gestión de Cuenta

### RN-043: Información editable del perfil

- **Editable:** Nombre, Apellido, Celular, Contraseña, Foto de perfil.
- **NO editable:** Alias (asignado por el sistema), Correo institucional.


### RN-044: Dar de baja la cuenta

- El usuario debe cancelar **todos los viajes programados** antes de darse de baja.
- Si tiene fondos pendientes como conductor:
    - Fondos disponibles se transfieren **inmediatamente**.
    - Fondos del mes en curso se transfieren al **cierre de mes**.


### RN-045: Recuperación de contraseña

- Los usuarios pueden solicitar recuperación de contraseña mediante correo electrónico.
- Se envía un enlace temporal para restablecer la contraseña.

***

## 13. Reglas de Visualización de Información

### RN-046: Información visible antes de reservar

- Alias del conductor (ejemplo: Conductor9201)
- Calificación promedio del conductor
- Asientos disponibles
- Hora de salida
- Mensaje adicional (si existe)


### RN-047: Información desbloqueada después de reservar

- Nombre real del conductor
- Foto del conductor
- Datos del vehículo (marca, modelo, color, placa)
- Número de contacto del conductor
- Acceso al chat grupal de la ruta

***

## 14. Reglas de Soporte

### RN-048: Funciones del equipo de soporte

- Visualizar reportes e incidentes.
- Visualizar información de viajes necesaria para gestión.
- Chatear con usuarios para resolver conflictos.
- Banear usuarios por tiempos determinados.
- Registrar resoluciones de incidentes.


### RN-049: Limitaciones de soporte

- No pueden modificar configuraciones globales.
- No pueden crear ni editar usuarios administradores.
- No pueden aprobar solicitudes de conductor (exclusivo de administradores).

***

## 15. Reglas de Restricciones por Rol

### RN-050: Visitante

- Solo puede visualizar HomePage, Términos y Condiciones, y páginas de Login/Registro.
- No puede interactuar con rutas ni funcionalidades de la app.


### RN-051: Usuario (no verificado)

- Solo puede visualizar rutas disponibles.
- No puede reservar, crear rutas ni participar en chats.


### RN-052: Pasajero

- Puede visualizar y reservar rutas.
- Puede participar en chats de sus rutas reservadas.
- Puede reportar usuarios.
- Puede solicitar ser conductor.
- No puede crear rutas.


### RN-053: Conductor

- Tiene todos los permisos de un pasajero.
- Puede crear y gestionar rutas.
- Puede validar códigos OTP.
- Puede retirar fondos.

***

## 16. Reglas de Seguridad y Privacidad

### RN-054: Protección de identidad de pasajeros

- En los chats grupales, los pasajeros solo son identificados por su alias y foto de perfil.
- La información personal real (nombre, apellido, correo, celular) **no se comparte** con otros pasajeros.


### RN-055: Almacenamiento de evidencia

- Los chats se almacenan por 90 días para posibles investigaciones.
- Los reportes e incidentes quedan registrados permanentemente.


### RN-056: Validación de correo institucional

- Solo se aceptan correos del dominio **@epn.edu.ec**.
- La verificación es **obligatoria** para acceder a funcionalidades completas.

***

## 17. Reglas de Temporalidad

### RN-057: Vigencia de reservas

- Las reservas son válidas solo para la fecha y hora especificadas.
- No se pueden transferir a otras rutas o fechas.


### RN-058: Plazo para iniciar viaje

- El conductor tiene hasta **30 minutos después** de la hora de salida para iniciar el viaje.
- Después de ese tiempo, los pasajeros pueden reportar "Conductor ausente".


### RN-059: Plazo para marcar llegada

- El conductor debe marcar "Llegada a destino" al finalizar el viaje.
- Si no lo hace, el sistema lo registra automáticamente **5 horas después** de la hora de salida.

***

## 18. Reglas de Notificaciones

### RN-060: Notificaciones obligatorias

- **Código de verificación** enviado al registrarse.
- **Aprobación/rechazo** de solicitud de conductor.
- **Cancelación de viaje** (por conductor o pasajero).
- **Baneo de cuenta** (temporal o permanente).
- **Problemas con retiro de fondos**.


### RN-061: Notificaciones opcionales

- Recordatorio de viaje próximo.
- Nuevas rutas disponibles en destinos frecuentes.
- Solicitud de calificación después del viaje.

***

## 19. Reglas de Excepciones

### RN-062: Fuerza mayor

- En casos de fuerza mayor (accidentes, emergencias médicas, desastres naturales):
    - Los usuarios pueden reportar el incidente a soporte.
    - Soporte evalúa caso por caso y puede eximir de penalizaciones.


### RN-063: Errores del sistema

- Si un error del sistema causa la cancelación de un viaje o problema de pago:
    - Se reversan todos los pagos afectados.
    - Se eliminan las penalizaciones aplicadas.
    - Soporte notifica a los usuarios afectados.

***

**Última actualización:** Diciembre 2025
**Versión:** 1.0

---