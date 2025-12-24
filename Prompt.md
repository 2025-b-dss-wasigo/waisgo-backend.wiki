Analiza exhaustivamente el proyecto NestJS waisgo-backend.

Para CADA módulo existente, proporciona:

## 1. ESTRUCTURA DE CARPETAS
- Lista completa de archivos (controllers, services, entities, DTOs, guards, decorators, etc.)
- Organización interna del módulo

## 2. ENTIDADES Y MODELOS
- Campos de cada entidad con sus tipos
- Relaciones entre entidades (OneToOne, OneToMany, ManyToOne, ManyToMany)
- Índices y constraints
- Enums utilizados

## 3. DTOs (Data Transfer Objects)
- DTOs de creación (Create)
- DTOs de actualización (Update)
- DTOs de respuesta (Response)
- Validaciones aplicadas (class-validator decorators)
- Transformaciones (class-transformer)

## 4. SERVICIOS
- Métodos disponibles con sus parámetros
- Lógica de negocio implementada
- Dependencias inyectadas
- Interacciones con repositorios
- Uso de Redis, email, audit, etc.

## 5. CONTROLADORES
- Endpoints disponibles (método HTTP + ruta)
- Decoradores aplicados (@Public(), @Roles(), @Throttle())
- Parámetros de entrada (body, params, query)
- Guards y validaciones por endpoint
- Documentación Swagger (@ApiOperation, @ApiResponse)

## 6. GUARDS Y MIDDLEWARE
- Lógica de validación implementada
- Orden de ejecución
- Integración con otros servicios

## 7. CONFIGURACIÓN DEL MÓDULO
- Imports de otros módulos
- Providers registrados
- Exports disponibles
- ¿Es global? ¿Es dinámico?

## 8. INTEGRACIONES
- Dependencias externas (Redis, TypeORM, Mailer, etc.)
- Servicios de terceros (PayPal, etc.)
- Variables de entorno utilizadas

## 9. CRON JOBS Y TAREAS
- Trabajos programados
- Frecuencia de ejecución
- Lógica implementada

## 10. PIPES Y FILTROS
- Pipes de validación
- Filtros de excepciones
- Interceptores

---

Para módulos VACÍOS o SIN IMPLEMENTACIÓN:
- Simplemente indica: "Módulo {nombre}: Sin implementación. Solo estructura básica creada."

---

Analiza también:

## CONFIGURACIÓN GLOBAL
- app.module.ts: providers globales, guards, pipes
- main.ts: configuración de la aplicación (CORS, Swagger, validación, puerto)
- Variables de entorno (.env.example)

## TIPOS Y UTILIDADES COMPARTIDAS
- Types definidos (jwt-payload, auth-context, etc.)
- Decoradores custom
- Helpers y utilities

## SEGURIDAD
- Estrategias de autenticación implementadas
- Formato de tokens (JWE, JWT)
- Algoritmos de encriptación
- Políticas de rate limiting
- Validaciones de seguridad

## BASE DE DATOS
- Configuración de TypeORM
- Migraciones existentes
- Seeders

## DOCKER Y DEPLOYMENT
- Servicios en docker-compose
- Configuración de Dockerfile
- Scripts disponibles en package.json

---

NO incluyas:
- ❌ Sugerencias de mejora
- ❌ Código futuro a implementar
- ❌ Funcionalidades faltantes
- ❌ Recomendaciones

SOLO documenta lo que EXISTE y ESTÁ IMPLEMENTADO actualmente.. no mandes codigo que pueda generar ruido, solo lo necesario para el contexto