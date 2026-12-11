# Modelo de ventas según la inversión en publicidad

Proyecto académico de la asignatura *Fundamentos de Gestión de Datos* (Politécnico Internacional, 2026).

## Pregunta de negocio

¿Cuánto influye la inversión en publicidad (TV, radio y redes sociales) en las ventas de una empresa, y cuántas ventas puede esperar con un presupuesto determinado?

## Datos

Set de datos de 200 meses de una empresa ficticia, generado con semilla fija (`seed=42`) para que el análisis se pueda reproducir:

- **TV**, **Radio** y **Redes**: inversión mensual en cada medio (millones de pesos).
- **Ventas**: unidades vendidas en el mes (miles de unidades).

## Qué hice

1. **Exploración** con pandas: estructura de los datos, estadísticas descriptivas y correlaciones.
2. **Visualización** con matplotlib: relación de cada medio con las ventas y mapa de correlación.
3. **Regresión lineal simple** (Ventas vs. TV) por mínimos cuadrados.
4. **Regresión lineal múltiple** (TV + Radio + Redes) con `numpy.linalg.lstsq`.
5. **Comparación de modelos** con R² y error medio absoluto.
6. **Simulación de escenarios** de inversión con el modelo.

![Relación de cada medio con las ventas](imagenes/relacion_medios.png)

## Resultados

| Modelo | R² | Error medio absoluto |
|---|---|---|
| Simple (solo TV) | 0,565 | 2,762 |
| Múltiple (TV + Radio + Redes) | **0,890** | **1,348** |

Modelo múltiple: `Ventas = 2,733 + 0,0464·TV + 0,1990·Radio + 0,0045·Redes`

![Valores reales vs. predichos](imagenes/real_vs_predicho.png)

### Escenarios con un presupuesto de 150 millones

| Escenario | TV | Radio | Redes | Ventas estimadas (miles de unidades) |
|---|---|---|---|---|
| A: Todo en TV | 150 | 0 | 0 | 9,69 |
| B: Mixto | 100 | 30 | 20 | **13,43** |
| C: Todo en Redes | 0 | 0 | 150 | 3,41 |

![Ventas estimadas por escenario](imagenes/escenarios.png)

## Conclusiones

- **TV** es el medio con mayor impacto en las ventas, **Radio** aporta de forma moderada y **Redes** casi no influye en este set de datos.
- El modelo múltiple mejora claramente al simple: sube el R² de 0,565 a 0,890 y reduce el error a la mitad.
- Con el mismo presupuesto, una **mezcla de TV y Radio** genera cerca de 4 veces más ventas que invertir todo en redes.

## Archivos

- [`modelo_ventas_publicidad.ipynb`](modelo_ventas_publicidad.ipynb): cuaderno de Jupyter con todo el código, gráficos y explicación.

**Herramientas:** Python, pandas, NumPy, matplotlib, Jupyter.
