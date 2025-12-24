# Copilot

```
@workspace Actúa como Analista Técnico y Desarrollador Senior del proyecto WasiGo Backend (NestJS).

Objetivo:
Necesito extraer el estado ACTUAL del proyecto (AS-IS) de forma que:
- Sirva como base para refactors grandes (arquitectura).
- Permita seguir desarrollando código sin perder contexto ni romper flujos existentes.

Analiza TODO el código fuente y genera un reporte técnico en Markdown.
No resumas en exceso. Sé específico y orientado a desarrollo.

1. Mapa de Módulos
   - Lista todos los módulos existentes.
   - Responsabilidad real de cada módulo.
   - Clasifica cada módulo como:
     [CORE / AUTH / SEGURIDAD] o [NEGOCIO].
   - Dependencias entre módulos (quién depende de quién).

2. Flujo de Autenticación y Seguridad (CRÍTICO)
   - Registro
   - Login (JWE)
   - Verificación (OTP)
   - Recuperación de contraseña (forgot/reset)
   - Logout y revocación
   - Indica qué componentes participan en cada flujo:
     (AuthService, UsersService, Redis, Mail, Guards, etc.)

3. Modelo de Usuario (AS-IS)
   - Entidades relacionadas con usuario (User, Credential, etc.).
   - Campos de User clasificados como:
     [AUTH] → usados para autenticación / seguridad
     [PERFIL] → usados para negocio / perfil
   - Relaciones entre entidades.

4. Uso de Redis
   - Claves utilizadas y propósito:
     (reset:token, revoke:jti, revoke:user, otp, etc.).
   - Qué flujos dependen de Redis.
   - Qué pasaría si Redis no está disponible (impacto).

5. Guards, Decorators y Seguridad
   - Guards globales existentes y qué validan.
   - Decorators usados (@Public, @Roles, @User).
   - Qué asume cada guard sobre el modelo de usuario.

6. Puntos de Acoplamiento Importantes
   - Dónde Auth depende directamente de User.
   - Dónde módulos de negocio dependen de User.
   - Servicios compartidos que podrían verse afectados por un refactor.

7. Estado del Proyecto para Desarrollo
   - Funcionalidades completas y estables (NO tocar).
   - Funcionalidades en progreso.
   - Funcionalidades pendientes.
   - Zonas del código donde es seguro seguir programando ahora.

Restricciones:
- No generar código.
- No proponer soluciones futuras.
- No rediseñar la arquitectura.
- Describir únicamente el estado ACTUAL del proyecto según el código.

OJO NO PONGAS NADA DE IMPLEMENTAR AUN, soolo oel contexto actual y no pongas lineas de codigo, por favor
```