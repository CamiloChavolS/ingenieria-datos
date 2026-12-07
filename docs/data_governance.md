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

### Cómo se autentican los trabajos

**Workload Identity Federation** es un mecanismo para que GitLab obtenga credenciales temporales de Google Cloud. En vez de guardar una llave JSON permanente, Google verifica que la solicitud provenga del proyecto y la rama protegida autorizados. Por ejemplo, un job de otra rama no debería poder asumir la identidad de producción si la configuración está restringida correctamente.

El job opcional que publica en GitHub usa un token guardado como variable protegida y enmascarada de GitLab: solo los jobs autorizados pueden usarlo y GitLab oculta su valor en los registros. La publicación permite avanzar la rama principal cuando el historial coincide (**fast-forward**); no usa `--mirror` ni `force push`, que podrían borrar ramas o sobrescribir commits remotos.

Estos son controles de una ruta cloud preparada en el código, no una configuración cloud activa. La demo pública de GitHub Pages no usa esas identidades ni necesita una cuenta de Google.

## Salvaguardas y controles pendientes para producción

La política de filas `US` es una demostración: permite mostrar cómo una consulta podría devolver solo cuentas de Estados Unidos. No representa una regla aprobada para clientes reales, y solo funciona en las tablas cloud donde se configure. Los *policy tags* (etiquetas que restringen ciertas columnas) también están previstos para BigQuery; no protegen por sí solos la base PostgreSQL local ni los archivos que alguien descargue.

Antes de conectar datos reales, la organización tendría que tomar y documentar decisiones concretas:

1. **Finalidad y autorización:** definir para qué se usará cada dato y confirmar que existe una base legal y autorización adecuadas. Por ejemplo, no reutilizar comentarios de soporte para entrenar un modelo sin evaluar si ese uso está permitido.
2. **Minimización:** cargar y enviar solo los campos necesarios. Si el análisis no necesita el nombre de una persona, no incluirlo en la tabla o en el texto enviado al modelo.
3. **Ubicación, protección y borrado:** elegir la región de almacenamiento, proteger datos en tránsito y guardados, y fijar cuánto tiempo se conservan y cómo se eliminan.
4. **Acceso y auditoría:** revisar quién puede leer datos y cada cierto tiempo retirar permisos que ya no necesita. Mantener registros de accesos y un proceso para atender solicitudes de consulta, corrección o eliminación.
5. **Riesgos e incidentes:** evaluar riesgos antes del uso, definir quién responde ante una filtración o acceso indebido y cómo se informa y corrige el incidente.

El script de Gemini enmascara patrones comunes de correos, teléfonos y URL antes de enviar comentarios. Ese filtro no detecta todos los nombres ni datos indirectos; por tanto, no garantiza anonimato. Esta configuración de demostración no debe recibir datos personales reales sin autorización y controles aprobados por la organización.

### Revisión humana de los resultados

El enriquecimiento generativo clasifica comentarios en tema y sentimiento; antes de basar una decisión de retención en esas etiquetas, una persona debe revisar una muestra y compararla con etiquetas correctas acordadas por el negocio. La confianza que devuelve Gemini no demuestra que la clasificación sea correcta.

El score de churn es otro resultado: lo produce el clasificador de scikit-learn, no Gemini. En la evaluación de referencia obtuvo ROC-AUC 0,427 y recall de churn 0,091, por lo que no identifica los casos con fiabilidad suficiente. Se muestra para demostrar entrenamiento y evaluación, pero no debe decidir automáticamente a qué clientes contactar.
