# 📚 Resumen Completo — Ciencia de Datos
### UADE · Licenciatura en Gestión de TI · 4° Año · 1er Cuatrimestre 2026
**Docente:** Ing. Hernán Ordiales | **Alumno:** Tomás Lonati

---

> **⚠️ ALERTA PARCIAL (Clase 4 — dato directo del docente):**
> *"No va a pedir que escribamos código Python como tal, pero SÍ puede preguntar: 'tenés una tabla con N filas, M columnas y X nulos. ¿Cómo los limpiarías? ¿Vale la pena limpiarlos?'"*

---

# MÓDULO 1 — Introducción a la Ciencia de Datos

## 1.1 ¿Qué es la Ciencia de Datos?

La Ciencia de Datos es la disciplina que permite **extraer valor** de los datos para la toma de decisiones. Combina estadística, programación y conocimiento del dominio de negocio.

### La Pirámide del Conocimiento (BI)

| Nivel | Concepto | ¿Qué conocemos? | Ejemplo |
|---|---|---|---|
| 4 (base) | **Dato** | Nada aún — representación simbólica aislada | "28°C en Buenos Aires" |
| 3 | **Información** | El QUÉ — datos organizados con contexto | "Hoy es 4°C más que el promedio de marzo" |
| 2 | **Conocimiento** | El CÓMO y el QUIÉN — patrones analizados | "Si supera 27°C, el consumo eléctrico sube 70%" |
| 1 (cima) | **Sabiduría** | El POR QUÉ — aplicación con criterio | "Activo medidas preventivas para evitar cortes" |

> **Clave:** Los niveles 1 y 2 (Sabiduría e Información) son el dominio del BI (Business Intelligence).

---

## 1.2 El Data Pipeline (Tubería de Datos)

El pipeline es la secuencia de procesos que recorre un dato. **Cada proceso debe estar desacoplado** del siguiente.

```
Datos → [Ingesta/Recolección] → [Almacenamiento] → [Procesamiento/Análisis] → [Consumo/Visualización]
```

**Principio fundamental:** Si un paso falla, no debe romper los demás. El desacoplamiento permite escalar, mantener y debuggear cada etapa de forma independiente.

---

## 1.3 Formas de Organización de los Datos

| Tipo | Descripción | Ejemplos |
|---|---|---|
| **Estructurada** | Esquema fijo, tabla con filas/columnas | Base de datos relacional, Excel |
| **Semi-estructurada** | Tiene cierta estructura pero no es rígida | XML, JSON, datos de sensores IoT |
| **No estructurada** | Sin estructura predefinida | Texto libre, imágenes, video, audio |

**¿Cómo transformar datos no estructurados a estructurados?** Se parsean con un script (Python) y se cargan en una base de datos relacional. Ej: parsear títulos de películas + metadata de una API para armar una tabla.

---

## 1.4 Conceptos Clave

### KPI vs Métrica
- **Métrica:** mide un valor sobre un proceso (ej: tiempo de respuesta del servidor, % de conversión).
- **KPI (Key Performance Indicator):** es una métrica que está **directamente asociada a un objetivo estratégico de la empresa**. Todo KPI es una métrica, pero no toda métrica es un KPI.

### Dataset
- Conjunto de datos organizados, generalmente en forma tabular (filas = registros, columnas = atributos).
- El **tamaño** no define si es "Big Data" — lo definen las características del problema.

### Tablero de Comandos (Dashboard)
- Herramienta visual que concentra KPIs e indicadores en tiempo real para soporte de decisiones.

---

## 1.5 Big Data — Las 6 V's

> *"El término proviene de la industria, NO de la academia"*

| V | Descripción |
|---|---|
| **Volumen** | Gran cantidad de datos generados (en 2020 se generaron 59 ZB; proyección 175 ZB para 2025) |
| **Velocidad** | Rapidez de generación y procesamiento (ej: millones de eventos por segundo en redes sociales) |
| **Variedad** | Múltiples tipos y fuentes de datos (estructurados, semi, no estructurados) |
| **Veracidad** | Confiabilidad de los datos — grados variables de certeza |
| **Variabilidad** | Los datos pueden cambiar de significado según el contexto |
| **Valor** | La capacidad de extraer información útil: patrones, tendencias, proyecciones |

---

# MÓDULO 2 — Data Warehouse (DW)

## 2.1 Definición (Bill Inmon)

> *"Un Data Warehouse es una colección de datos derivados **orientados a un tema**, **integrados**, **variables en el tiempo** y **no volátiles**, que se utilizan para el soporte del proceso de **toma de decisiones**."*

### Las 4 características del DW:

| Característica | Significado |
|---|---|
| **Orientado a un tema** | Los datos se clasifican según el interés del negocio, NO según las aplicaciones |
| **Integrado** | Unifica datos de múltiples fuentes resolviendo diferencias de nombres, formatos, unidades |
| **Variable en el tiempo** | Contiene datos históricos (5-10 años vs 30-90 días en sistemas transaccionales) |
| **No volátil** | Solo tiene dos operaciones: **carga inicial** y **consulta**. No se actualizan registros |

---

## 2.2 ¿Por qué es importante el DW?

En empresas grandes existen múltiples fuentes de datos (ERP, CRM, archivos, APIs). El DW permite:
1. **Centralizar** todos los datos en un único repositorio
2. **Desacoplar** la analítica de los sistemas operacionales (evitar saturar las BD de producción)
3. **Habilitar reportes históricos** y análisis de tendencias
4. **Soportar BI** — Business Intelligence para la toma de decisiones estratégicas

> **Ideal:** Una empresa debería tener UN ÚNICO Data Warehouse que unifique TODOS sus datos.

---

## 2.3 OLTP vs OLAP

| Característica | **OLTP** (Producción) | **OLAP** (Análisis) |
|---|---|---|
| **Propósito** | Operación diaria | Análisis e informes |
| **Diseño** | Relacional normalizado | Dimensional (hechos + dimensiones) |
| **Escrituras** | Por fila (alta frecuencia) | Columnar (carga masiva periódica) |
| **Lecturas** | Pocas, de baja complejidad | Muchas, complejas y sobre grandes volúmenes |
| **Datos** | Actuales (30-90 días) | Históricos (5-10 años) |
| **Prioridad** | Integridad y consistencia | Performance de lectura |
| **Redundancia** | Minimizada (normalización) | Admitida (para performance) |
| **Ejemplos** | ERP, CRM, sistemas de ventas | Data Warehouse, Data Mart |

---

## 2.4 ETL vs ELT

### ETL — Extract, Transform, Load (tradicional)
```
Fuentes → [EXTRAER] → [TRANSFORMAR] → [CARGAR al DW]
```
- Se transforma ANTES de cargar.
- Si la transformación falla, **se detiene la carga** (bloqueo total).
- Ideal para datos estructurados y simples (CSV, tabular).

### ELT — Extract, Load, Transform (moderno)
```
Fuentes → [EXTRAER] → [CARGAR al DW] → [TRANSFORMAR]
```
- Se carga todo primero, incluso en crudo. Se transforma después.
- Si la transformación falla, **los datos ya están en el DW** (no bloquea).
- Ideal para Big Data, datos no estructurados, cuando el almacenamiento es barato.

> *"El tamaño creciente de los datos, el almacenamiento en la nube más económico y una conexión a Internet más rápida hicieron que el ELT tuviera sentido"*

**Ventaja del ELT:** sirve para auditoría (tenés los datos crudos) y para "atajarse" si cambia el input.

---

## 2.5 Arquitectura Medallion (capas del DW)

Organiza los datos por **calidad creciente**:

```
Fuentes → [BRONCE/RAW] → [PLATA/STAGING] → [ORO/MART] → Herramientas de análisis
```

| Capa | Nombre | Estado de los datos |
|---|---|---|
| 🥉 **Bronce** | RAW | Sin procesar — tal como vienen de la fuente |
| 🥈 **Plata** | Staging | Validados y limpios — procesados |
| 🥇 **Oro** | Mart/Reportes | Enriquecidos — con cálculos, sumas, métricas |

> **Regla clave:** Las herramientas de BI (Power BI, Tableau) deben consumir SOLO la capa **Oro**. Esto garantiza:
> - Calidad del análisis
> - Seguridad (solo ven lo que necesitan)
> - Performance (datos ya procesados)

---

## 2.6 Métricas y Dimensiones (Modelado Dimensional)

### Métricas (Hechos)
- Responden a: **¿CUÁNTO?**
- Son datos **cuantitativos** de negocio
- Se almacenan en la **tabla de hechos (fact table)**
- Ejemplos: monto de venta, unidades vendidas, minutos de llamada, importe total

### Dimensiones
- Responden a: **¿CUÁNDO? ¿DÓNDE? ¿QUIÉN? ¿QUÉ?**
- Son datos **cualitativos** — perspectivas de análisis
- La dimensión más importante siempre es el **TIEMPO**
- Ejemplos: tiempo (fecha, mes, trimestre, año), producto, sucursal, cliente, vendedor

> **Concepto clave:** *El conjunto de Dimensiones y Métricas representan un Modelo de Negocio*

---

## 2.7 Esquemas de Diseño del DW

### ⭐ Esquema Estrella (Star Schema)
- **Una tabla de hechos central** rodeada de tablas de dimensiones
- Las dimensiones se conectan DIRECTAMENTE a la tabla de hechos mediante FK
- **Mínima cantidad de JOINs** → máxima performance de lectura
- Admite cierta **redundancia** (ej: columna "trimestre" en la dimensión Fechas aunque se pueda calcular)
- **Ideal cuando:** se prioriza la velocidad de consulta y las dimensiones son simples

**Estructura:**
```
            [Dim_Tiempo]
                |
[Dim_Cliente] — [HECHOS_Ventas] — [Dim_Producto]
                |
            [Dim_Sucursal]
```

### ❄️ Esquema Copo de Nieve (Snowflake Schema)
- Las dimensiones están **normalizadas** — se descomponen en sub-dimensiones
- Ej: Dim_Producto → Dim_Categoria → Dim_Subcategoria
- **Más JOINs** que el estrella → menor performance
- Ventaja: **menos redundancia** de datos
- **Ideal cuando:** el espacio de almacenamiento es un factor crítico y las dimensiones son complejas

### 🌌 Esquema Constelación (Galaxy Schema / Fact Constellation)
- **Múltiples tablas de hechos** que comparten dimensiones
- La dimensión Tiempo SIEMPRE está presente y es compartida
- **Ideal cuando:** hay múltiples procesos de negocio a analizar (ej: ventas + compras + inventario)

### Comparativa de Esquemas

| Criterio | Estrella | Copo de Nieve | Constelación |
|---|---|---|---|
| Nro. de JOINs | Mínimo | Más que estrella | Variable |
| Redundancia | Tiene | Mínima | Variable |
| Performance | ⭐ Más alta | Media | Media |
| Complejidad | Baja | Media | Alta |
| Uso típico | La más usada | Dimensiones complejas | Múltiples hechos |

---

## 2.8 Data Mart

> Un **Data Mart** es un **subconjunto del DW** especializado y enfocado en un área específica (ventas, finanzas, marketing). Facilita el análisis rápido para un área de la empresa sin necesidad de acceder al DW completo.

---

# MÓDULO 3 — Calidad y Gobierno de Datos

## 3.1 ¿Qué es la Calidad de Datos?

> *"La calidad de los datos debe ser entendida dentro del contexto de **'aptitud para su uso'"*

Los datos son de calidad cuando son **aptos para ser usados** en:
- El entrenamiento de un modelo de ML
- La toma de decisiones de negocio

**La calidad HAY QUE MEDIRLA** — se deben definir métricas y atributos de calidad concretos.

---

## 3.2 ¿Por qué importa la calidad?

- Permite **tomar decisiones justificadas**
- Optimiza los ciclos decisorios al minimizar las validaciones
- Proporciona información **precisa y oportuna**
- Aporta el **margen de error** sobre los datos disponibles

### Consecuencias de una mala gestión:
- Problemas legales (información legalmente comprometida)
- Mala toma de decisiones / negociaciones con datos inexactos
- Pérdida de ventas y reputación
- Ejemplos concretos:
  - Enviar correos a dos domicilios diferentes del mismo afiliado
  - Campañas de marketing con "Hola Usuario:" (nombre vacío)
  - Reponer stock de un producto duplicado con códigos diferentes

---

## 3.3 Tipos de Datos Problemáticos

| Tipo | Descripción |
|---|---|
| **Datos No Útiles** | Se generan por la operación pero no tienen finalidad analítica |
| **Datos "Sucios"** | Inválidos o incorrectos — generan daño al tomarse para decisiones |
| **Datos No Estructurados** | Disponibles pero no preparados — necesitan "enriquecimiento" antes de ser consumidos |

---

## 3.4 Criterios de Calidad de Datos

| Criterio | Definición |
|---|---|
| **Exactitud** | Los datos deben ser precisos y reflejar la realidad actual del entorno |
| **Integridad** | Los datos deben ser exhaustivos — información incompleta puede ser inservible |
| **Pertinencia** | Los datos proporcionan lo que se necesita — cada dato tiene un propósito claro |
| **Coherencia** | Los datos no se contradicen entre fuentes distintas |
| **Accesibilidad** | Los datos deben ser accesibles para las partes pertinentes |
| **Relevancia** | Idoneidad, valor e importancia de los datos para los propósitos informativos |

---

## 3.5 Métricas de Calidad de Datos (Las 6 métricas del ciclo)

| Métrica | Definición | Ejemplo |
|---|---|---|
| **Completitud** | Proporción de datos almacenados vs el 100% posible | 294/300 registros = 98% completos |
| **Oportunidad** | Los datos están disponibles cuando se los necesita | Uptime del sistema para reportes urgentes |
| **Validez** | Los datos se ajustan al formato, tipo y rango definido | Código de clase: AAA99 (3 letras + 2 números) |
| **Integridad** | Correctitud y completitud de la información | Fechas de nacimiento coherentes con edad |
| **Unicidad** | Ningún dato se graba más de una vez | 500 alumnos reales / 520 registros = 96.2% unicidad |
| **Consistencia/Coherencia** | Ausencia de diferencia al comparar representaciones del mismo dato | La fecha de nacimiento es igual en el registro físico y en la BD |

**Métricas adicionales:**
- **Precisión:** grado en que los datos describen correctamente el objeto o evento
- **Puntualidad:** los datos representan la realidad desde el punto requerido en el tiempo

---

## 3.6 Cómo Medir la Calidad

El proceso de **Perfilado de Datos** consiste en:
1. Transformar el concepto de calidad en algo **mensurable**
2. Establecer las condiciones que deben satisfacer los datos para considerarse válidos
3. Obtener la **distribución** de los datos respecto a la regla acordada
4. **Identificar** el conjunto de datos que NO satisface la regla

**Medición práctica:**
- Establecer el **grado porcentual de adherencia** de cada regla
- Ponderar el cumplimiento de cada Área Temática (DataMart)
- Fijar objetivos claros de mejora

---

## 3.7 Gestión de la Calidad: Reactiva vs Proactiva

| Tipo | Características | Ejemplos |
|---|---|---|
| **Reactiva** ❌ | Se actúa cuando el problema ya ocurrió | Optimización, troubleshooting, mejora de performance |
| **Proactiva** ✅ | Se planifica para evitar llegar al problema | Gobernanza, roles/responsabilidades, expectativas de calidad, tecnología |

> *"Si todas tus gestiones son reactivas, es porque algo estás haciendo mal"*

### Los 4 pilares de la gestión proactiva:
1. **Gobernanza:** reglas, políticas y control
2. **Roles y Responsabilidades:** quién es dueño de cada dato
3. **Expectativas de Calidad:** definición clara de qué es "bueno"
4. **Tecnología (Plataforma Técnica):** herramientas para implementarlo

---

# MÓDULO 4 — Análisis Exploratorio de Datos (EDA)

## 4.1 ¿Qué es el EDA?

El EDA transforma datos crudos en conclusiones a través de:

```
Raw Data → [Análisis Exploratorio] → Conclusiones
```

### Cuatro objetivos del EDA:
1. **Análisis Descriptivo** — estadísticas básicas (media, mediana, desvío, min, max)
2. **Descubrir y entender Patrones** — tendencias, estacionalidades, agrupamientos
3. **Identificar Anomalías y Valores Atípicos (Outliers)** — datos que se alejan del comportamiento normal
4. **Encontrar Relaciones** — correlaciones entre variables

---

## 4.2 ¿Por qué visualizar? (El Cuarteto de Anscombe)

Francis Anscombe demostró que **4 datasets completamente diferentes pueden tener exactamente las mismas estadísticas descriptivas** (misma media, misma correlación, misma línea de regresión) pero comportarse de manera radicalmente distinta visualmente.

> **Conclusión:** Los gráficos NO son decoración. Son una **herramienta de análisis** imprescindible para entender los datos antes de modelar.

---

## 4.3 Herramientas de Visualización

### Gráficos principales:
| Gráfico | Cuándo usarlo |
|---|---|
| **Histograma** | Distribución de una variable numérica |
| **Gráfico de Caja (Boxplot)** | Identificar outliers y distribución (Q1, mediana, Q3, IQR) |
| **Gráfico de Dispersión (Scatter)** | Relaciones entre dos variables numéricas |
| **Gráfico de Burbujas** | Relación entre 3 variables (x, y, tamaño de burbuja) |
| **Treemap** | Proporciones de datos categóricos jerárquicos |
| **Heatmap de Correlación** | Mapa de calor para ver correlaciones entre todas las variables |

### Librerías Python:
- **Pandas** — manipulación de datos y estadísticas básicas (`df.info()`, `df.describe()`)
- **Matplotlib** — gráficos base de Python
- **Seaborn** — gráficos estadísticos avanzados (heatmaps, boxplots)
- **Plotly** — gráficos interactivos

---

## 4.4 Proceso EDA en la Práctica

### Paso 1: Carga y exploración inicial
```python
df.info()        # tipos de datos, nulos, cantidad de filas
df.describe()    # estadísticas descriptivas de columnas numéricas
df.head(10)      # primeras filas
df.isnull().sum() # conteo de valores nulos
```

### Paso 2: Detección de Nulos
**¿Qué hacer con los valores nulos?**

| Situación | Acción recomendada |
|---|---|
| El campo es crítico y no recuperable (ej: teléfono) | **Eliminar** la fila |
| El campo puede rellenarse con un valor indicativo | **Imputar** (ej: "Desconocido" para provincia) |
| Pocos nulos (< 5%) en columna importante | Imputar con media/mediana/moda |
| Muchos nulos (> 50%) en toda la columna | Considerar eliminar la columna |

> **Pregunta de parcial tipo:** "Tenés una tabla con 1000 filas, 10 columnas y 50 nulos en la columna 'teléfono'. ¿Cómo los limpiarías? ¿Vale la pena limpiarlos?" → Respuesta: dado que el teléfono es difícil de recuperar y puede ser opcional, conviene imputar con "Desconocido" o eliminar esas filas si el teléfono es campo crítico para el análisis.

### Paso 3: Identificación de Outliers
- Usar **Boxplot** (gráfico de caja) para visualizarlos
- Un outlier es un valor que se aleja significativamente del resto (ej: más de 1.5 × IQR del Q1/Q3)
- Decisión: ¿es un error de carga o un dato real extremo?

### Paso 4: Análisis de Correlaciones
- Usar **Heatmap** para ver la matriz de correlaciones
- Correlación ≈ 1: relación positiva fuerte
- Correlación ≈ -1: relación negativa fuerte
- Correlación ≈ 0: sin relación lineal

### Paso 5: Feature Engineering (Ingeniería de Variables)
- Crear nuevas columnas a partir de las existentes para enriquecer el análisis
- Ejemplo: calcular "edad" a partir de "fecha_nacimiento"

---

## 4.5 Uso del Color en Visualización

- **Color = información**, NO decoración
- Cada color debe representar algo y tener una razón de ser
- Reglas:
  - Menos colores es mejor
  - Usar gris como color base
  - Destacar lo importante con un color llamativo
  - **Evitar arco iris** (distorsiona la interpretación)
  - Mantener consistencia a lo largo del dashboard

---

## 4.6 Advertencia del EDA

> *"Del análisis exploratorio se pueden extraer HIPÓTESIS — luego deben ser contrastadas con los datos duros"*

El EDA genera hipótesis, no conclusiones definitivas. Para validar, se necesita estadística inferencial o modelado.

---

# MÓDULO 5 — El Camino del Dato (Actividad Integradora)

## 5.1 Concepto

El "Camino del Dato" describe el recorrido completo de un dato desde su origen hasta su uso en la toma de decisiones. En una empresa real, un dato puede pasar por:

```
[Sistema Operacional/OLTP] → [ETL] → [DW (capas Medallion)] → [Modelo Dimensional] → [BI/Dashboard/ML]
```

## 5.2 Caso Práctico (Tu Actividad: Aseguradora de Autos)

**Fuentes:** ERP (pólizas), CRM (clientes/brokers), API del portal de denuncias, archivos externos

**ETL:** Extracción → Limpieza/Normalización → Enriquecimiento (scores de riesgo, tasa de siniestralidad) → Carga al DW

**DW con Arquitectura Medallion:**
- Bronce: datos crudos tal como vienen del CRM/ERP
- Plata: datos procesados y normalizados
- Oro: datos enriquecidos con métricas calculadas

**Modelo Estrella (Siniestros):**
- Tabla de Hechos: `Siniestros` (monto, cantidad, score_fraude)
- Dimensiones: Tiempo, Cliente, Broker, Vehículo

**Consumo:** Dashboards de BI, modelos de detección de fraude

---

# 🎯 ANÁLISIS DEL MODELO DE PARCIAL

## Pregunta A — Diseño de un Data Warehouse

**Consigna (parafraseada):** *"Una cadena de alimentos para mascotas comercializa productos vendidos por sucursal, por semana, mes, trimestre y año. Construir el modelo dimensional adecuado e indicar qué tipo de diseño se utilizó."*

### Respuesta modelo:

**Identificación de métricas y dimensiones:**
- **Métricas (Hechos):** Unidades vendidas, Monto de venta, Costo del producto
- **Dimensiones:** Tiempo (semana/mes/trimestre/año), Sucursal (ubicación), Producto (nombre, categoría, marca)

**Diseño recomendado: Esquema Estrella**

```
              [Dim_Tiempo]
              id_tiempo
              fecha
              semana
              mes
              trimestre
              año
                  |
[Dim_Sucursal] — [HECHOS_Ventas] — [Dim_Producto]
id_sucursal    |  id_tiempo (FK)  |  id_producto
nombre         |  id_sucursal(FK) |  nombre
ciudad         |  id_producto(FK) |  categoría
región         |  unidades_vend.  |  marca
               |  monto_venta     |  precio_unitario
               |  costo_total     |
```

**Justificación (máximo 3 renglones):** Se optó por el esquema Estrella porque prioriza la **performance de lectura** con la mínima cantidad de JOINs, siendo ideal para consultas analíticas de ventas por múltiples perspectivas temporales y geográficas. La dimensión Tiempo incluye campos pre-calculados (semana, mes, trimestre, año) para evitar cálculos en tiempo de consulta, admitiendo la redundancia controlada característica del modelo.

---

## Pregunta B — Diseño de DW y calidad/tipos de diseño

**Consigna (parafraseada):** *"Justifique por qué en un esquema de diseño de DW puede identificar 'outliers' como atípicos durante el proceso de EDA."*

### Respuesta modelo:

En un DW los datos están **concentrados y estandarizados** provenientes de múltiples fuentes (bronce → plata → oro). Esto permite que durante el EDA sobre la capa Oro se puedan detectar valores atípicos (outliers) que de otro modo estarían dispersos en sistemas operacionales aislados. Por ejemplo: en un esquema Estrella con datos de ventas, un boxplot sobre la métrica "monto_venta" puede revelar transacciones extremadamente altas que podrían indicar errores de carga o fraude. La **dimensión Tiempo** permite además detectar outliers estacionales (ej: ventas anormalmente bajas en un mes específico).

---

## Pregunta C — Tipos de gráficos en EDA

**Consigna (parafraseada):** *"Mencionar al menos un tipo de gráfico/análisis EDA y justificar su uso."*

### Respuesta modelo:

**Boxplot (Gráfico de Caja):** Permite identificar visualmente la distribución de los datos y detectar outliers. Muestra Q1, Q2 (mediana), Q3 y los valores extremos. Es especialmente útil antes de entrenar un modelo de ML para asegurarse de que los valores atípicos no distorsionen el modelo.

**Heatmap de Correlación:** Permite ver en un vistazo las relaciones entre todas las variables numéricas del dataset. Útil para selección de features: si dos variables tienen correlación muy alta (> 0.9), probablemente sean redundantes y se pueda eliminar una.

---

## Pregunta D — Elección del diseño de DW según criterios

**Consigna (parafraseada):** *"Decida qué diseño de DW utilizaría para proteger la integridad y minimizar el costo de mantenimiento. Justifique."*

### Respuesta modelo:

Se elegiría el **Esquema Copo de Nieve (Snowflake)**. Este esquema normaliza las dimensiones, lo que **reduce la redundancia de datos** y por ende minimiza inconsistencias que puedan afectar la integridad referencial. Al tener cada atributo en una única tabla, cualquier actualización se realiza en un solo lugar, reduciendo el costo de mantenimiento. La contrapartida es mayor cantidad de JOINs, pero si la prioridad es integridad y mantenibilidad por sobre performance de lectura, el Copo de Nieve es la elección correcta.

---

# ✅ CHECKLIST DE CONCEPTOS PARA EL PARCIAL

## Conceptos que SÍ o SÍ debes saber explicar:

- [ ] Diferencia entre Dato / Información / Conocimiento / Sabiduría con ejemplos
- [ ] Qué es un Data Pipeline y por qué los procesos deben estar desacoplados
- [ ] Diferencia entre datos Estructurados, Semi-estructurados y No estructurados
- [ ] KPI vs Métrica (con ejemplo)
- [ ] Las 4 características de un DW (Bill Inmon)
- [ ] Diferencia OLTP vs OLAP (con tabla comparativa)
- [ ] ETL vs ELT: cuándo usar cada uno y diferencia en manejo de errores
- [ ] Arquitectura Medallion: Bronce / Plata / Oro y qué tiene cada capa
- [ ] Diferencia entre Métrica y Dimensión con ejemplos concretos
- [ ] Esquema Estrella: estructura, ventajas y cuándo usarlo
- [ ] Esquema Copo de Nieve: diferencia con estrella, pros y contras
- [ ] Esquema Constelación: cuándo aparece (múltiples tablas de hechos)
- [ ] Qué es un Data Mart
- [ ] Las 6 métricas de calidad de datos (Completitud, Oportunidad, Validez, Integridad, Unicidad, Consistencia)
- [ ] Gestión reactiva vs proactiva de la calidad
- [ ] Tipos de datos problemáticos (No útiles, Sucios, No estructurados)
- [ ] Qué es el EDA y sus 4 objetivos
- [ ] Cómo tratar los valores nulos (opciones y criterios de decisión)
- [ ] Para qué sirve un Boxplot / Heatmap / Histograma
- [ ] Por qué NO se pide código Python pero sí la lógica de limpieza

---

# 💡 TIPS ADICIONALES DEL DOCENTE (notas de clase)

1. La característica más importante de un DW es la posibilidad de realizar **análisis a lo largo del tiempo**
2. En un mundo ideal, la empresa debería tener un único DW que unifique TODOS los datos
3. Las herramientas de BI deberían consumir datos **solo de capa Oro**
4. En OLTP las escrituras son por fila; en OLAP (análisis) son **columnares**
5. El esquema Estrella está pensado para hacer la **menor cantidad de JOINs posibles**
6. La dimensión Tiempo "de cajón" siempre va a estar presente en cualquier esquema DW
7. Los datos son de calidad cuando son aptos para entrenar un modelo **O** tomar decisiones
8. Establecer un rango tolerable de "pérdida de calidad" — llevarlo al extremo puede ser muy caro
9. Del EDA se extraen **hipótesis**, no conclusiones — deben contrastarse con datos duros
10. Color en visualización = información, no decoración. Evitar arco iris.

---

*Resumen elaborado a partir de las clases 1-4, notas personales, actividades y modelo de parcial — Ciencia de Datos UADE 2026*
