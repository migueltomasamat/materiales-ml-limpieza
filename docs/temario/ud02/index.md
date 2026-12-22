---
hide:
  - navigation
---

# UD2 · Verificación estadística de calidad, cobertura y sesgos en los datos

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA2](../../guia/resultados-aprendizaje/ra2.md)** (*Verifica los datos mediante técnicas estadísticas, escribiendo código para explorar sus atributos y evaluando la cobertura y calidad del conjunto, de modo que permita la selección de los atributos clave para el entrenamiento de modelos.*, **33 %** del módulo) cubriendo `CE2a`–`CE2c`.

---

## 1. Técnicas estadísticas de verificación de calidad y sesgos

La verificación estadística formal evalúa la idoneidad técnica de un dataset antes de modelar: medidas de **tendencia central y dispersión** (media, mediana, desviación típica, IQR), **forma** (asimetría y curtosis), **tablas de frecuencia**, pruebas de bondad de ajuste y cambio de distribución (**Chi-cuadrado**, **Kolmogorov-Smirnov**) y análisis de **cobertura y sesgo** por subgrupos y periodos temporales.

<iframe class="anatomy-embed" src="../../assets/ud02/verificacion-estadistica-calidad.html" loading="lazy"></iframe>

## 2. Documentación orientada a decisiones de diseño

Todos los hallazgos se sintetizan en un **informe de verificación de calidad del dato** que clasifica cada atributo (incluir, transformar, compensar sesgo o descartar) fundamentando las decisiones de ingeniería de características y entrenamiento.

<iframe class="anatomy-embed" src="../../assets/ud02/informe-verificacion-datos.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD2](../../ejercicios/ud02.md)
  - [Ejercicio 1 · Verificación estadística de calidad, cobertura y sesgo con SciPy](../../ejercicios/ud02.md#ex1-verificacion-estadistica-sesgo) (`CE2a`, `CE2b`, `CE2c`)
- **Manual complementario:** [Auditoría estadística de calidad de datos con pandas, SciPy y Pandera](../../recursos/manuales/auditoria-calidad-pandera-eda.md)
- **Vídeo recomendado:** [UD2 · Verificación estadística de calidad, cobertura y sesgos en los datos](../../recursos/videos.md#ud02-video)
