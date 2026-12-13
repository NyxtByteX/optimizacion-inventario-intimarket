# Optimización del Abastecimiento de Inventario — IntiMarket

Modelo prescriptivo de **Programación Lineal Entera (PLE)** desarrollado en Python para optimizar las decisiones de reposición de inventario en una cadena retail ficticia de 5 tiendas y 20 productos.

Mediante `PuLP 3.3.0` y el solucionador `CBC`, se determinan las cantidades enteras de reposición necesarias para cubrir la demanda proyectada durante un horizonte de planificación de 2 días, minimizando el volumen total de abastecimiento.

## Resultados principales

| Indicador | Resultado |
|---|---:|
| Registros históricos analizados | 73,100 |
| Tiendas | 5 |
| Productos | 20 |
| Combinaciones tienda–producto | 100 |
| Reposición mínima total | **930 unidades** |
| Combinaciones que requieren reposición | 92 |
| Combinaciones autosuficientes | 8 |
| Estado del solucionador | **Optimal** |

## Problema de negocio

Una planificación inadecuada del inventario puede generar quiebres de stock o exceso de existencias. El proyecto busca determinar cuánto reponer en cada combinación tienda–producto para cubrir la demanda estimada, aprovechando el inventario disponible.

El diagnóstico inicial identificó una cobertura promedio de inventario de aproximadamente **1.94 días de demanda**, lo que evidencia un margen operativo ajustado.

## Metodología

El desarrollo comprende cuatro etapas:

1. **Auditoría de datos:** revisión de 73,100 registros, valores faltantes, duplicados e inconsistencias.
2. **Preparación de variables:** tratamiento de 673 pronósticos negativos mediante una variable ajustada, conservando los datos originales.
3. **Modelado matemático:** cálculo del inventario disponible y proyección de demanda para cada combinación tienda–producto.
4. **Optimización:** ejecución del modelo de Programación Lineal Entera y validación de las restricciones mediante CBC.

## Formulación matemática

Sea <i>i</i> cada combinación tienda–producto, con <i>i</i> ∈ {1, 2, ..., 100}.

**Variable de decisión**

```math
x_i \in \mathbb{Z}_{\geq 0}
```

Cantidad entera de unidades a reponer en cada combinación tienda–producto.

**Función objetivo**

Minimizar el volumen total de reposición:

```math
\min Z = \sum_{i=1}^{100} x_i
```

**Restricción de cobertura**

```math
I_i + x_i \geq D_i \quad \forall i \in \{1, 2, \ldots, 100\}
```

Donde:
- <i>I<sub>i</sub></i>: inventario promedio disponible.
- <i>x<sub>i</sub></i>: cantidad de unidades a reponer.
- <i>D<sub>i</sub></i>: demanda proyectada para dos días.

El modelo garantiza que el inventario disponible más las unidades repuestas cubran la demanda estimada.

## Análisis de escenarios

Se evaluó el impacto de incrementos en la demanda sobre las necesidades de reposición.

| Escenario | Incremento de demanda | Reposición total |
|---|---:|---:|
| Base | 0 % | **930 unidades** |
| Incremento 10 % | +10 % | **3,739 unidades** |
| Incremento 20 % | +20 % | **6,574 unidades** |

Los resultados muestran que una variación relativamente pequeña de la demanda puede incrementar considerablemente las necesidades de abastecimiento cuando el inventario inicial presenta una cobertura ajustada.

## Visualización de resultados

**Reposición requerida por tienda**

![Reposición por tienda](Salidas_intimarket/fig1_reposicion_por_tienda.png)

**Productos con mayor demanda acumulada**

![Top 10 productos](Salidas_intimarket/fig2_top10_productos.png)

**Comparación de escenarios de demanda**

![Análisis de sensibilidad](Salidas_intimarket/fig3_sensibilidad_total.png)

**Sensibilidad por tienda**

![Sensibilidad por tienda](Salidas_intimarket/fig4_sensibilidad_por_tienda.png)

## Tecnologías utilizadas

- **Python:** desarrollo y procesamiento.
- **Pandas:** limpieza, transformación y análisis de datos.
- **NumPy:** operaciones numéricas.
- **PuLP (`3.3.0`):** formulación del modelo de optimización.
- **CBC:** solución del problema de programación entera.
- **Matplotlib:** visualización de resultados.
- **Jupyter Notebook / Google Colab:** entorno de desarrollo.

## Estructura del repositorio

```text
optimizacion-inventario-intimarket/
│
├── IntiMarket_Optimizacion_Inventario_Final.ipynb
├── 3044-E.I.-DELAVEGAANA.pdf
├── Presentación.pptx
├── retail_store_inventory.csv
├── requirements.txt
├── README.md
│
└── Salidas_intimarket/
    ├── solucion_optima_100_combinaciones.csv
    ├── resumen_por_tienda.csv
    ├── resumen_por_producto.csv
    ├── indicadores_desempeno.csv
    ├── analisis_sensibilidad.csv
    ├── sensibilidad_por_tienda.csv
    ├── fig1_reposicion_por_tienda.png
    ├── fig2_top10_productos.png
    ├── fig3_sensibilidad_total.png
    └── fig4_sensibilidad_por_tienda.png
```

## Ejecución

Clonar el repositorio e instalar las dependencias:

```bash
git clone [https://github.com/NyxtByteX/optimizacion-inventario-intimarket.git](https://github.com/NyxtByteX/optimizacion-inventario-intimarket.git)
cd optimizacion-inventario-intimarket
pip install -r requirements.txt
```

Abrir `IntiMarket_Optimizacion_Inventario_Final.ipynb` en Jupyter Notebook o Google Colab y ejecutar las celdas en orden.

## Datos y alcance

**Fuente:** [Retail Store Inventory Forecasting Dataset — Kaggle](https://www.kaggle.com/datasets).

IntiMarket es un caso académico ficticio desarrollado con datos públicos. El modelo utiliza promedios históricos y demanda determinística para un horizonte de dos días. No contempla restricciones globales de presupuesto, capacidad logística, almacenamiento ni disponibilidad de proveedores.

---

**Proyecto académico de Ciencia de Datos e Inteligencia Artificial | Optimización prescriptiva aplicada a operaciones retail.**
