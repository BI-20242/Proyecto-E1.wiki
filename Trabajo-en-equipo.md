## Sección 6: Trabajo en equipo

### Roles y tareas realizadas por cada integrante del grupo

| **Integrante**        | **Rol desempeñado**            | **Tareas realizadas**                                                                                                                                                     | **Horas dedicadas** |
|-----------------------|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|
| Sergio Gonzalez           | Líder de proyecto              | Gestión de reuniones, definición de fechas, pre-entregables, asignación de tareas equitativas, revisión de entregas y subida del proyecto final al repositorio de GitHub. | 5 horas            |
| Sergio Ramírez     | Líder de negocio               | Alineación del proyecto con los ODS 3, 4, y 5, supervisión de que el modelo cumpla con los objetivos planteados, redacción de la justificación de negocio. Algoritmo CART              | 20 horas            |
| Luis Castelblanco    | Líder de datos                 | Gestión y limpieza de los datos recopilados, integración de los datos en el modelo, creación del repositorio de datos en Git. Algoritmo KNN                                             | 20 horas            |
| Sergio Gonzalez           | Líder de analítica             | Desarrollo y validación del modelo analítico, pruebas con distintos algoritmos para encontrar el más adecuado, asegurando que el modelo cumpla con los estándares. Algoritmo Random Forest        | 15 horas            |

Aunque se definieron roles para cada integrante del equipo, cabe aclarar que cada uno desarrolló un algoritmo, encargándose de la implementación del mismo e interpretación de resultados obtenidos.

### Algoritmo trabajado
El equipo trabajó en el desarrollo de un modelo de **Clasificación de Texto Supervisada**. Se probaron varios algoritmos como **KNN**, **CART** y **Random Forest**. Después de realizar pruebas comparativas, se decidió usar **Random Forest** debido a su mayor precisión en la clasificación de opiniones ciudadanas relacionadas con los ODS 3, 4 y 5.

### Retos enfrentados
1. **Calidad de los datos**: Algunos de los datos de opiniones ciudadanas eran ruidosos o incompletos, lo que dificultó el proceso de limpieza y preprocesamiento.
   - **Solución planteada**: Se implementaron técnicas de preprocesamiento, como la eliminación de stopwords y la corrección de ortografía. También se descartaron datos irrelevantes para el análisis.
   
2. **Selección del mejor modelo**: Encontrar el algoritmo más adecuado fue un reto, ya que algunos modelos presentaban un bajo desempeño en ciertas categorías.
   - **Solución planteada**: Se probaron múltiples modelos, y se realizaron ajustes en los hiperparámetros de cada uno para mejorar su precisión. Finalmente, se eligió Random Forest por su rendimiento.

3. **Coordinación del equipo**: Dada la complejidad del proyecto y los diferentes roles, fue un desafío mantener una coordinación efectiva entre todos los miembros.
   - **Solución planteada**: Se organizaron reuniones semanales de seguimiento para revisar avances y ajustar tareas según las necesidades del proyecto.

### Distribución de puntos (sobre 100)

| **Integrante**        | **Puntos asignados** | **Justificación**                                                                                                              |
|-----------------------|----------------------|--------------------------------------------------------------------------------------------------------------------------------|
| Sergio Gonzalez           | 34 puntos            | Lideró eficientemente la gestión del proyecto, coordinando todas las entregas a tiempo.                                         |
| Sergio Ramírez       | 33 puntos            | Aseguró que el modelo estuviera alineado con los ODS y trabajó en la justificación de negocio.                                   |
| Luis Castelblanco       | 33 puntos            | Fue fundamental en la gestión y preparación de los datos, lo cual fue clave para el éxito del proyecto.                          |


### Reflexión y puntos a mejorar

- **Coordinación y comunicación**: Si bien las reuniones fueron productivas, en ocasiones se presentaron demoras debido a la falta de comunicación rápida. Para la próxima etapa, se planea utilizar herramientas de gestión de proyectos para mejorar la coordinación.

- **Pruebas tempranas**: Los problemas con el algoritmo fueron identificados tarde en el proyecto. En futuras iteraciones, se realizarán pruebas más tempranas para evitar contratiempos en la selección del modelo adecuado.

