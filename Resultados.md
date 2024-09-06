
### **Análisis de los resultados obtenidos**

El objetivo principal del proyecto es automatizar la clasificación de opiniones ciudadanas en tres categorías basadas en los **Objetivos de Desarrollo Sostenible (ODS)**: 
- **ODS 3**: Salud y Bienestar.
- **ODS 4**: Educación de Calidad.
- **ODS 5**: Igualdad de Género.

Al clasificar automáticamente estas opiniones, se espera que la organización pueda entender mejor los problemas prioritarios de la población y tomar decisiones más informadas y rápidas. 

#### **2. Exploración de Datos**
Los datos consisten en 4049 opiniones clasificadas en los tres ODS mencionados:
- **ODS 5 (Igualdad de Género)**: 1451 opiniones (35.8%).
- **ODS 4 (Educación de Calidad)**: 1354 opiniones (33.4%).
- **ODS 3 (Salud y Bienestar)**: 1244 opiniones (30.7%).

Los textos tienen una longitud media de 699 caracteres con una desviación estándar de 228 caracteres. Esto sugiere que la mayoría de las opiniones están dentro de un rango razonablemente compacto en términos de longitud, lo que puede influir en el rendimiento de los modelos de clasificación.

#### **3. Preprocesamiento de Datos**
El preprocesamiento de los textos incluye las siguientes etapas:
- **Tokenización y eliminación de palabras vacías**: Esto es crucial para eliminar ruido en los datos y enfocarse en las palabras clave que aportan valor.

Este preprocesamiento permite al modelo trabajar con representaciones más limpias y homogéneas, lo que es fundamental para mejorar la precisión de la clasificación.

#### **4. Modelos Utilizados y su Comparación**

##### **Random Forest**
- **Precisión general**: 97%
- **F1-Score promedio**: 0.97
- **Precisión por clase**:
   - ODS 3: Precisión 0.98, Recall 0.98, F1-Score 0.98.
   - ODS 4: Precisión 0.96, Recall 0.97, F1-Score 0.97.
   - ODS 5: Precisión 0.98, Recall 0.96, F1-Score 0.97.
   
El modelo de **Random Forest** es el más robusto de los tres, alcanzando una precisión general del 97%. Este alto rendimiento es resultado de la capacidad del modelo para manejar grandes cantidades de características (palabras) y combinaciones de decisiones. 

**Impacto en el negocio**: La alta precisión y el excelente equilibrio entre precisión y recall aseguran que casi todas las opiniones ciudadanas se clasifiquen correctamente. Esto implica que la organización puede confiar en el modelo para tomar decisiones informadas sin requerir demasiada intervención humana, lo que optimiza los recursos y reduce tiempos de procesamiento.

##### **K-Nearest Neighbors (KNN)**
- **Precisión general**: 94%
- **F1-Score promedio**: 0.94
- **Precisión por clase**:
   - ODS 3: Precisión 0.93, Recall 0.93, F1-Score 0.93.
   - ODS 4: Precisión 0.94, Recall 0.95, F1-Score 0.95.
   - ODS 5: Precisión 0.94, Recall 0.93, F1-Score 0.94.

El modelo **KNN** con 3 vecinos tiene un buen desempeño, aunque ligeramente inferior al de Random Forest. Este modelo es fácil de implementar y ajusta las predicciones basándose en los textos más cercanos en términos de características (usando la representación TF-IDF).

**Impacto en el negocio**: Si bien este modelo es más simple, su precisión es ligeramente inferior. Esto puede ser útil en entornos donde se requiere una implementación rápida, pero no es tan efectivo para garantizar la precisión en la clasificación de grandes volúmenes de datos.

##### **Árbol de Decisión (CART)**
- **Precisión general**: 92%
- **F1-Score promedio**: 0.92
- **Precisión por clase**:
   - ODS 3: Precisión 0.89, Recall 0.91, F1-Score 0.90.
   - ODS 4: Precisión 0.94, Recall 0.91, F1-Score 0.92.
   - ODS 5: Precisión 0.94, Recall 0.95, F1-Score 0.95.

El modelo **CART** tiene la menor precisión de los tres, aunque sigue siendo útil. Los árboles de decisión son fáciles de interpretar y pueden ser beneficiosos cuando se requiere mayor transparencia en las predicciones.

**Impacto en el negocio**: Este modelo es más interpretativo, lo que lo hace útil para auditorías o explicaciones a usuarios no técnicos. Sin embargo, debido a su precisión relativamente baja, puede no ser la mejor opción para tareas donde se prioriza la exactitud.

#### **5. Análisis de Matriz de Confusión**
La matriz de confusión de los tres modelos muestra que los errores de clasificación son bajos, pero están presentes:
- **ODS 5** presenta la mayor confusión, con un 3.08% de opiniones clasificadas erróneamente como ODS 4 en el modelo de Random Forest. 
- **ODS 4** tiene un 1.87% de confusión hacia ODS 5.
- **ODS 3** es la clase con menos errores de clasificación.

Aunque los errores son bajos, es importante tener en cuenta que la mayor confusión ocurre entre ODS 4 y ODS 5, lo que podría indicar que los textos relacionados con estos dos objetivos tienen palabras clave o temas en común. Esto podría requerir ajustes adicionales en el preprocesamiento o el uso de modelos más complejos para reducir la confusión entre estas clases.


Para este proyecto, el **F1-Score** es la métrica más relevante porque asegura un equilibrio entre la precisión (evitar falsas clasificaciones) y el recall (identificar correctamente las opiniones críticas).

#### **6. Contribución a los Objetivos del Negocio**
Los modelos entrenados permiten a la organización clasificar automáticamente las opiniones ciudadanas con una precisión superior al 90% en todos los casos. Esto tiene varias implicaciones directas para el negocio:
1. **Optimización de recursos**: La clasificación automática reduce significativamente el tiempo y los recursos humanos necesarios para procesar grandes volúmenes de texto.
2. **Toma de decisiones más rápida**: Al identificar automáticamente los temas críticos relacionados con los ODS, la organización puede priorizar las áreas de intervención (salud, educación, igualdad de género) y tomar decisiones más informadas.
3. **Adaptabilidad**: El modelo de Random Forest, en particular, se puede reentrenar fácilmente con nuevos datos, lo que asegura que las decisiones sigan siendo precisas a lo largo del tiempo.


El uso de modelos de aprendizaje automático, en particular Random Forest, permite a la organización clasificar opiniones con una alta precisión, lo que facilita el logro de los objetivos de negocio relacionados con los ODS 3, 4 y 5. Los resultados obtenidos garantizan que las intervenciones se basen en datos precisos, lo que mejora la eficiencia y efectividad de las acciones tomadas.