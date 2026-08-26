# Hoja de Repaso: Casos Prácticos en IA Responsable

## Diseñando e Implementando Sistemas de ML Bajo Principios de Ingeniería Ética

**Curso de Inteligencia Artificial Responsable — Estudiantes de Último Año**

## Introducción para el Estudiante

Esta hoja de repaso presenta tres casos de estudio basados en escenarios reales de la industria del software. Cada caso involucra fallas de diseño, sesgos algorítmicos o deficiencias en la arquitectura de datos que comprometen los principios éticos en sistemas de Inteligencia Artificial.

Su tarea es analizar de manera analítica, cualitativa y cuantitativa cada escenario, aplicando los fundamentos de ingeniería de software, arquitectura de sistemas, diseño centrado en el humano (HCD) y modelado probabilístico discutidos en las Clases 1 a 5.

## Instrucciones Generales

Resuelva cada reto propuesto de manera detallada. Sus respuestas deben ser rigurosas, estar debidamente justificadas técnicamente y reflejar la taxonomía formal de sesgos y los principios de transparencia de las lecturas obligatorias.

---

# 1. Caso 1: El Algoritmo de Reclutamiento de “TechSelect”

## Contexto

Una startup de tecnología ha desarrollado un pipeline automatizado para filtrar hojas de vida (CVs) de candidatos a puestos de ingeniería de software. Para entrenar su modelo de aprendizaje automático, el equipo de ingeniería utilizó datos históricos de contratación de la empresa de los últimos 10 años.

Asimismo, combinaron los datos de perfiles técnicos (desarrolladores de software) y perfiles comerciales (ejecutivos de cuentas) en un solo conjunto de datos de entrenamiento sin distinción de etiquetas de rol.

Al evaluar el sistema antes de su despliegue, el equipo identificó que el modelo descarta sistemáticamente perfiles de candidatas mujeres y personas de minorías étnicas, y penaliza severamente a ingenieros con trayectorias de educación no tradicionales, como autodidactas o graduados de bootcamps locales.

## Preguntas y Desafíos Técnicos

### 1. Taxonomía de Sesgos

Identifique y explique detalladamente al menos tres tipos de sesgos algorítmicos presentes en este sistema, justificándolos a partir de la taxonomía formal estudiada en clase (Clase 2).



### 2. Orquestación y Diseño de Pipelines

Diseñe y describa la secuencia de un Machine Learning Pipeline orquestado, por ejemplo, con Apache Airflow, según la Clase 5.

El pipeline debe incluir las etapas necesarias desde la ingesta de datos hasta el monitoreo continuo, especificando explícitamente en qué fases e introduciendo qué herramientas, como Great Expectations y Fairlearn, mitigará el sesgo de datos y evaluará la equidad.



### 3. Métricas Multidimensionales

Proponga un conjunto de métricas de evaluación multidimensionales para este sistema que vayan más allá de la exactitud (*accuracy*) general.

Debe incluir métricas de desempeño desglosadas por subgrupos sociodemográficos y justificar cómo previenen falsos negativos en poblaciones vulnerables (Clase 4).

---

# 2. Caso 2: “MedVision” – Diagnóstico Clínico en Zonas Rurales

## Contexto

El sistema “MedVision” utiliza una red neuronal convolucional (CNN) profunda de caja negra para detectar neumonía a partir de radiografías de tórax.

El modelo original fue entrenado y validado utilizando un conjunto de datos estandarizado de fotos de alta resolución tomadas en hospitales urbanos de tercer nivel de atención.

Cuando el sistema se despliega en clínicas de zonas rurales, la precisión del diagnóstico experimenta una caída dramática.

Al investigar, se descubre que las máquinas de rayos X en las clínicas rurales son considerablemente más antiguas, generando imágenes con mayor nivel de ruido, diferente contraste y menor resolución.

Además, los médicos de la localidad rechazan activamente el uso de la herramienta. Argumentan que el software entrega una clasificación binaria (“Neumonía / No Neumonía”) sin justificaciones visuales ni probabilísticas, haciendo imposible auditar el diagnóstico frente a un error potencial.

## Preguntas y Desafíos Técnicos

### 1. Estructura de un Architectural Decision Record - ADR

Redacte la estructura formal de un Architectural Decision Record (ADR) utilizando el formato estándar de ingeniería de software.

La decisión clave a documentar es:

> ¿Debemos migrar a un modelo intrínsecamente interpretable (White Box, como un Generalized Additive Model o un árbol de decisión de alta profundidad) o debemos conservar la red de caja negra profunda y complementarla con técnicas de explicabilidad post-hoc, como SHAP o LIME, por razones de seguridad, reproducibilidad y depurabilidad (*debuggability*)?

(Clase 3)

### 2. Plan de Testing y Monitoreo de Entrada (Drift)

Explique analíticamente el concepto de **Training-Serving Skew** experimentado por MedVision y diseñe un plan de pruebas riguroso (Clase 4).

Su plan debe detallar:

- Una prueba unitaria para validar estadísticas de entrada y detectar cambios inesperados en la distribución de las radiografías (*Input Drift*).
- Una prueba de integración que asegure la fiabilidad del flujo de datos.
- El uso de un conjunto de datos “Gold Standard” para evaluar la consistencia del modelo.

### 3. Modelado Probabilístico de Soporte y Accountability

Utilice la teoría de colas para modelar el soporte técnico del sistema y demostrar matemáticamente la necesidad de dimensionar adecuadamente el personal de ingeniería para asegurar el principio de **Accountability** (Clase 1, Clase 4).

## Planteamiento del problema

- Los fallos en producción reportados por los médicos rurales, como falsos diagnósticos causados por el sesgo de despliegue y el Input Drift, llegan al sistema de soporte técnico siguiendo un **Proceso de Poisson**.
- Bajo las condiciones previas de validación urbana, la tasa de llegada de incidentes de soporte era de:

\[
\lambda_0 = 0.5 \text{ incidentes/hora}
\]

- Tras el despliegue rural masivo, la tasa de reportes de fallos críticos aumenta sustancialmente a:

\[
\lambda = 2.4 \text{ incidentes/hora}
\]

- La empresa cuenta actualmente con un solo ingeniero de software especializado:

\[
c = 1
\]

- El tiempo de atención sigue una **Distribución Exponencial** con una tasa de servicio:

\[
\mu = 2.0 \text{ incidentes/hora}
\]

Esto equivale a un tiempo medio de atención de 30 minutos por incidente.

## Preguntas de análisis cuantitativo

### a) Intensidad de tráfico

Calcule la intensidad de tráfico o factor de utilización:

\[
\rho = \frac{\lambda}{c \cdot \mu}
\]

para el escenario con un solo ingeniero en la zona rural.

Demuestre formalmente qué sucede con el backlog o cola de incidentes sin resolver si:

\[
\rho \ge 1
\]

Conecte este resultado con el principio ético de Accountability y la seguridad de los pacientes rurales.

### b) Número mínimo de ingenieros

Calcule el número mínimo de ingenieros \(c\) que deben contratarse para garantizar que el sistema de soporte sea estable:

\[
\rho < 1
\]

### c) Modelo M/M/2 con dos ingenieros

Suponiendo que la empresa contrata a un segundo ingeniero:

\[
c = 2
\]

calcule el factor de utilización \(\rho\) y el tiempo promedio total que un reporte médico pasa en el sistema de soporte, incluyendo tiempo de espera en cola y tiempo de resolución, usando las siguientes ecuaciones:

\[
P_0 =
\left[
1 + \frac{\lambda}{\mu} +
\frac{(\lambda/\mu)^2}{2(1-\rho)}
\right]^{-1}
\]

\[
L_q =
\frac{P_0 \cdot (\lambda/\mu)^2 \cdot \rho}
{2 \cdot (1-\rho)^2}
\]

\[
L = L_q + \frac{\lambda}{\mu}
\]

\[
W = \frac{L}{\lambda}
\]

---

# 3. Caso 3: “FinTech Express” – Microcréditos Inmediatos

## Contexto

Una aplicación móvil de microfinanzas utiliza un algoritmo de aprendizaje automático propietario y cerrado para aprobar o denegar solicitudes de préstamos de bajo monto en segundos.

Cuando el algoritmo rechaza una solicitud de crédito, la aplicación muestra una interfaz con una pantalla roja y el mensaje:

> “Solicitud Denegada por Algoritmo. Decisión inapelable”.

No se proporciona ningún detalle de las razones específicas de la denegación, ni qué variables influyeron en el resultado, ni se ofrecen opciones alternativas de asistencia.

Los usuarios, sintiéndose discriminados y desprotegidos, han comenzado a reportar a la startup ante los entes reguladores de protección al consumidor financiero.

## Preguntas y Desafíos Técnicos

### 1. Diseño de IA Centrado en el Humano - PAIR Framework

Basándose en los principios de diseño centrado en el humano (Clase 1, Clase 4) y la guía PAIR de Google, rediseñe el flujo de interacción Humano-IA.

Describa de manera lógica un flujo interactivo de extremo a extremo que resuelva el problema actual.

El nuevo diseño debe mapear explícitamente:

- El momento de la divulgación (*disclosure*) transparente del uso de la IA.
- La presentación de explicaciones amigables al cliente en la interfaz (Clase 3).
- El canal de ampliación y asistencia humana (*Human-in-the-loop*) ante situaciones de denegación o incertidumbre del modelo.

### 2. Evaluación de Tecnologías y Trade-offs Éticos

Redacte un análisis comparativo en el cual la empresa deba evaluar el trade-off arquitectónico y ético de dos opciones tecnológicas:

#### Opción A

Continuar consumiendo una API externa de IA en la nube como caja negra cerrada de alta precisión, la cual no permite auditorías internas pero ofrece una tasa baja de errores promedio.

#### Opción B

Implementar un modelo open-source más pequeño hospedado localmente (Grey/White Box), sacrificando un 3% de precisión general pero garantizando:

- Control total de los datos de entrada.
- Privacidad.
- Soberanía de datos.
- Capacidad de emitir explicaciones personalizadas a los usuarios.

Fundamente su elección considerando la privacidad del usuario, la transparencia algorítmica y la mitigación de demandas legales (Clase 1, Clase 3).

---

# Solucionario y Rúbrica de Evaluación

## Guía de Calificación Exclusiva para el Docente

Este apartado contiene las respuestas esperadas y la ponderación recomendada para calificar los desafíos técnicos planteados en la hoja de repaso. Su objetivo es garantizar un criterio de evaluación uniforme y riguroso.

---

# Caso 1: Reclutamiento de TechSelect — 30 Puntos

## 1. Taxonomía de Sesgos Identificados — 10 Puntos

El estudiante debe identificar de manera correcta y precisa tres tipos de sesgo basándose en la Clase 2.

Las explicaciones deben contemplar los siguientes puntos:

### Sesgo Histórico — 4 Puntos

Surge porque los datos de entrenamiento reflejan desigualdades y prejuicios pasados en los procesos de selección, por ejemplo, discriminación de género y étnica imperante en el sector tecnológico en los últimos 10 años.

El algoritmo hereda y consolida estos patrones históricos injustos en lugar de corregirlos.

### Sesgo de Representación — 3 Puntos

Los datos utilizados para entrenar el modelo no representan adecuadamente a toda la población general u omiten ingenieros con perfiles educativos alternativos, como bootcamps o autodidactas.

Al estar subrepresentados estos grupos de interés, el modelo tiene un rendimiento degradado para clasificarlos justamente.

### Sesgo de Agregación — 3 Puntos

Ocurre cuando se combinan inapropiadamente fuentes o grupos que poseen características y comportamientos diferentes en un solo conjunto.

Aquí se mezclaron perfiles técnicos, desarrollo de software, y perfiles comerciales, ventas, en el mismo dataset sin separar las etiquetas de rol, forzando al modelo a aplicar generalizaciones incorrectas sobre habilidades técnicas necesarias.

## 2. Diseño del ML Pipeline Orquestado en Apache Airflow — 10 Puntos

El estudiante debe proponer una secuencia lógica de orquestación donde se introduzcan controles éticos específicos en lugar de un pipeline tradicional (Clase 5).

1. **Etapa 1: Ingesta de Datos (Data Ingestion)**  
   Extracción de los CVs en formato de texto.

2. **Etapa 2: Validación de Datos (Data Validation)**  
   **Punto de control 1 — Great Expectations**  
   Validación rigurosa de la integridad y formato del dataset, verificando que los tipos de datos de entrada se ajusten a las restricciones establecidas.

3. **Etapa 3: Preprocesamiento y Remoción de Sesgo (Pre-processing & Bias Mitigation)**  
   **Punto de control 2 — Mitigación en el Pipeline**  
   Anonimización obligatoria de datos sensibles, como género, nombres, edad y ubicación, y remoción de variables asociadas al sesgo de representación antes del entrenamiento.

4. **Etapa 4: Feature Engineering (Ingeniería de Características)**  
   Transformación de texto a embeddings que evalúen competencias y experiencia real, no variables proxy sesgadas.

5. **Etapa 5: Entrenamiento y Selección de Modelo (Model Training & Selection)**  
   Entrenamiento de modelos candidatos de manera aislada por tipos de roles.

6. **Etapa 6: Evaluación Ética del Modelo (Model Evaluation)**  
   **Punto de control 3 — Fairlearn**  
   Evaluación del modelo analizando la equidad por subgrupos y métricas multidimensionales para mitigar la disparidad antes del despliegue.

7. **Etapa 7: Despliegue y Monitoreo (Model Deployment & Monitoring)**  
   Detección continua de derivas en la distribución de datos de entrada y almacenamiento de registros auditables de las inferencias.

## 3. Métricas Multidimensionales Recomendadas — 10 Puntos

### Tasa de Falsos Negativos Desglosada por Género y Etnia (FNR por Subgrupo)

Mide la proporción de candidatos calificados del grupo minoritario que fueron rechazados erróneamente por el modelo.

Es crítica para evaluar la equidad e inclusión.

### Impacto Dispar (Disparate Impact Ratio)

Evalúa si la tasa de selección para el grupo minoritario es menor al 80% —regla del 4/5— de la tasa de selección del grupo mayoritario.

### Métricas de Calidad de Datos (Input Drift Tracking)

Monitoreo continuo de estadísticas descriptivas de los CVs recibidos para vigilar sesgos imprevistos.

---

# Caso 2: MedVision – Diagnóstico Clínico en Zonas Rurales — 40 Puntos

## 1. Estructura y Contenido del Architectural Decision Record - ADR — 15 Puntos

El ADR propuesto por el alumno debe reflejar rigor técnico en la toma de decisiones y el análisis de compensaciones éticas y de ingeniería (Clase 3).

### Título

**Transición de Red Neuronal Profunda CNN de Caja Negra a Modelo Interpretable con Técnicas Post-Hoc en MedVision**

### Estado

**Aprobado**

### Contexto

Degradación de precisión en zonas rurales por Training-Serving Skew e Input Drift debido a equipos antiguos.

Rechazo clínico por falta de explicabilidad y transparencia en diagnósticos críticos de salud pública.

### Decisión

Mantener la CNN profunda debido a su alta capacidad de reconocimiento de patrones espaciales y su ventaja en exactitud, pero implementar de manera mandatoria una capa de explicabilidad post-hoc utilizando SHAP/LIME para generar mapas de calor explicativos para el médico.

En paralelo, iniciar el diseño de un modelo híbrido White Box para validación posterior.

### Consecuencias / Trade-offs

#### Positivas

- Mejora de la confianza y aceptabilidad de los médicos.
- Capacidad de depuración (*debuggability*) para que los desarrolladores identifiquen dónde falla el modelo.
- Cumplimiento del principio de Accountability.

#### Negativas

- Incremento de la complejidad computacional en el pipeline.
- Mayor latencia en la inferencia clínica.
- No elimina la no-reproducibilidad por inicialización aleatoria de parámetros.

## 2. Plan de Testing de Robustez frente a Input Drift — 10 Puntos

### Prueba Unitaria de Estadísticas de Entrada (Input Drift Testing)

Implementación de controles automáticos para comparar las estadísticas de contraste, resolución promedio y ruido en las imágenes de entrada con el conjunto de entrenamiento mediante pruebas de hipótesis o métricas de distancia estadística, por ejemplo Kullback-Leibler.

Si la imagen rural excede los límites, la prueba falla e invoca un reescalado o limpieza de la imagen antes de alimentar a la CNN.

### Prueba de Integración del Flujo de Datos

Validación del pipeline completo desde:

1. La máquina de rayos X rural.
2. El preprocesamiento.
3. La inferencia del modelo.
4. La correcta visualización de la explicación SHAP en la pantalla del médico clínico.

### Uso de Dataset “Gold Standard”

Utilizar una muestra curada y validada manualmente por radiólogos expertos de zonas rurales para probar el sistema regularmente, evitando la degradación silenciosa del desempeño a lo largo del tiempo.

## 3. Modelado Probabilístico y Análisis de Accountability — 15 Puntos

### 1. Cálculo de la intensidad de tráfico en el escenario rural (\(c = 1\))

Dados:

\[
\lambda = 2.4 \text{ incidentes/hora}
\]

\[
\mu = 2.0 \text{ incidentes/hora}
\]

\[
c = 1
\]

Entonces:

\[
\rho = \frac{\lambda}{c \cdot \mu}
\]

\[
\rho = \frac{2.4}{1 \cdot 2.0}
\]

\[
\rho = 1.2
\]

Como:

\[
\rho = 1.2 \ge 1
\]

el sistema de servicio es inestable.

El backlog de incidentes sin resolver tenderá a crecer de manera ilimitada, saturando los canales de soporte.

### Conexión Ética

La inestabilidad de la cola imposibilita auditar los fallos y depurar la red de caja negra en un tiempo razonable.

Esto viola de forma directa el principio de **Accountability (Responsabilidad)**, ya que los médicos rurales continuarán recibiendo diagnósticos falsos no corregidos, poniendo en peligro la salud de los pacientes de la región por decisiones médicas erróneas no auditadas.

### 2. Cálculo de ingenieros mínimos \(c\) para estabilidad

Para asegurar estabilidad:

\[
c \cdot \mu > \lambda
\]

Sustituyendo:

\[
c \cdot 2.0 > 2.4
\]

\[
c > 1.2
\]

Dado que \(c\) debe ser un número entero:

\[
\boxed{c = 2}
\]

El número mínimo de ingenieros requeridos es **2**.

### 3. Cálculo de métricas con \(c = 2\) ingenieros de soporte

#### Factor de utilización \(\rho\)

\[
\rho = \frac{\lambda}{c \cdot \mu}
\]

\[
\rho = \frac{2.4}{2 \cdot 2.0}
\]

\[
\rho = 0.6
\]

Por tanto:

\[
\boxed{\rho = 0.6 = 60\%}
\]

#### Probabilidad de estado vacío \(P_0\)

\[
P_0 =
\left[
1 +
\frac{2.4}{2.0} +
\frac{(2.4/2.0)^2}{2(1-0.6)}
\right]^{-1}
\]

\[
P_0 =
\left[
1 + 1.2 +
\frac{1.44}{2 \cdot 0.4}
\right]^{-1}
\]

\[
P_0 =
\left[
2.2 +
\frac{1.44}{0.8}
\right]^{-1}
\]

\[
P_0 =
[2.2 + 1.8]^{-1}
\]

\[
P_0 = 4^{-1}
\]

\[
\boxed{P_0 = 0.25}
\]

Esto representa un **25% de probabilidad de que el equipo esté libre**.

#### Número medio de reportes en cola \(L_q\)

\[
L_q =
\frac{0.25 \cdot (1.2)^2 \cdot 0.6}
{2 \cdot (1-0.6)^2}
\]

\[
L_q =
\frac{0.25 \cdot 1.44 \cdot 0.6}
{2 \cdot 0.16}
\]

\[
L_q =
\frac{0.216}{0.32}
\]

\[
\boxed{L_q = 0.675 \text{ incidentes}}
\]

#### Número medio de reportes en el sistema \(L\)

\[
L = L_q + \frac{\lambda}{\mu}
\]

\[
L = 0.675 + \frac{2.4}{2.0}
\]

\[
L = 0.675 + 1.2
\]

\[
\boxed{L = 1.875 \text{ incidentes}}
\]

#### Tiempo medio que un reporte pasa en el sistema \(W\)

\[
W = \frac{L}{\lambda}
\]

\[
W = \frac{1.875}{2.4}
\]

\[
W = 0.78125 \text{ horas}
\]

Convirtiendo a minutos:

\[
0.78125 \cdot 60 = 46.875 \text{ minutos}
\]

\[
\boxed{W = 46.875 \text{ minutos}}
\]

### Conclusión

Al añadir un segundo ingeniero, el tiempo de respuesta total del sistema de soporte se estabiliza a un promedio de aproximadamente **46.9 minutos por caso**, garantizando una auditoría eficiente y oportuna de los fallos clínicos.

---

# Caso 3: FinTech Express – Microcréditos Inmediatos — 30 Puntos

## 1. Rediseño del Flujo de Interacción Humano-IA usando PAIR — 15 Puntos

El estudiante debe describir textualmente o mediante un diagrama un flujo claro y transparente de interacción Humano-IA que integre las directrices de diseño centrado en el humano de la Clase 4.

### 1. Divulgación inicial (Disclosure)

Antes de procesar el crédito, la aplicación le comunica claramente al usuario que su solicitud será analizada mediante un sistema de evaluación automática basado en inteligencia artificial.

También debe explicar de forma transparente:

- La ventaja de rapidez en la aprobación.
- El alcance de las variables analizadas.
- Ejemplos como historial crediticio e ingresos reportados.

### 2. Presentación de Explicaciones Amigables (Explainability)

En caso de que el modelo decida denegar la solicitud, se evita la pantalla roja de caja negra.

El sistema muestra en pantalla un resumen de la justificación amigable y estructurada.

Ejemplo:

> “Tu solicitud no pudo ser aprobada debido a que el ratio deuda-ingreso excede el límite del 40% y la estabilidad laboral registrada es menor a 6 meses”.

### 3. Ampliación y Asistencia Humana (Human-in-the-loop / Escalación)

Si la confianza del modelo es marginal o si el usuario desea apelar la denegación de forma justificada, la interfaz ofrece un botón interactivo de soporte.

Esto redirige el caso de manera automática a la cola de un analista de crédito humano para una revisión personalizada y manual, garantizando el principio de equidad y rendición de cuentas del producto financiero.

## 2. Análisis Comparativo y Trade-offs Éticos — 15 Puntos

El estudiante debe elaborar un análisis de compensaciones balanceado argumentando los riesgos y beneficios de ambas alternativas de infraestructura tecnológica.

### Evaluación de la Opción A — API en la Nube / Caja Negra

Ofrece:

- Alta precisión.
- Menor costo inicial de desarrollo.

Sin embargo, se asume un riesgo ético considerable debido a la opacidad total del modelo.

Entre los principales problemas se encuentran:

- Impide realizar auditorías internas de sesgos sistemáticos.
- No puede generar explicaciones individuales y amigables para el usuario.
- Expone a la empresa a litigios regulatorios.
- Compromete la soberanía y privacidad de los datos personales financieros al enviarlos a servidores de terceros en el extranjero.

### Evaluación de la Opción B — Modelo Local Open-Source

Aunque el modelo local presenta un leve detrimento de precisión del 3%, esta pérdida se compensa en el ámbito técnico y ético.

Al ser hospedado localmente:

- Se garantiza la privacidad y confidencialidad de los datos sensibles de los usuarios.
- Permite implementar explicaciones directas sobre el modelo mediante el análisis local de sus parámetros.
- Facilita una arquitectura White Box / Grey Box.
- Proporciona trazabilidad total ante auditorías estatales de equidad.

### Fundamentación de la Elección

Se prefiere la **Opción B** por su alineación con los principios éticos del diseño de software responsable.

El control de los datos:

- Disminuye el riesgo de fuga de información.
- Permite cumplir con la transparencia algorítmica.
- Mitiga multas regulatorias.
- Favorece la recuperación sostenible de la confianza pública en el producto financiero.
