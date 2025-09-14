# Etapa 1. Construcción de modelos de analítica de textos

---

## Documentación del proceso de aprendizaje automático

[Modelo Canvas.pdf](https://github.com/MxrixLu/Proyecto1_BI_Analitica_Textos/blob/main/CanvasML%20v1.2.1.pdf)

---

- **Importante**: El notebook se encuentra como archivo en este repositorio con el nombre *Proyecto1BI.ipynb*
---
## Entendimiento y preparación de los datos

- **Referencia:** Sección 1 a 5 del notebook 



## Modelado y evaluación
- **Referencia:** Sección 5 a 9 del notebook

---

## Resultados

### a) Descripción de resultados y análisis de métricas  

**Resumen general del rendimiento**
- Se probaron varios modelos de clasificación (KNN, Naive Bayes, Random Forest, y un cuarto de Logistic Regression usando word embeddings).  
- **Mejor modelo final:** **Random Forest**, que superó al resto en precisión global y balance entre clases.  
- **Métricas globales (evaluación final):**
  - **Accuracy (exactitud):** **0.9602** (96.02%).
  - **F1-score macro:** **0.95**.
  - **F1-score ponderado:** **0.96**.

**Reporte por clase (ODS):**

| ODS | Precision | Recall | F1-score | Soporte |
|-----|-----------|--------|---------|--------|
| **1 (Fin de la pobreza)** | 0.92 | 0.93 | 0.93 | 152 |
| **3 (Salud y bienestar)** | 0.97 | 0.96 | 0.96 | 268 |
| **4 (Educación de calidad)** | 0.97 | 0.98 | 0.98 | 308 |

**Interpretación de las métricas (qué significan para la organización)**
- **Exactitud global 96%** significa que de cada 100 opiniones, alrededor de 96 son clasificadas correctamente en el ODS correspondiente.
- **ODS 4 (educación)** es la clase mejor clasificada (F1 = 0.98), mostrando que el modelo identifica casi perfectamente opiniones educativas.
- **ODS 3 (salud)** mantiene F1 = 0.96, con alta precisión (0.97), lo que minimiza falsos positivos (evita sobredimensionar el problema).
- **ODS 1 (pobreza)**, aunque con menor F1 (0.93), sigue mostrando un desempeño aceptable y garantiza que la mayoría de menciones relacionadas no se pierdan.

**Qué aportan estas métricas a los objetivos de negocio / misión de UNFPA**
- **Confianza en decisiones:** Con 96% de exactitud, el modelo permite usar los resultados en reportes oficiales y paneles de seguimiento, reduciendo el sesgo de clasificación manual.
- **Balance entre ODS:** El buen desempeño en las tres categorías (F1 > 0.9 en todas) asegura que ninguna problemática quede sistemáticamente subrepresentada.
- **Soporte a políticas públicas:** El modelo puede integrarse en flujos de monitoreo y ayudar a priorizar inversiones en salud, educación y reducción de pobreza basadas en datos reales de la ciudadanía.
- **Escalabilidad y sostenibilidad:** Random Forest es robusto frente a variaciones en datos, lo que asegura buen rendimiento incluso cuando se agreguen nuevas opiniones en el tiempo.

---

### b) Análisis de palabras identificadas, relación con ODS y estrategias recomendadas

**Top palabras identificadas (ejemplos extraídos del análisis):**  
`país`, `salud`, `pobreza`, `educación`, `escuela`, `atención`, `estudiante`, `nivel`, `año`, `sistema`

**Cómo relacionar esas palabras con los ODS 1, 3 y 4**
- **ODS 1 (Fin de la pobreza):** *pobreza, país, servicio, año* se vinculan con condiciones socioeconómicas, ayudas y necesidades básicas.
- **ODS 3 (Salud y bienestar):** *salud, atención, sistema, servicio* se asocian a acceso a sistemas de salud, calidad de atención y cobertura de servicios.
- **ODS 4 (Educación de calidad):** *educación, escuela, estudiante, nivel* reflejan preocupaciones sobre cobertura, infraestructura y brechas educativas.

**Estrategias que UNFPA debería plantear**
1. **Dashboard operativo con filtros por ODS, geografía y palabras clave**  
   Permite detectar tendencias y priorizar intervenciones según los temas más recurrentes en cada territorio.
2. **Alertas tempranas por incremento de menciones**  
   Detectar aumentos en palabras como “vacuna” o “escuela cerrada” para respuesta rápida.
3. **Mapeo temático y focalización de políticas**  
   Cruzar clasificaciones del modelo con datos socioeconómicos para orientar recursos de manera eficiente.
4. **Integración con procesos de participación ciudadana**  
   Agrupar opiniones clasificadas para talleres y priorización participativa.
5. **Reentrenamiento activo y validación humana**  
   Mejorar el modelo continuamente con datos nuevos y casos ambiguos revisados por expertos.
6. **Análisis de sentimiento y clustering temático**  
   Identificar el tono (positivo/negativo) y subtemas para una comprensión más profunda de las preocupaciones.
7. **KPIs para seguimiento de la Agenda 2030**  
   Transformar resultados del modelo en indicadores periódicos que midan avances percibidos por la ciudadanía.

**Justificación de utilidad para UNFPA**
- **Evidencia ciudadana a escala:** convierte grandes volúmenes de texto en métricas claras y procesables.  
- **Eficiencia en recursos:** reduce el tiempo y costo de revisión manual.  
- **Focalización precisa:** permite priorizar acciones donde realmente se necesitan.  
- **Rendición de cuentas:** demuestra a donantes y socios que las decisiones se basan en la voz ciudadana.  
- **Adaptabilidad:** reentrenamiento continuo garantiza que el sistema siga siendo relevante ante nuevos problemas sociales.

---

### c) Entregar los datos de prueba compartidos, en formato excel, con una columna adicional  
que contiene la etiqueta asignada por el modelo que seleccionaron.

[Datos_prueba_con_predicciones.xlsx](https://github.com/user-attachments/files/22258662/Datos_prueba_con_predicciones.xlsx)

---

### d) Generar un video de máximo 5 minutos explicando su proyecto y resultados

[Video explicación del proyecto](https://youtu.be/O58mavNQLIA)

## Trabajo en equipo

### Roles y las tareas realizadas por cada integrante del grupo
Roles definidos para los integrantes: 

* **Maria Lucia Benavides Domínguez** : Líder de proyecto y líder de analítica
* **Daniel Camilo Quimbay Velasquez** : Líder de negocio y líder de analítica
* **Yohan Felipe Gaitan** : Líder de datos y líder de analítica

Trabajo realizado por cada uno: 
* **Maria Lucia Benavides Domínguez**  
  - **Tareas principales:** Tokenización y vectorización de datos, implementación del algoritmo **Naive Bayes**, cálculo de métricas de desempeño, desarrollo del **modelo Canvas** y apoyo constante en conversaciones y coordinación del equipo.  
  - **Dedicación:** 4 horas.  
  - **Retos superados:** Probó tres variantes del algoritmo para comparar su rendimiento antes de decidir el enfoque final, realizando análisis detallado de métricas para elegir la mejor opción.  
  - **Herramientas utilizadas:** ChatGPT para explorar ideas de algoritmos, resolver dudas técnicas y generar gráficas de métricas.

* **Daniel Camilo Quimbay Velasquez**  
  - **Tareas principales:** Análisis de resultados y métricas de calidad, implementación del algoritmo **Random Forest**, desarrollo del **modelo Canvas** y participación activa en la comunicación y apoyo al equipo.  
  - **Dedicación:** 4 horas.  
  - **Retos superados:** Investigó de forma autónoma un algoritmo no explicado en clase, profundizando en su funcionamiento para asegurar su correcta aplicación.  
  - **Herramientas utilizadas:** ChatGPT para obtener ideas de algoritmos, aclarar conceptos técnicos y crear gráficas de métricas.

* **Yohan Felipe Gaitan**  
  - **Tareas principales:** Preparación y entendimiento de datos, tokenización, implementación de los algoritmos **KNN** y **Regresión Logística**, y elaboración de métricas de evaluación. Participó activamente en el soporte y diálogo con el equipo.  
  - **Dedicación:** 4 horas.  
  - **Retos superados:** Se enfrentó al desafío de trabajar con embeddings, investigando y comprendiendo su funcionamiento para aplicarlos correctamente en el modelo.  
  - **Herramientas utilizadas:** ChatGPT para generar ideas de algoritmos, aclarar dudas sobre técnicas avanzadas y producir gráficas de métricas.


### Distribución de los 100 puntos

La división de puntos es equitativa entre todos los integrantes con un 33.3333 puntos para cada uno. 
Consideramos que fuimos ordenados y eficientes al realizar el proyecto, intentaremos realizar las revisiones con un poco más de tiempo y compartir con todo el equipo nuestros avances de manera constante. 

