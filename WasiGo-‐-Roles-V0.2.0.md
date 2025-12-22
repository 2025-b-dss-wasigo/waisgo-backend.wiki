# WasiGo – Roles V0.1.0

Roles de la aplicación

---

## 1. **Visitante**

Persona no registrada en la aplicación, puede:

- Visualizar HomePage.
- Visualizar Términos y Condiciones.
- Visualizar página de Login y Registro.

**Restricciones:**

- No puede participar en rutas ni registrarse a viajes hasta completar el proceso de registro y verificación.

---

## 2. **Usuario (registrado no verificado)**

Usuario que ya se registró pero aún no ha verificado su correo institucional, puede:

- Visualizar rutas disponibles.
- Editar ciertos datos de su perfil antes de la verificación (por ejemplo, corregir correo si aún no ha sido validado).
- Solicitar reenvío del código de verificación hasta un número limitado de veces.

**Restricciones:**

- No puede reservar rutas ni solicitar ser conductor hasta completar la verificación.

---

## 3. **Pasajero**

Usuario registrado y verificado, puede:

- Visualizar rutas disponibles.
- Buscar rutas por campus, horario y destino.
- Solicitar rutas / reservar asientos.
- Seleccionar método de pago (efectivo, PayPal, tarjeta).
- Visualizar y consultar sus códigos OTP activos para los viajes reservados.
- Participar del proceso de carpooling (subirse a las rutas reservadas).
- Solicitar ser conductor enviando documentación y datos del vehículo.
- Darse de baja de la aplicación (previa cancelación de sus viajes programados).

**Restricciones adicionales:**

- No puede crear rutas.
- Puede cancelar una reserva de viaje solo bajo las reglas de cancelación definidas.

---

## 4. **Conductor**

Usuario registrado, verificado y con una solicitud de conductor aprobada por un administrador, puede:

- Todos los permisos de un pasajero.
- Crear rutas CAMPUS–CASA definiendo origen, fecha, hora, destino, asientos disponibles y mensaje adicional.
- Actualizar o cancelar sus rutas bajo las políticas de cancelación del sistema.
- Ingresar y validar claves OTP de los pasajeros al inicio del viaje.
- Visualizar información de los pasajeros que han reservado su ruta (según la política de privacidad).
- Retirar fondos acumulados de sus viajes, respetando reglas de monto mínimo y validación de cuenta de retiro.

**Restricciones adicionales:**

- En caso de calificación promedio muy baja, puede ser temporalmente bloqueado para crear nuevas rutas.

---

## 5. **Administrador**

Usuario autorizado para ser administrador, registrado mediante una cuenta de administrador ya existente. Puede:

- Visualizar todas las rutas activas e históricas.
- Visualizar todas las transacciones y movimientos de la cuenta común.
- Aprobar o rechazar solicitudes de conductor, incluyendo la revisión de documentos y datos del vehículo.
- Gestionar roles de usuario (asignar, revocar, cambiar roles).
- Crear usuarios administradores (respetando las políticas internas de seguridad).
- Definir o ajustar calificaciones mínimas y reglas de cancelación/cobro.

**Restricciones adicionales:**

- Sus acciones administrativas deben quedar registradas en un historial de auditoría (por ejemplo, cambios de rol, aprobaciones y rechazos).

---

## Resumen de transición de roles

- **Visitante → Usuario:** al completar el formulario de registro.
- **Usuario → Pasajero:** al verificar el correo institucional.
- **Pasajero → Conductor:** al enviar una solicitud de conductor aprobada por un administrador.
- **Administrador:** solo mediante asignación de un administrador existente.
