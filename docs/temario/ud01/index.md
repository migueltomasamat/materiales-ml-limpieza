---
hide:
  - navigation
---

# UD1 · Análisis Exploratorio de Datos (AED), estructura, anomalías y documentación

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA1](../../guia/resultados-aprendizaje/ra1.md)** (*Identifica la estructura y variables en los datos en el dominio de aplicación, así como su cobertura y calidad del conjunto, aplicando técnicas exploratorias mediante análisis exploratorios de datos (AED) para la selección de atributos clave en el entrenamiento posterior.*, **34 %** del módulo) cubriendo `CE1a`–`CE1d`.

---

## 1. Almacenaje, Análisis Exploratorio (AED) y detección de anomalías

Antes de modelar es imprescindible comprender la naturaleza de los datos y su **almacenaje** adecuado (`Parquet`, bases analíticas, ficheros estructurados), aplicando **Análisis Exploratorio de Datos (AED)** para detectar datos mal introducidos, valores ausentes (explícitos u ocultos en códigos centinela), mala codificación de caracteres o variables y **valores atípicos** (*outliers*).

<iframe class="anatomy-embed" src="../../assets/ud01/aed-calidad-anomalias.html" loading="lazy"></iframe>

## 2. Documentación de entidades, volumetrías, relaciones y atributos

El AED culmina en un **diccionario y ficha técnica del conjunto de datos** que registra entidades, granularidad, volumetría, relaciones entre tablas y características de cada atributo, sirviendo de base rigurosa para la verificación estadística y el modelado posterior.

<iframe class="anatomy-embed" src="../../assets/ud01/ficha-tecnica-dataset.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD1](../../ejercicios/ud01.md)
  - [Ejercicio 1 · Auditoría AED de dataset sucio y ficha documental completa](../../ejercicios/ud01.md#ex1-aed-anomalias-ficha-dataset) (`CE1a`, `CE1b`, `CE1c`, `CE1d`)
- **Manual complementario:** [Auditoría estadística de calidad de datos con pandas, SciPy y Pandera](../../recursos/manuales/auditoria-calidad-pandera-eda.md)
- **Vídeo recomendado:** [UD1 · Análisis Exploratorio de Datos (AED), estructura, anomalías y documentación](../../recursos/videos.md#ud01-video)
