# **Notebooks implementados**
Cuando se quieren agregar nuevos grupos, es necesario hacerlo en el siguiente orden:

**1. NOTEBOOK_DE_LIMPIEZA:** Agrupa las columnas necesarias como nombres, número de documento y puntajes en los simulacros para poder entrenar el modelo de Ajustes Gaussianos.

**2. NOTEBOOK_LIMPEZA_RESPUESTA:** Agrupa las respuestas del estudiante por simulacro.

**3. NOTEBOOK DE AJUSTES:** Hace predicciones.

**4. ANÁLISIS POR PREGUNTA:** Hace retroalimentación por estudiante

**5. NOTEBOOK_PREDICCIÓN_DEL_SIMULACRO_N+1:** Propone metas al estudiante para el simulacro siguiente.

Después de implementar estos notebooks, se debe esperar 1min para que la página web se actualice. Sí solo interesa actualizar la página web, entonces se puede omitir el paso 3.

