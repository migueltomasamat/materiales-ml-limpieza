---
hide:
  - navigation
---

# Guía didáctica

## Presentación

El módulo profesional **Depuración, limpieza y clasificación de datos (`5109`)** enseña a garantizar la calidad científica de los datasets antes de entrenar modelos (75 horas · 9 ECTS): identificación de estructura, volumetrías, anomalías y relaciones mediante **Análisis Exploratorio de Datos (AED)**; verificación estadística formal de cobertura, distribuciones y sesgos documentada para la toma de decisiones; y selección de atributos, depuración, creación de **variables sintéticas** (Z-score, Min-Max, medias móviles) y **particionado riguroso** en entrenamiento, validación y test.

## Características del módulo profesional

| Característica | Detalle |
| :--- | :--- |
| **Código oficial** | `5109` — Depuración, limpieza y clasificación de datos |
| **Curso de especialización** | Curso de Especialización en Aprendizaje Automático: gestión de datos y elaboración de modelos (Grado Superior · Nivel Máster de FP) |
| **Normativa de referencia** | RD 183/2026 (`BOE-A-2026-5869`) |
| **Duración básica estatal** | 75 horas (9 créditos ECTS) |
| **Atribución docente** | Cuerpo de Profesores de Enseñanza Secundaria · Especialidad Informática |

## Metodología y entregas

Auditoría práctica de datasets reales y sintéticos sucios con **Python 3.13**, pruebas estadísticas (`SciPy`), contratos de datos (`Pandera`) y generación sistemática de informes de calidad (*Data Quality Reports*) y particiones reproducibles sin *data leakage*.

!!! info "Gestión de entregas, plazos y avisos de grupo"
    Las entregas evaluables, plazos concretos, pruebas y avisos específicos de cada grupo se gestionan a través de **Aules**.

## Contenidos del módulo profesional

| Unidad | Título | RA asociado | Peso del RA | Boletín |
| :---: | :--- | :---: | :---: | :---: |
| **UD1** | [Análisis Exploratorio de Datos (AED), estructura, anomalías y documentación](../temario/ud01/index.md) | [RA1](resultados-aprendizaje/ra1.md) | 34 % | [Boletín UD1](../ejercicios/ud01.md) |
| **UD2** | [Verificación estadística de calidad, cobertura y sesgos en los datos](../temario/ud02/index.md) | [RA2](resultados-aprendizaje/ra2.md) | 33 % | [Boletín UD2](../ejercicios/ud02.md) |
| **UD3** | [Selección de atributos, limpieza, variables sintéticas y particionado](../temario/ud03/index.md) | [RA3](resultados-aprendizaje/ra3.md) | 33 % | [Boletín UD3](../ejercicios/ud03.md) |

## Contenidos mínimos

| Unidad / RA | Contenidos mínimos exigibles |
| :---: | :--- |
| **UD1 · [RA1](resultados-aprendizaje/ra1.md)** *(34 %)* | Técnicas y almacenamiento para componer conjuntos de datos, detección de errores de entrada/ausencias/mala codificación/atípicos, exploración de estructura/variables/relaciones y documentación completa de entidades, volumetrías, relaciones y atributos. |
| **UD2 · [RA2](resultados-aprendizaje/ra2.md)** *(33 %)* | Técnicas estadísticas de verificación de calidad de datos (tendencia central, dispersión, asimetría, curtosis, pruebas de distribución), evaluación en código de frecuencias, distribuciones, cobertura y sesgos, y documentación de resultados para decisiones de diseño. |
| **UD3 · [RA3](resultados-aprendizaje/ra3.md)** *(33 %)* | Selección de atributos según especificaciones y verificaciones previas; técnicas de limpieza/depuración (normalización, categorización, imputación de ausentes); construcción de conjunto depurado con variables sintéticas; descripción y cálculo de Z-score, reescalado a rango y medias móviles en ventana deslizante; y particionado train/validación/test. |

## Bibliografía recomendada

| Portada | Título | Autor/es | Editorial | Año | ISBN |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [![Portada Fundamentals of Data Engineering](../assets/bibliografia/reis-housley-ml-2022.svg){ .book-cover-thumb }](../recursos/bibliografia/reis-housley-ml-2022.md) | [**Fundamentals of Data Engineering**](../recursos/bibliografia/reis-housley-ml-2022.md) | Joe Reis y Matt Housley | O'Reilly Media | 2022 | `978-1-098-10830-4` |
| [![Portada Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow (3rd ed.)](../assets/bibliografia/geron-ml-2022.svg){ .book-cover-thumb }](../recursos/bibliografia/geron-ml-2022.md) | [**Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow (3rd ed.)**](../recursos/bibliografia/geron-ml-2022.md) | Aurélien Géron | O'Reilly Media | 2022 | `978-1-098-12597-4` |
| [![Portada Python para análisis de datos (3.ª ed.)](../assets/bibliografia/mckinney-ml-2023.svg){ .book-cover-thumb }](../recursos/bibliografia/mckinney-ml-2023.md) | [**Python para análisis de datos (3.ª ed.)**](../recursos/bibliografia/mckinney-ml-2023.md) | Wes McKinney | Anaya Multimedia | 2023 | `978-84-415-4683-7` |

## Evaluación

### Resultados de aprendizaje

| RA | Resultado de aprendizaje | Unidad | Peso en el módulo |
| :---: | :--- | :---: | :---: |
| [**RA1**](resultados-aprendizaje/ra1.md) | [Identifica la estructura y variables en los datos en el dominio de aplicación, así como su cobertura y calidad del conjunto, aplicando técnicas exploratorias mediante análisis exploratorios de datos (AED) para la selección de atributos clave en el entrenamiento posterior.](resultados-aprendizaje/ra1.md) | [UD1](../temario/ud01/index.md) | **34 %** |
| [**RA2**](resultados-aprendizaje/ra2.md) | [Verifica los datos mediante técnicas estadísticas, escribiendo código para explorar sus atributos y evaluando la cobertura y calidad del conjunto, de modo que permita la selección de los atributos clave para el entrenamiento de modelos.](resultados-aprendizaje/ra2.md) | [UD2](../temario/ud02/index.md) | **33 %** |
| [**RA3**](resultados-aprendizaje/ra3.md) | [Aplica técnicas de selección de datos, depurando, limpiando, construyendo y clasificándolos en conjuntos, para su uso posterior en el modelado analítico.](resultados-aprendizaje/ra3.md) | [UD3](../temario/ud03/index.md) | **33 %** |
| **Total** | **3 resultados de aprendizaje** | **3 UDs** | **100 %** |

### Criterios de evaluación

Utiliza el filtro por **RA** o el buscador para consultar los **12 criterios de evaluación** oficiales (`RD 183/2026`).

<div class="ce-filter-widget" data-ce-filter-widget>
  <div class="ce-filter-controls">
    <div class="ce-filter-pills" role="group" aria-label="Filtrar criterios por Resultado de Aprendizaje">
      <button type="button" class="ce-pill is-active" data-ra="ALL" aria-pressed="true">Todos (12)</button>
      <button type="button" class="ce-pill" data-ra="RA1" aria-pressed="false">RA1 (34 %)</button>
      <button type="button" class="ce-pill" data-ra="RA2" aria-pressed="false">RA2 (33 %)</button>
      <button type="button" class="ce-pill" data-ra="RA3" aria-pressed="false">RA3 (33 %)</button>
    </div>
    <div class="ce-filter-row">
      <input type="search" class="ce-search-input" placeholder="Buscar por código (ej. CE1a) o palabra clave..." aria-label="Buscar criterio de evaluación" />
      <div class="ce-summary" aria-live="polite">
        <span class="ce-badge">Criterios: <strong data-ce-count>12</strong></span>
        <span class="ce-badge">Peso en RA: <strong data-ce-ra-sum>—</strong></span>
        <span class="ce-badge">Peso global: <strong data-ce-global-sum>100,00 %</strong></span>
      </div>
    </div>
  </div>
  <div class="ce-ra-banner" hidden></div>
  <div class="ce-table-wrap">
    <table class="ce-table">
      <thead>
        <tr>
          <th>RA</th>
          <th>Código</th>
          <th>Criterio de evaluación</th>
          <th class="num">Peso en RA</th>
          <th class="num">Peso global</th>
        </tr>
      </thead>
      <tbody>
        <tr data-ra="RA1" data-peso-ra="25.00" data-peso-global="8.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1a</td><td>Se han descrito técnicas y posibilidades de almacenaje de los datos para componer conjuntos, identificando su naturaleza.</td><td class="num">25 %</td><td class="num">8,50 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="25.00" data-peso-global="8.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1b</td><td>Se han detectado datos incorrectamente introducidos, ausencia de valores, una mala codificación de las variables o valores atípicos.</td><td class="num">25 %</td><td class="num">8,50 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="25.00" data-peso-global="8.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1c</td><td>Se han identificado la estructura, variables y relaciones de los conjuntos de datos aplicando técnicas exploratorias.</td><td class="num">25 %</td><td class="num">8,50 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="25.00" data-peso-global="8.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1d</td><td>Se han identificado entidades, volumetrías, relaciones y atributos, para documentar cada conjunto de datos, describiendo sus características.</td><td class="num">25 %</td><td class="num">8,50 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="34.00" data-peso-global="11.22"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2a</td><td>Se han descrito las técnicas estadísticas de análisis de la calidad técnica de los datos, que se aplican para su verificación, explicando sus características y objetivos.</td><td class="num">34 %</td><td class="num">11,22 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="33.00" data-peso-global="10.89"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2b</td><td>Se han aplicado técnicas de evaluación de la calidad de los datos basadas en cálculos estadísticos tales como frecuencia y distribución, para detectar la cobertura y el sesgo, describiendo sus características.</td><td class="num">33 %</td><td class="num">10,89 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="33.00" data-peso-global="10.89"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2c</td><td>Se ha documentado la descripción del resultado de las verificaciones sobre el conjunto de datos, para que se tomen decisiones de diseño sobre la selección y uso del mismo en el modelado.</td><td class="num">33 %</td><td class="num">10,89 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="20.00" data-peso-global="6.60"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3a</td><td>Se han identificado los atributos de los datos, explicando sus características, para su selección según especificaciones del diseño y tomando como base los resultados de las verificaciones realizadas.</td><td class="num">20 %</td><td class="num">6,60 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="20.00" data-peso-global="6.60"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3b</td><td>Se han aplicado técnicas de limpieza y depurado de datos de entrenamiento, tales como la normalización, categorización o imputación de valores ausentes, entre otros, describiendo sus características y operativa.</td><td class="num">20 %</td><td class="num">6,60 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="20.00" data-peso-global="6.60"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3c</td><td>Se ha construido un conjunto de datos depurado, añadiendo posibles variables sintéticas según especificaciones de diseño de los modelos a implementar y según las técnicas de Inteligencia Artificial en las que se basen dichos modelos.</td><td class="num">20 %</td><td class="num">6,60 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="20.00" data-peso-global="6.60"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3d</td><td>Se han descrito las variables sintéticas, tales como normalización de atributos a media cero, desviación típica uno, reescalado de atributos dentro de un rango predefinido y media móvil calculado con respecto a una ventana deslizante temporal.</td><td class="num">20 %</td><td class="num">6,60 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="20.00" data-peso-global="6.60"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3e</td><td>Se ha dividido en particiones de entrenamiento, validación y test el conjunto de datos depurado.</td><td class="num">20 %</td><td class="num">6,60 %</td></tr>
        <tr class="ce-empty-row" hidden>
          <td colspan="5">No hay criterios de evaluación que coincidan con el filtro seleccionado.</td>
        </tr>
      </tbody>
      <tfoot>
        <tr>
          <td colspan="3">Total visible</td>
          <td class="num" data-ce-foot-ra>—</td>
          <td class="num" data-ce-foot-global>100,00 %</td>
        </tr>
      </tfoot>
    </table>
  </div>
</div>

### Instrumentos de evaluación

| Instrumento | Descripción | Ficha |
| :--- | :--- | :---: |
| [**Pruebas objetivas**](instrumentos/pruebas-objetivas.md) | Pruebas prácticas individuales y supuestos técnicos evaluando los criterios oficiales del módulo | [Ver detalle](instrumentos/pruebas-objetivas.md) |
| [**Actividades entregables**](instrumentos/actividades-entregables.md) | Boletines prácticos, laboratorios reproducibles, informes técnicos y repositorios entregados en Aules/GitHub | [Ver detalle](instrumentos/actividades-entregables.md) |
| [**Observación directa**](instrumentos/observacion-directa.md) | Seguimiento continuo en el aula de la metodología de trabajo, seguridad, depuración y rigor técnico | [Ver detalle](instrumentos/observacion-directa.md) |
| [**Exposiciones y defensa**](instrumentos/exposiciones.md) | Defensa técnica oral y demostración en vivo de los resultados, arquitecturas y evidencias generadas | [Ver detalle](instrumentos/exposiciones.md) |

## Contacto del profesor

| Campo | Información |
| :--- | :--- |
| **Docente** | Miguel Ángel Tomás Amat |
| **Centro** | IES Poeta Paco Mollà (Petrer) |
| **Correo electrónico** | `migueltomas.informatica@iespacomolla.es` |
| **GitHub** | [github.com/migueltomasamat](https://github.com/migueltomasamat) |
| **Tutorías y avisos de grupo** | Consultar horarios y convocatorias actualizadas en **Aules** |
