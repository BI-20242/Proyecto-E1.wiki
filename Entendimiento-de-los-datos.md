### Entendimiento de los Datos

#### 1. **Perfilamiento de datos**

El dataset utilizado contiene opiniones ciudadanas relacionadas con los Objetivos de Desarrollo Sostenible (ODS), específicamente los ODS 3 (Salud y Bienestar), ODS 4 (Educación de Calidad) y ODS 5 (Igualdad de Género). La estructura del dataset es la siguiente:

Número de registros: 4049
Número de columnas: 2, que corresponden a:
Textos_espanol: Contiene las opiniones ciudadanas en español.
sdg: Representa el ODS al que está asociada cada opinión. Los valores posibles son:
3: Salud y Bienestar
4: Educación de Calidad
5: Igualdad de Género

Distribución de las opiniones por ODS

El dataset está distribuido de la siguiente manera en cuanto a la clasificación de las opiniones:

- ODS 5 (Igualdad de Género): 1451 opiniones (35.85%)
- ODS 4 (Educación de Calidad): 1354 opiniones (33.43%)
- ODS 3 (Salud y Bienestar): 1244 opiniones (30.72%)

Esta distribución muestra que la mayoría de las opiniones están relacionadas con la Igualdad de género, seguidas por la educación de calidad y luego por la salud y bienestar.
Longitud de los Textos

Se realizó un análisis de la longitud de los textos contenidos en la columna Textos_espanol. Los resultados estadísticos de las longitudes son:

- Número de textos: 4049 opiniones
- Longitud promedio de los textos: 699.63 caracteres
- Desviación estándar: 228.99 caracteres
- Mínimo: 294 caracteres
- Mediana (50%): 657 caracteres
- Máximo: 1513 caracteres

Este análisis revela que las opiniones tienen una longitud media que oscila alrededor de los 700 caracteres, con la mayoría de los textos distribuidos entre 531 y 827 caracteres. No se observaron outliers significativos en las longitudes de los textos.

Frecuencia de palabras y bigramas

Se realizó un análisis de la frecuencia de palabras y bigramas (pares de palabras consecutivas) en los textos:

- Palabras más comunes: "Mujeres" con 3028 menciones, "salud" con 1639 menciones, y "género" con 1523 menciones.
- Bigramas más comunes: "igualdad género" con 332 menciones, "atención primaria" con 307 menciones, y "salud mental" con 298 menciones.

Estos resultados reflejan que los temas más discutidos por los ciudadanos están relacionados con la igualdad de género, la atención primaria y la salud mental, lo que coincide con los ODS 5 y 3 respectivamente.


#### **2. Calidad de los datos**

La calidad de los datos es un aspecto crítico para asegurar la validez y confiabilidad de los resultados obtenidos. En este análisis se evaluaron diferentes aspectos de la calidad de los datos, como la completitud, unicidad, consistencia y validez de las observaciones.

#### Completitud

    Valores nulos: No se encontraron valores nulos en ninguna de las columnas (Textos_espanol y sdg). Esto asegura que el dataset está completo, es decir, no hay registros faltantes ni en las opiniones ni en la clasificación de los ODS.

#### Unicidad

Registros duplicados: Se verificó si había registros duplicados en el dataset. La búsqueda reveló que no existen registros duplicados. Esto garantiza que cada opinión es única y no existen entradas repetidas en los datos.

#### Consistencia

Se evaluaron los tipos de datos en cada columna y su coherencia con lo esperado:

- Textos_espanol: Tipo de dato object, que es apropiado para los textos de las opiniones ciudadanas.
- sdg: Tipo de dato int64, lo que es consistente con la representación numérica de los Objetivos de Desarrollo Sostenible.

La consistencia en los tipos de datos asegura que no se producirán errores al aplicar transformaciones y análisis posteriores.

#### Validez

Los valores de la columna sdg son válidos, ya que se encuentran dentro del conjunto esperado de posibles valores: 3 (Salud y Bienestar), 4 (Educación de Calidad), y 5 (Igualdad de Género). No se encontraron valores fuera de este rango, lo que indica que la clasificación de las opiniones es válida.


El análisis de perfilamiento y calidad de los datos muestra que el dataset utilizado es adecuado para el análisis posterior. No existen problemas de completitud ni duplicación, y la estructura de los datos es consistente y válida. La distribución de las opiniones por ODS refleja que la igualdad de género es el tema más discutido, seguido por la educación y la salud. Este entendimiento inicial proporciona una base sólida para la construcción de modelos analíticos que clasifiquen las opiniones de manera efectiva y apoyen la toma de decisiones basadas en datos.