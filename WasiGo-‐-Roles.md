# Roles de la aplicación

## **1. Visitante**

Persona no registrada en la aplicación, puede:

- Visualizar HomePage
- Visualizar Terminos y Condiciones
- Visualizar página de Login y Registro


## **2. Usuario**

Usuario registrado no verificado, puede:

- Visualizar rutas.


## **3. Pasajero**

Usuario registrado y verificado, puede:

- Visualizar rutas.
- Solicitar rutas.
- Visualizar codigos OTP.
- Participar en chats grupales.
- Participar del proceso de carpooling.
- Reportar usuarios.
- Solicitar ser conductor.
- Darse de baja de la aplicación.


## **4. Conductor**

Usuario registrado, verificado y con una solicitud de conductor aprobada por un administrador, puede:

- Mismos permisos que un pasajero.
- Crear rutas.
- Ingresar claves OTP.
- Retirar fondos.


## **5. Soporte**

Usuarios autorizados para ser de soporte, registro mediante una cuenta de administrador.

- Visualizar reportes.
- Visualizar información general de viajes.
- Chatear con conductores y pasajeros.
- Banear usuarios por tiempos determinados.


## **3. Administrador**

Usuario autorizado para ser administrador, registro mediante una cuenta de administrador ya existente.

- Visualizar rutas.
- Visualizar transacciones.
- Visualizar grpos
- Crear usuarios de soporte
- Crear usuarios administradores

Entonces actualiza esa wiki EN MD y dame el .md para descargar complentando tood lo que pusiste dado que esta es la wiki de roles del sistema

Esta es una versión actualizada de la wiki de Roles, incorporando de forma coherente las reglas adicionales que definiste. Puedes copiar y guardar el contenido en un archivo `roles.md`.

***

# Roles de la aplicación

## 1. Visitante

Persona no registrada en la aplicación, puede:

- Visualizar HomePage.
- Visualizar Términos y Condiciones.
- Visualizar página de Login y Registro.

No puede participar en rutas ni registrarse a viajes hasta completar el proceso de registro y verificación.

***

## 2. Usuario (registrado no verificado)

Usuario que ya se registró pero aún no ha verificado su correo institucional, puede:

- Visualizar rutas disponibles.
- Editar ciertos datos de su perfil antes de la verificación (por ejemplo, corregir correo si aún no ha sido validado).
- Solicitar reenvío del código de verificación hasta un número limitado de veces.

No puede reservar rutas, participar en chats ni solicitar ser conductor hasta completar la verificación.

***

## 3. Pasajero

Usuario registrado y verificado, puede:

- Visualizar rutas disponibles.
- Buscar rutas por campus, horario y destino.
- Solicitar rutas / reservar asientos.
- Seleccionar método de pago (efectivo, PayPal, tarjeta).
- Visualizar y consultar sus códigos OTP activos para los viajes reservados.
- Participar en chats grupales de las rutas en las que tiene reserva.
- Participar del proceso de carpooling (subirse a las rutas reservadas).
- Reportar usuarios e incidentes relacionados con sus viajes.
- Solicitar ser conductor enviando documentación y datos del vehículo.
- Darse de baja de la aplicación (previa cancelación de sus viajes programados).

Restricciones adicionales:

- No puede crear rutas.
- Puede cancelar una reserva de viaje solo bajo las reglas de cancelación definidas (por ejemplo, hasta cierto tiempo antes de la hora de salida).

***

## 4. Conductor

Usuario registrado, verificado y con una solicitud de conductor aprobada por un administrador, puede:

- Todos los permisos de un pasajero.
- Crear rutas CAMPUS–CASA definiendo origen, fecha, hora, destino, asientos disponibles y mensaje adicional.
- Actualizar o cancelar sus rutas bajo las políticas de cancelación del sistema.
- Ingresar y validar claves OTP de los pasajeros al inicio del viaje.
- Visualizar información de los pasajeros que han reservado su ruta (según la política de privacidad).
- Retirar fondos acumulados de sus viajes, respetando reglas de monto mínimo y validación de cuenta de retiro.

Restricciones adicionales:

- Puede ver reportes e incidentes relacionados con sus propios viajes, pero no gestionarlos.
- En caso de calificación promedio muy baja o múltiples reportes, puede ser temporalmente bloqueado para crear nuevas rutas.

***

## 5. Soporte

Usuarios autorizados para ser de soporte, registrados mediante una cuenta de administrador. Pueden:

- Visualizar reportes e incidentes generados por pasajeros y conductores.
- Visualizar información general de viajes necesaria para la gestión de soporte (rutas, participantes, chats, pagos asociados, etc.).
- Chatear con conductores y pasajeros para dar soporte en casos de conflictos, incidentes o problemas de pago.
- Revisar y gestionar tickets de incidentes (por ejemplo, decidir si un reporte es válido o malicioso).
- Banear usuarios por tiempos determinados según las políticas definidas (por ejemplo, múltiples reportes o comportamiento indebido).
- Registrar resoluciones de incidentes (por ejemplo, quién fue baneado, por cuánto tiempo y por qué motivo).

Restricciones adicionales:

- No pueden modificar configuraciones globales de la aplicación.
- No pueden crear ni editar usuarios administradores.

***

## 6. Administrador

Usuario autorizado para ser administrador, registrado mediante una cuenta de administrador ya existente. Puede:

- Visualizar todas las rutas activas e históricas.
- Visualizar todas las transacciones y movimientos de la cuenta común.
- Visualizar información general de grupos de chat y viajes.
- Aprobar o rechazar solicitudes de conductor, incluyendo la revisión de documentos y datos del vehículo.
- Gestionar roles de usuario (por ejemplo, pasar de usuario a soporte, de soporte a administrador, o revocar roles).
- Crear usuarios de soporte.
- Crear usuarios administradores (respetando las políticas internas de seguridad).
- Definir o ajustar políticas de baneo, calificaciones mínimas y reglas de cancelación/cobro.

Restricciones adicionales:

- Sus acciones administrativas deben quedar registradas en un historial de auditoría (por ejemplo, cambios de rol, aprobaciones y rechazos).

***

## Resumen de transición de roles

- **Visitante → Usuario**: al completar el formulario de registro.
- **Usuario → Pasajero**: al verificar el correo institucional.
- **Pasajero → Conductor**: al enviar una solicitud de conductor aprobada por un administrador.
- **Soporte / Administrador**: solo mediante asignación de un administrador existente.

---