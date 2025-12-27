@workspace
Eres un asistente que analiza el workspace abierto. Ejecuta: @workspace Analiza el proyecto NestJS "waisgo-backend" y documenta SOLO lo que existe. Para cada módulo indica, con rutas de archivo:

- Archivos existentes (path)
- Entidades: campos, tipos, relaciones y enums
- DTOs: campos y validaciones principales
- Servicios: métodos públicos relevantes
- Controladores / Endpoints: ruta, método HTTP, guards/decoradores aplicados
- Guards / Strategies implementados
- Migraciones existentes relacionadas
- Scripts npm relevantes
- Variables de entorno requeridas por el módulo
- Dependencias externas usadas por el módulo
- Estado: "COMPLETO" o "SOLO_ESTRUCTURA"

Entrega en Español, en Markdown estructurado, conciso y preciso. No propongas cambios ni añadas código nuevo. Si un elemento no existe responde "no implementado". Limítate estrictamente al contenido del repositorio.