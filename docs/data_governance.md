# Gobierno y controles de acceso

## Alcance

El dataset de demostración es sintético y no representa tratamiento de datos personales reales. Esta documentación describe controles técnicos y una base de diseño para GDPR/LGPD; no acredita cumplimiento ni reemplaza asesoría legal, una evaluación de impacto, contratos con encargados o decisiones del responsable del tratamiento.

## Inventario y propósito

1. **Bronze — fuentes originales:** conserva cuentas, suscripciones, uso, soporte y churn para reconstruir las transformaciones. Los datos son sintéticos; en BigQuery se guardan en `bronze` y solo el pipeline tiene permiso de escritura.
2. **Silver — datos integrados:** limpia y consolida hechos por cliente para analítica y ML. Incluye identificadores de cuenta; el pipeline accede a esta capa y dbt aplica las transformaciones.
3. **Gold — modelos de consumo:** reúne dimensiones, hechos y marts para el dashboard, los KPI y el análisis segmentado. En la arquitectura cloud propuesta, `account_id` y `account_name` tienen etiquetas de política de columna y las tablas físicas aplican filtros de filas por país.
4. **Comentarios de churn para Gemini:** se procesan para clasificar tema y sentimiento. Como el texto libre podría identificar personas en otros contextos, el flujo limita registros y caracteres, enmascara patrones comunes de correo/teléfono/URL y requiere ejecución manual.
5. **Artefacto del modelo:** se usa para la inferencia del dashboard y no se publica en el repositorio; en la arquitectura cloud propuesta vive en un bucket privado, donde el pipeline lo escribe y el runtime solo lo lee.

## Identidades y permisos

En la arquitectura cloud propuesta, cada proceso tiene una identidad distinta. Así, una tarea recibe solo los permisos que necesita; por ejemplo, la aplicación puede consultar datos para mostrar el dashboard, pero no modificar las tablas.

1. **Pipeline de datos (GitLab):** carga Bronze, ejecuta dbt, entrena el modelo y, si se habilita, llama a Vertex AI. Necesita escribir las tablas que construye. Para materializar Gold también necesita permisos elevados sobre ese esquema; por eso deben limitarse a esta identidad y a los trabajos requeridos.
2. **Despliegue (GitLab):** publica la aplicación en Cloud Run. No necesita leer tablas de clientes ni llamar a Vertex AI, así que la propuesta le niega esos permisos.
3. **Aplicación en ejecución (Cloud Run):** consulta los datos Gold necesarios para el dashboard y lee el artefacto del modelo desde un almacenamiento privado. La consulta de ejemplo omite `account_id` y `account_name`; una política de filas podría limitar además qué países consulta.
4. **Analistas:** reciben permiso de lectura para las tablas necesarias. La propuesta limita las filas al país configurado para la demostración y oculta por defecto columnas que identifican cuentas. Si un analista necesitara esas columnas, un administrador tendría que aprobar y conceder ese permiso por separado.

