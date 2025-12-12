# Procesos de Negocio


***

## 1. **Registro**

Se registra un usuario en la base de datos. El usuario puede únicamente visualizar rutas; si quiere realizar otra acción, debe verificar su cuenta mediante un código enviado al correo @epn.edu.ec.

### Campos para el registro:

- **Nombre:**
    - (min 3, max 15)
    - Solo letras
- **Apellido:**
    - (min 3, max 15)
    - Solo letras
- **Celular:**
    - (10 dígitos)
    - Empieza con 09
- **Alias:**
    - Asignado automáticamente por el sistema
    - Formato: `Pasajero####` (ejemplo: Pasajero9201)
    - Único
- **Correo institucional:**
    - (max 30)
    - Dominio @epn.edu.ec
    - Único
- **Contraseña:**
    - (min 7, max 20)
    - Letras mayúsculas, minúsculas, números y caracteres especiales ( `/*.@-_#` )
- **Confirmación de contraseña**


### Reglas adicionales:

- Si el usuario no verifica su cuenta en **3 días**, la cuenta se elimina automáticamente.
- El usuario puede editar su correo **solo si aún no ha sido verificado**.

***

## 2. **Verificación**

Se envía un código de verificación al correo electrónico institucional registrado.

### Reglas de verificación:

- El código es válido por **15 minutos**.
- El usuario puede solicitar **reenviar el código** hasta un máximo de **3 intentos**.
- Si el código expira, el usuario debe solicitar uno nuevo.
- Una vez verificado el correo, el usuario pasa del rol **Usuario** al rol **Pasajero**.

***

## 3. **Login**

Campos con las mismas restricciones que en el registro:

- **Correo institucional**
- **Contraseña**


### Reglas adicionales:

- Si el usuario olvida su contraseña, puede solicitar recuperación mediante correo electrónico.
- Solo usuarios verificados pueden acceder a todas las funcionalidades de la aplicación.

***

## 4. **Solicitud de conductor**

Todos los usuarios verificados son inicialmente **pasajeros**. Para ser conductor, deben enviar una solicitud que será validada manualmente por un administrador.

### Información requerida:

- **Cuenta en PayPal** (para retiro de fondos)
- **Foto de la licencia frontal:**
    - Max 2 MB
    - Formatos: png, jpg, pdf
- **Foto de la matrícula frontal:**
    - Max 2 MB
    - Formatos: png, jpg, pdf
- **Marca del vehículo:**
    - (min 2, max 15)
- **Modelo del vehículo:**
    - (min 2, max 15)
- **Color del vehículo:**
    - (min 3, max 10)
- **Placa:**
    - 7 caracteres: 3 letras + 4 dígitos
    - Única
- **Asientos disponibles** (excluyendo asiento del conductor):
    - (min 1, max 6)


### Reglas adicionales:

- Si la solicitud es **rechazada**, se notifica al usuario por correo con el motivo del rechazo.
- El usuario puede **volver a solicitar** ser conductor después de **7 días**, corrigiendo la documentación.
- Si el conductor necesita **actualizar datos del vehículo** (cambio de auto), debe ir a la opción "Actualizar vehículo" en su perfil, lo que requiere nueva aprobación administrativa.

***

## 5. **Aprobación y Rechazo de solicitud de conductor**

Una vez que un administrador revisa manualmente la documentación:

- **Aprueba la solicitud:**
    - El usuario pasa del rol **Pasajero** al rol **Conductor**.
    - El alias del usuario se actualiza automáticamente a formato `Conductor####` (ejemplo: Conductor9201).
- **Rechaza la solicitud:** se notifica al usuario el motivo del rechazo por correo electrónico. El usuario puede volver a aplicar después de 7 días.

***

## 6. **Creación de rutas CAMPUS - CASA**

### Creación de ruta (por conductor):

Un usuario conductor puede crear una ruta estableciendo:

- **Lugar de salida** (Campus Principal o Sede El Bosque)
- **Fecha del viaje**
- **Hora de salida**
- **Punto de destino**
- **Asientos disponibles** (excluyendo el asiento del conductor; no debe ser mayor al número de asientos registrados en la solicitud)
- **Mensaje adicional** (opcional)


### Búsqueda de ruta (por pasajero):

Un usuario pasajero busca rutas mediante:

- **Lugar de salida** (Campus Principal o Sede El Bosque)
- **Hora de salida**
- **Punto de destino**


### Visualización y reserva:

- El sistema muestra las rutas disponibles en un radio de **1 km** del destino buscado.
- El usuario elige una ruta y reserva un asiento.
- La ruta se modifica para incluir el punto de destino del pasajero.


### Cancelación de rutas:

- **Cancelación por conductor:**
    - Si cancela con **menos de 2 horas** de anticipación, recibe una penalización de **-1 estrella** en su calificación.
    - Todos los pagos de los pasajeros se **reversan automáticamente**.
- **Cancelación por pasajero:**
    - Puede cancelar hasta **1 hora antes** de la hora de salida con **reembolso del 100%**.
    - Después de ese tiempo, **no hay reembolso**.

***

## 7. **Pagos**

### Métodos de pago:

- Efectivo
- PayPal
- Tarjetas de crédito/débito


### Flujo de pago:

- **PayPal o Tarjetas:** el valor se debita **antes de confirmar la reserva** del asiento.
- **Efectivo:** el pasajero paga al conductor **antes de iniciar el viaje**, junto con la entrega de la clave OTP.


### Cuenta común:

- Todo el dinero de los viajes se deposita en una **cuenta común**.
- A **fin de mes**, se transfiere a las cuentas PayPal de los conductores según los viajes realizados.


### Códigos OTP:

- Antes de iniciar el viaje, el pasajero debe entregar al conductor una **clave OTP** única.
- Si el pasajero **no entrega el código OTP**:
    - Después de **30 minutos** de la hora de salida, el conductor puede reportar "No show".
    - El conductor recibe el **50% del valor del viaje** desde la cuenta común.
    - Si el pago fue mediante PayPal o Tarjeta, se **reversa al pasajero** después de **1 día**.
- Los pasajeros pueden consultar su código OTP en la sección **"Mis viajes"** hasta **2 horas después** de la hora de salida.


### Reglas adicionales:

- **Pago en efectivo no realizado:**
    - El pasajero no puede reservar nuevos viajes hasta saldar la deuda.
    - Después de **7 días**, se suspende la cuenta.
- **Disputa sobre pago en efectivo:**
    - El pasajero o conductor puede usar el botón **"Reportar problema de pago"** para generar un ticket de soporte.
    - Ambos usuarios pueden seguir usando la app mientras se resuelve el caso.
- **Reversión de pagos por cancelación:** las reversiones de PayPal/Tarjeta se procesan en **24-48 horas**.
- **Conductor no llega:**
    - Los pasajeros pueden marcar **"Conductor ausente"** después de **30 minutos** de la hora de salida.
    - Se realiza **reversión automática** de todos los pagos y **penalización** al conductor.

***

## 8. **Chats**

### Creación y participación:

- Se abre un **chat grupal por ruta** cuando al menos un pasajero reserva un asiento.
- Solo participan los usuarios que hayan **reservado asiento** en esa ruta, más el conductor.


### Privacidad:

- Se muestra la **información real del conductor** (nombre, foto, datos del vehículo).
- Para los **pasajeros**, solo se muestra el **alias** (ejemplo: Pasajero9201) **y la foto de perfil**.


### Cierre del chat:

- El chat se cierra **2 horas después** de que el conductor marca llegada a destino, o **5 horas después** de la hora de salida programada (lo que ocurra primero).
- El **historial del chat** se almacena por **90 días** como evidencia para reportes.
- Los usuarios pueden acceder a sus chats cerrados en la sección **"Historial"**.

***

## 9. **Reserva de asiento**

### Proceso de reserva:

1. El pasajero establece su **hora de salida** y **punto de destino**.
2. El sistema muestra rutas disponibles con la siguiente información:
    - Alias del conductor (ejemplo: Conductor9201)
    - Calificación del conductor
    - Asientos disponibles
    - Hora de salida
    - Mensaje adicional
3. El pasajero elige una ruta y selecciona **método de pago**.
4. Se realiza el pago (si aplica: PayPal o Tarjeta).
5. Se **desbloquea** la información real del conductor y datos del vehículo.
6. Se crea un **chat grupal** para esa ruta.
7. El pasajero recibe su **código OTP**.

### Inicio del viaje:

- Al llegar la hora programada, el pasajero entrega la **clave OTP** al conductor.
- Si el método de pago es **efectivo**, el pasajero paga en ese momento.
- El conductor valida los códigos OTP y puede iniciar el viaje **solo con los pasajeros que entregaron el código**.
- Los pasajeros que **no entregaron OTP**, su pago se **reversa automáticamente**.


### Finalización del viaje:

- Al llegar al destino, el pasajero puede **calificar al conductor** (opcional).
- El conductor también puede **calificar al pasajero** (sistema bidireccional).
- Si no se califica en **24 horas**, se asume experiencia satisfactoria (sin afectar promedio).


### Sistema de calificaciones:

- **Conductores con calificación menor a 3.0 estrellas:** se bloquea la creación de nuevas rutas hasta que soporte revise el caso.
- **Pasajeros con calificación menor a 3.0 estrellas:** no pueden reservar nuevos viajes.

***

## 10. **Gestión de incidentes**

### Reportar incidentes:

- Cualquier usuario puede reportar a otros usuarios de una ruta, proporcionando un **motivo** y seleccionando **1 o más usuarios**.
- El reporte genera un **ticket** que es revisado por el personal de **Soporte**.


### Revisión de tickets:

- El personal de soporte revisa el ticket, puede chatear con los involucrados y determinar si:
    - El reporte es **válido:** se banea al usuario reportado por un tiempo determinado.
    - El reporte es **falso/malicioso:** se emite una **advertencia** al usuario que reportó. Tres advertencias = baneo de **15 días**.


### Baneo automático:

- Si un usuario recibe **3 reportes en 30 días**, se aplica un **baneo automático de 7 días** mientras soporte revisa los casos.


### Usuario baneado con viajes programados:

- Todos los viajes programados del usuario baneado se **cancelan automáticamente**.
- Se **reversan los pagos** a los afectados y se les notifica.

***

## 11. **Administración**

### Funciones del administrador:

- Visualizar **todas las rutas** (activas e históricas).
- Visualizar **todas las transacciones** y movimientos de la cuenta común.
- Visualizar información de **grupos de chat** y viajes.
- **Aprobar o rechazar** solicitudes de conductor, revisando documentación y datos del vehículo.
- Gestionar **roles de usuarios** (asignar, revocar, cambiar roles).
- **Crear usuarios de soporte** y **administradores**.
- Definir o ajustar **políticas de baneo**, **calificaciones mínimas**, y **reglas de cancelación/cobro**.


### Auditoría:

- Todas las acciones administrativas (cambios de rol, aprobaciones, rechazos) quedan registradas en un **historial de auditoría**.

***

## 12. **Retiro de fondos (Conductores)**

### Reglas de retiro:

- Los fondos acumulados por viajes se transfieren **a fin de mes** a la cuenta PayPal del conductor.
- **Monto mínimo para retiro:** \$5 USD. Montos menores se acumulan para el siguiente mes.
- Si la **cuenta PayPal es inválida** al momento del retiro:
    - Se notifica al conductor por **correo y en la app**.
    - Se realizan **2 intentos** con **7 días de diferencia**.
    - Si ambos intentos fallan, los fondos quedan **retenidos** hasta que el conductor actualice su cuenta PayPal.


### Retiro al darse de baja:

- Si el conductor se da de baja y tiene **fondos disponibles**, se transfieren **inmediatamente**.
- Si hay **fondos pendientes** (viajes del mes en curso), debe esperar hasta el **cierre de mes**.

***

## 13. **Dar de baja cuenta**

### Proceso:

- El usuario selecciona la opción **"Darse de baja"** en su perfil.
- El sistema muestra una **lista de viajes programados** (como pasajero o conductor).
- El usuario debe **cancelar todos los viajes** uno por uno antes de proceder.
- Una vez cancelados todos los viajes, el sistema permite completar la baja.


### Consideraciones:

- Si el usuario tiene **fondos pendientes** como conductor, se procesan según las reglas de retiro de fondos.

***

## 14. **Edición de perfil**

### Información editable:

- **Nombre**
- **Apellido**
- **Celular**
- **Contraseña**
- **Foto de perfil**


### Información NO editable:

- **Alias** (asignado automáticamente por el sistema, formato: Pasajero\#\#\#\# o Conductor\#\#\#\#)
- **Correo institucional** (identificador único)


### Actualización de vehículo (solo conductores):

- Los conductores pueden actualizar datos de su vehículo mediante la opción **"Actualizar vehículo"**.
- Requiere enviar nueva documentación y **aprobación administrativa**.

---