# Auditoría estadística de calidad de datos con pandas, SciPy y Pandera

## Contrato de calidad de datos con `Pandera`

```python
import pandera.pandas as pa

schema = pa.DataFrameSchema({
    "edad": pa.Column(int, pa.Check.in_range(0, 120), nullable=False),
    "ingresos": pa.Column(float, pa.Check.ge(0), nullable=True),
    "segmento": pa.Column(str, pa.Check.isin(["A", "B", "C"])),
})
```

## Reglas contra fuga de datos en particiones

- Divide en **entrenamiento / validación / test** ANTES de calcular estadísticos de imputación, normalización o medias objetivo.
- Guarda las particiones con semilla fija y documenta sus distribuciones de clase.

[&larr; Volver a Manuales prácticos](index.md)
