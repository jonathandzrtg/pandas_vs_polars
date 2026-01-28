# 🚀 Pandas vs Polars: Benchmark de Rendimiento

## ¿Spark es demasiado y Pandas se queda corto?

Todos sabemos que Spark llegó para revolucionar el procesamiento de Big Data gracias al cómputo distribuido. Sin embargo, no siempre es la opción más eficiente, ni la más barata, cuando no estamos hablando de petabytes, sino de volumetría media-alta.

Por otro lado, Pandas es el rey de la exploración de datos, pero todos hemos sufrido ese `OutOfMemoryError` o tiempos de espera largos cuando el dataset crece un poco más de la cuenta.

Aquí es donde entra **Polars** como una solución poderosa y eficiente 🐻❄️

## ¿Por qué Polars es diferente?

A diferencia de Pandas, Polars está escrito en **Rust**. Esto no es solo un detalle técnico; implica:

### 🎯 Ventajas Técnicas

- ✅ **Gestión de Memoria**: Basado en Apache Arrow, elimina copias innecesarias de datos
- ✅ **Paralelismo Nativo**: Utiliza todos los núcleos de la CPU automáticamente, superando la limitación single-core de Pandas
- ✅ **Lazy Evaluation**: El optimizador de consultas planifica la ejecución más eficiente antes de procesar los datos, similar a Spark pero en una sola máquina
- ✅ **Agnóstico y Portable**: Al ser una librería de Python altamente eficiente, no requiere gestión de clústeres. Esto permite desplegar pipelines de alto rendimiento en arquitecturas Serverless (AWS Lambda, Azure Functions, Google Cloud Run) o contenedores ligeros, reduciendo drásticamente la complejidad y el TCO (Total Cost of Ownership)

## 📊 Resultados del Benchmark

### Configuración de la Prueba

- **Archivo**: 2019-Oct.csv
- **Tamaño**: ~8.5 GB
- **Registros**: 67.5 Millones

### Pipeline de Procesamiento

1. Lectura de CSV con parsing de fechas
2. Filtrado (precio > 100)
3. Agrupación por `event_type` y `brand`
4. Agregaciones (conteo y promedio de precio)
5. Ordenamiento por múltiples columnas
6. Escritura a formato Delta Lake

### ⚡ Resultados

| Métrica | 🐼 Pandas | 🐻❄️ Polars | Mejora |
|---------|-----------|----------|--------|
| **Lectura** | 13m 43s 31ms | 3s 939ms | **~200x más rápido** |
| **Transformaciones** | 37s 944ms | 17s 586ms | **~2x más rápido** |
| **Escritura** | 0s 235ms | 0s 251ms | Similar |
| **TOTAL** | **14m 21s 214ms** | **21s 777ms** | **~40x más rápido** |

> 💡 **Conclusión**: Polars fue aproximadamente **40 veces más rápido** en el proceso global y **200 veces más rápido** en la lectura del archivo. Todo esto sin necesidad de configurar un clúster de Spark.

## 🔄 Tabla de Comandos Equivalentes

| Operación | 🐼 Pandas | ⚡ PySpark | 🐻❄️ Polars |
|-----------|-----------|-----------|-------------|
| **Lectura CSV** | `pd.read_csv("file.csv")` | `spark.read.csv("file.csv")` | `pl.read_csv("file.csv")` |
| **Lectura Lazy** | N/A | `spark.read.csv("file.csv")` | `pl.scan_csv("file.csv")` |
| **Seleccionar columnas** | `df[["col1", "col2"]]` | `df.select("col1", "col2")` | `df.select(["col1", "col2"])` |
| **Filtrar filas** | `df[df["col"] > 10]` | `df.filter(col("col") > 10)` | `df.filter(pl.col("col") > 10)` |
| **Agregar columna** | `df["new"] = df["col"] * 2` | `df.withColumn("new", col("col") * 2)` | `df.with_columns((pl.col("col") * 2).alias("new"))` |
| **Renombrar columna** | `df.rename(columns={"old": "new"})` | `df.withColumnRenamed("old", "new")` | `df.rename({"old": "new"})` |
| **Ordenar** | `df.sort_values("col")` | `df.orderBy("col")` | `df.sort("col")` |
| **Agrupar y agregar** | `df.groupby("col").agg({"val": "sum"})` | `df.groupBy("col").agg(sum("val"))` | `df.group_by("col").agg(pl.col("val").sum())` |
| **Join** | `df1.merge(df2, on="key")` | `df1.join(df2, on="key")` | `df1.join(df2, on="key")` |
| **Eliminar duplicados** | `df.drop_duplicates()` | `df.dropDuplicates()` | `df.unique()` |
| **Eliminar nulos** | `df.dropna()` | `df.dropna()` | `df.drop_nulls()` |
| **Rellenar nulos** | `df.fillna(0)` | `df.fillna(0)` | `df.fill_null(0)` |
| **Contar filas** | `len(df)` | `df.count()` | `df.height` |
| **Contar columnas** | `len(df.columns)` | `len(df.columns)` | `df.width` |
| **Primeras N filas** | `df.head(5)` | `df.show(5)` | `df.head(5)` |
| **Estadísticas** | `df.describe()` | `df.describe()` | `df.describe()` |
| **Aplicar función** | `df["col"].apply(func)` | `df.withColumn("col", udf(func)(col("col")))` | `df.select(pl.col("col").map_elements(func))` |
| **Filtros múltiples (AND)** | `df[(df["a"] > 1) & (df["b"] < 5)]` | `df.filter((col("a") > 1) & (col("b") < 5))` | `df.filter((pl.col("a") > 1) & (pl.col("b") < 5))` |
| **Filtros múltiples (OR)** | `df[(df["a"] > 1) \| (df["b"] < 5)]` | `df.filter((col("a") > 1) \| (col("b") < 5))` | `df.filter((pl.col("a") > 1) \| (pl.col("b") < 5))` |
| **Seleccionar por tipo** | `df.select_dtypes(include=["int64"])` | `df.select([c for c in df.columns if ...])` | `df.select(pl.col(pl.Int64))` |
| **Pivotar** | `df.pivot_table(...)` | `df.groupBy(...).pivot(...)` | `df.pivot(...)` |
| **Melt/Unpivot** | `df.melt(...)` | `df.unpivot(...)` | `df.melt(...)` |
| **Concatenar vertical** | `pd.concat([df1, df2])` | `df1.union(df2)` | `pl.concat([df1, df2])` |
| **Concatenar horizontal** | `pd.concat([df1, df2], axis=1)` | `df1.join(df2, ...)` | `pl.concat([df1, df2], how="horizontal")` |
| **Escribir CSV** | `df.to_csv("file.csv")` | `df.write.csv("file.csv")` | `df.write_csv("file.csv")` |
| **Escribir Parquet** | `df.to_parquet("file.parquet")` | `df.write.parquet("file.parquet")` | `df.write_parquet("file.parquet")` |
| **Ejecutar query** | N/A | `spark.sql("SELECT ...")` | `df.sql("SELECT ...")` |
| **Window functions** | `df.rolling(window=3).mean()` | `df.withColumn(..., func().over(window))` | `df.select(pl.col("val").rolling_mean(3))` |
| **Expresiones condicionales** | `df["new"] = np.where(cond, a, b)` | `df.withColumn("new", when(cond, a).otherwise(b))` | `df.with_columns(pl.when(cond).then(a).otherwise(b).alias("new"))` |

## 💻 Ejemplo de Código

### 📖 Curva de Aprendizaje Mínima

Otra ventaja es la curva de aprendizaje. Si ya usas Pandas o PySpark, la sintaxis te resultará muy familiar:

```python
# Pandas
df[df['zona'] == 'Norte'].groupby('fecha')['ventas'].sum()

# PySpark
df.filter(col('zona') == 'Norte').groupBy('fecha').agg(sum('ventas'))

# Polars
df.filter(pl.col('zona') == 'Norte').group_by('fecha').agg(pl.col('ventas').sum())
```

### Ejemplo Completo con Polars

```python
import polars as pl

# Modo Lazy - Optimización automática
q = (
    pl.scan_csv("data.csv")  # Lazy evaluation
    .filter(pl.col("price") > 100)
    .group_by(["event_type", "brand"])
    .agg([
        pl.col("product_id").count().alias("total_events"),
        pl.col("price").mean().alias("avg_price")
    ])
    .sort(["event_type", "brand"])
    .collect()  # Ejecutar el plan optimizado
)
```

### Comparación con Pandas

```python
import pandas as pd

# Pandas - Ejecución inmediata
df = pd.read_csv("data.csv")
result = (
    df[df["price"] > 100]
    .groupby(["event_type", "brand"])
    .agg(
        total_events=("product_id", "count"),
        avg_price=("price", "mean")
    )
    .reset_index()
    .sort_values(["event_type", "brand"])
)
```

## 🎯 ¿Cuándo usar cada herramienta?

### Usa Polars cuando:

- ✅ Trabajas con datasets > 1 GB
- ✅ Necesitas máximo rendimiento en una sola máquina
- ✅ Quieres optimizar costos de infraestructura
- ✅ Despliegas en entornos Serverless o contenedores
- ✅ Requieres procesamiento paralelo automático

### Usa Pandas cuando:

- ✅ Datasets pequeños (< 500 MB)
- ✅ Prototipado rápido y exploración
- ✅ Dependencias críticas del ecosistema Pandas
- ✅ Integraciones específicas con bibliotecas legacy

### Usa Spark cuando:

- ✅ Datos distribuidos en múltiples nodos (petabytes)
- ✅ Infraestructura de clúster ya establecida
- ✅ Procesamiento distribuido es requisito

## 🚀 Conclusión

**Polars es la solución ideal para el "limbo" del procesamiento de datos**: cuando Pandas se queda corto pero Spark es excesivo.

Con una curva de aprendizaje mínima (sintaxis familiar), rendimiento excepcional y sin necesidad de infraestructura compleja, Polars se posiciona como la herramienta del futuro para Data Engineering y Data Science en Python.

---

### 📚 Recursos

- [Documentación oficial de Polars](https://pola-rs.github.io/polars/)
- [Guía de migración desde Pandas](https://pola-rs.github.io/polars/user-guide/migration/pandas/)
- [Polars Cheat Sheet](https://franzdiebold.github.io/polars-cheat-sheet/Polars_cheat_sheet.pdf)
- Código de este benchmark: Ver notebooks en este repositorio

### 📊 Dataset

**eCommerce Behavior Data from Multi Category Store**
- Autor: [Michael Kechinov](https://www.kaggle.com/mkechinov)
- Fuente: [Kaggle Dataset](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store)
- Licencia: Disponible para uso público

---

💡 **Tip**: La sintaxis de Polars es muy similar a Pandas y PySpark, lo que facilita la migración y reduce la curva de aprendizaje.

#DataEngineering #DataScience #Python #Rust #Polars #BigData #Performance #Pandas #Spark
