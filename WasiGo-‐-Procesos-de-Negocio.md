# Procesos de Negocio

## 1. **Registro**

Se registra un usuario en la base de datos, el usuario puede únicamente visualizar rutas, si quiere realizar otra acción, se debe verificar mediante un código enviado al correo @epn.edu.ec.

Campos para el registro:

- Nombre:
    - (min 3 max 15).
    - solo letras.
- Apellido:
    - (min 3 max 15).
    - solo letras.
- Celular:
    - (10).
    - empieza con 09.
- Alias:
    - (min 5 max 10).
    - único.
    - solo letras y números.
- Correo institucional
    - (max 30).
    - dominio @epn.edu.ec.
    - único.
- Contraseña
    - (min 7 max 20).
    - letras upper-lower, números y caracteres especiales ( /*.@-_# ).
- Confirmación de contraseña
## 2. **Verificación**

Se envía un código al correo electrónico.

## 3. **Login**

Campos con las mismas restricciones que en el registro:

- Correo
- Contraseña  

## 4. **Solicitud de conductor**

Todos los usuarios son pasajeros, se envía una solicitud para ser conductor (la solicitud se valida manualmente por un administrador):

- Cuenta en PayPal
- Foto de la licencia frontal
    - max 2mb
    - (png, jpg, pdf)
- Foto de la matrícula frontal
    - max 2mb
    - (png, jpg, pdf)
- Marca
    - (min 2 max 15)
- Modelo
    - (min 2 max 15)
- Color
    - (min 3 max 10)
- Placa
    - 7
    - 3 letras 4 dígitos
    - único
- Asientos (excluyendo asiento conductor)
    - (min 1 max 6)

## 5. **Aprobación y Rechazo**
- Una vez que se revisa manualmente la documentación, se aprueba o rechaza la solicitud y se actualiza el estado de rol [pasajero, conductor]

## 6. **Creación de rutas CAMPUS - CASA**
- Rutas CAMPUS - CASA
    - Un usuario conductor establece el punto de llegada.
        - Lugar de salida (CAMPUS PRINCIPAL O SEDE EL BOSQUE)
        - Fecha del viaje
        - Hora de salida
        - Punto de destino
        - Asientos disponibles (excluyendo el asiento del conductor, no debe ser mayor al numero de asientos registrados en la solicitud)
        - Mensaje adicional
    - Un usuario pasajero busca mediante:
        - Lugar de salida (CAMPUS PRINCIPAL O SEDE EL BOSQUE)
        - Hora de salida.
        - Punto de destino.
    - El sistema muestra las rutas en un radio de 1Km.
    - El usuario acepta un viaje y la ruta se modifica para llevarle a su punto de destino.

## 7. **Pagos**
- Métodos de pago (Efectivo, PayPal, Tarjetas).
- Si el pago es mediante PayPal o Tarjetas, se debita el valor antes de confirmar la reserva del asiento.
- Si el método de pago es en efectivo, se paga antes de iniciar el viaje y junto con la clave OTP.
- Cuenta común: Todo el dinero se va a una cuenta común y a fin de mes se deposita a las cuentas de los conductores.
- Códigos OTP: Antes de iniciar el viaje, el pasajero otorga al conductor una clave OTP para poder iniciar el viaje, si no se entrega esta clave, luego de 1 día, si el pago se hizo mediante PayPal o Tarjeta, se reversa.

## 8. **Chats**
- Se abre un chat por ruta y se agregan los usuarios que hayan reservado el asiento.
    - El chat se cierra 2 horas después de que el conductor llega a su destino o 5 horas después de la hora de salida.
- Solo se muestra la información real del conductor, para los demás pasajeros se muestra el alias y la foto.

## 9. **Reserva de asiento**
- El pasajero establece su hora de salida y punto de destino.
- El usuario pasajero visualiza las rutas:
    - Alias de conductor
    - Calificación de conductor
    - Asientos disponibles.
    - Hora de salida.
    - Mensaje adicional.
- El usuario elige una ruta, metodo de pago, se realiza el pago de ser el caso.
- Se desbloquea la información real del conductor y datos del vehículo.
- Se crea un chat para determinada ruta.
- Al llegar la hora, se entrega la clave OTP y se realiza el pago de ser el caso, posteriormente se inicia el viaje.
- Al llegar al destino, se puede calificar al conductor.

## 10. **Gestión de incidentes**
- Se puede reportar a los usuarios de la ruta dando un motivo y seleccionando 1 o más usuarios.
- Personal de soporte revisa el ticket y banea a los usuarios por determinado tiempo.

## 11. **Administración**
- Tiene acceso a toda la información (viajes, usuarios) y gestiona roles y permisos.