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

- **Pipeline:** identidad federada desde GitLab; ingiere Bronze, ejecuta dbt, entrena el modelo y usa Vertex AI. Tiene permisos de escritura en Bronze/Silver y acceso Data Owner en Gold para materializar dimensiones, hechos y marts, administrar policy tags y recibir acceso completo a filas para las tareas de proceso.
- **Despliegue:** identidad federada distinta; publica imágenes y despliega Cloud Run, sin permisos de consulta de los datasets ni de Vertex AI.
- **Runtime:** cuenta de servicio de Cloud Run; consulta Gold con scope de filas configurado en las tablas físicas y lee artefactos desde el bucket privado. La consulta de la aplicación omite `account_id` y `account_name`.
- **Analistas:** grupo de Google configurable; lectura de Gold y filas del país de demostración. No recibe acceso a las columnas identificadoras por defecto; Fine-Grained Reader debe aprobarse y concederse aparte si un caso de uso lo requiere.

Workload Identity Federation limita la confianza al proyecto GitLab y la rama protegida configurados; no se guardan llaves JSON estáticas. El job de publicación GitHub usa un token protegido/enmascarado y hace push fast-forward de la rama principal, sin `--mirror` ni force push.

## Salvaguardas y controles pendientes para producción

La política `US` es solo una muestra técnica de segmentación y corresponde a un país presente en el snapshot sintético actual. Antes de usar datos reales, el responsable del tratamiento debe definir base jurídica y finalidad, minimizar campos y texto, acordar residencia/región, cifrado y retención, habilitar auditoría y revisión periódica de accesos, implementar solicitudes de acceso/corrección/supresión, gestionar incidentes y evaluar riesgos/impacto. Las regex de correo, teléfono y URL reducen exposición frecuente, pero no detectan nombres, identificadores indirectos ni toda información sensible; no se deben enviar datos personales reales a Gemini con esta configuración de demostración sin autorización, evaluación y controles organizacionales apropiados.

Los outputs de IA requieren muestreo y aprobación humana antes de decisiones de retención. El score de churn del dataset actual es exploratorio y no es una decisión automatizada.
