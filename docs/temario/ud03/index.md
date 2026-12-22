---
hide:
  - navigation
---

# UD3 · Selección de atributos, limpieza, variables sintéticas y particionado

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA3](../../guia/resultados-aprendizaje/ra3.md)** (*Aplica técnicas de selección de datos, depurando, limpiando, construyendo y clasificándolos en conjuntos, para su uso posterior en el modelado analítico.*, **33 %** del módulo) cubriendo `CE3a`–`CE3e`.

---

## 1. Selección de atributos, limpieza y variables sintéticas

Partiendo del dictamen de verificación, se seleccionan los atributos útiles y se aplican técnicas de **limpieza y depuración** (imputación de ausentes, normalización, categorización y eliminación de duplicados). A continuación se construye un conjunto depurado enriquecido con **variables sintéticas** adaptadas al modelo objetivo:

- **Estandarización Z-score** ($\mu = 0, \sigma = 1$).
- **Reescalado a rango predefinido** ($[0, 1]$ o $[-1, 1]$).
- **Medias móviles y estadísticos en ventana deslizante temporal** (aplicando `.shift(1)` para no filtrar el instante actual).

<iframe class="anatomy-embed" src="../../assets/ud03/limpieza-variables-sinteticas.html" loading="lazy"></iframe>

## 2. Particionado en entrenamiento, validación y test

El conjunto depurado se divide en **entrenamiento, validación y test** (estratificado, cronológico o por grupos según el dominio), asegurando que todos los parámetros de imputación y escalado se ajustan exclusivamente sobre el subconjunto de entrenamiento.

<iframe class="anatomy-embed" src="../../assets/ud03/particionado-sin-leakage.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD3](../../ejercicios/ud03.md)
  - [Ejercicio 1 · Pipeline de depuración, variables sintéticas y partición train/val/test](../../ejercicios/ud03.md#ex1-depuracion-sinteticas-particionado) (`CE3a`, `CE3b`, `CE3c`, `CE3d`, `CE3e`)
- **Manual complementario:** [Auditoría estadística de calidad de datos con pandas, SciPy y Pandera](../../recursos/manuales/auditoria-calidad-pandera-eda.md)
- **Vídeo recomendado:** [UD3 · Selección de atributos, limpieza, variables sintéticas y particionado](../../recursos/videos.md#ud03-video)
