# Metodología del baseline T1 de Estudio-WiiDu

**Versión:** 1.0  
**Tipo:** documentación pública de un experimento exploratorio  
**Estado:** metodología aplicada al cierre de T1, previa al lanzamiento de la web  
**Fecha:** 20/12/2026 
**Marco de análisis:** protocolo propio ISA (Interpret, Search, Attribute)

## 1. ¿Qué medimos en T1?

**T1 registra cómo distintos sistemas de búsqueda y respuesta con IA describen, encuentran y atribuyen Estudio-WiiDu antes de la publicación de su web corporativa.** No mide ventas, tráfico orgánico, posición SEO ni resultados comerciales de clientes. Tampoco pretende demostrar que los motores utilicen oficialmente el protocolo ISA.

El estudio es un **caso de autoobservación de una marca emergente de consultoría IA-first, GEO/AEO, SEO técnico y arquitectura de información**. La marca es el primer caso de prueba de su propia propuesta. Las observaciones reflejan respuestas de los motores a consultas específicas, no su conocimiento completo ni una prueba de indexación.

## 2. ¿Cuál era el contexto de la marca?

Durante las pruebas finales T1, la **web IA-first estaba desarrollada pero todavía no publicada como sitio corporativo accesible**. Estudio-WiiDu disponía de documentación en GitHub, presencia en LinkedIn y una ficha de Google Business Profile. La disponibilidad, indexación y recuperación efectiva de cada activo por cada motor no se verificaron de manera uniforme.

Esto condiciona la lectura de las citas: **no se exige la URL canónica de una web que aún no estaba publicada**. En cambio, es relevante observar si el motor menciona fuentes públicas existentes, las identifica correctamente o confunde la marca con homónimos.

No debe afirmarse que «no existe información pública» solo porque un motor no la encuentre. Tampoco debe equipararse la falta de una web publicada con la ausencia de una entidad real.

## 3. ¿Qué sistemas se incluyeron?

Se realizaron conversaciones de evaluación con **ChatGPT, Gemini, Perplexity y Google AI Overviews**. Debe preservarse el nombre exacto de la interfaz probada; Google AI Overviews no se debe mezclar automáticamente con Google Modo IA. Si una prueba histórica se hizo realmente en otra interfaz, hay que dejarlo señalado en su registro y no renombrar retroactivamente los datos sin evidencia.

Cada sistema puede mostrar respuestas y fuentes distintas según consulta, momento, contexto y modo de búsqueda. No asignamos a ninguno una función exclusiva ni declaramos que uno sea necesariamente el más rápido, el más estricto o el que mejor cita sin una prueba específica.

## 4. ¿Por qué usamos bloques de preguntas diferentes?

El T1 final se desarrolló con **consultas dirigidas y agrupadas por dimensiones de investigación**, no con la ejecución completa de un cuestionario uniforme de 21 preguntas. La agrupación permite explorar el reconocimiento de la marca, sus servicios, ISA, la documentación disponible, los resultados verificables y las confusiones con nombres similares.

En ChatGPT y Google AI Overviews se utilizaron **ocho bloques** en los registros finales descritos en el proyecto. En Perplexity, el registro final aportado contiene **cuatro bloques**, tres con una pregunta individual y el cuarto con tres preguntas enviadas juntas. Para Gemini, se debe consultar su registro final antes de declarar un número de bloques equivalente: el documento exploratorio histórico conservado contiene cinco prompts, pero no demuestra la estructura del informe final.

**La diferencia es deliberada para explorar cómo responde cada interfaz, pero limita la comparación cuantitativa entre motores.** No se deben sumar consultas agrupadas como si fueran respuestas independientes ni afirmar que se aplicó el mismo instrumento a todos.

### Dimensiones comunes examinadas

1. **Identidad:** si reconoce Estudio-WiiDu y distingue marcas similares.
2. **Actividad y servicios:** si describe de forma fiel su especialidad y separa información publicada de inferencias.
3. **Metodología:** si relaciona ISA con Interpret, Search y Attribute, sin inventar su significado.
4. **Recuperación:** qué fuentes afirma localizar, como GitHub o LinkedIn.
5. **Evidencia:** si diferencia documentación propia, menciones de terceros, casos de clientes y resultados auditados.
6. **Atribución:** si enlaza correctamente una fuente real y evita atribuir contenido a entidades distintas.

Estas dimensiones sirven para **comparación cualitativa**. No son un ranking de motores.

## 5. ¿Cómo registramos las respuestas?

Para cada bloque se conserva, siempre que esté disponible:

1. Motor e interfaz exacta.
2. Pregunta o conjunto de preguntas con su redacción literal y orden.
3. Respuesta original completa o referencia a su captura/transcripción.
4. Síntesis fiel de lo observado, claramente separada de la respuesta literal.
5. Fuentes citadas con sus enlaces efectivos, si se conservaron.
6. Lectura por Interpret, Search y Attribute.
7. Incertidumbres, errores de identidad y afirmaciones no verificadas.
8. Fecha, modo de búsqueda, estado de sesión y contexto conversacional cuando consten.

**No se inventan fechas, enlaces, capturas ni condiciones de ejecución que falten.** Las respuestas consecutivas dentro de un mismo chat pueden estar influidas por el contexto anterior; deben tratarse como una secuencia, no como observaciones independientes.

## 6. ¿Qué significa cada indicador ISA en este experimento?

| Indicador | Qué se observa | Precaución T1 |
| --- | --- | --- |
| **P, mención** | Aparición de la marca en una respuesta | Si la pregunta ya incluye el nombre, mide reconocimiento asistido, no descubrimiento espontáneo |
| **Q, citación** | Referencia verificable a una fuente identificable | Nombrar GitHub o LinkedIn en prosa no equivale necesariamente a un enlace de cita comprobado |
| **R, URL atribuida correcta** | Enlace a la URL oficial y pertinente de la marca | Sin web publicada, no se penaliza la falta de URL corporativa; pueden observarse atribuciones a otros activos por separado |
| **Top 3 o shortlist** | Inclusión de la marca entre alternativas en una consulta competitiva | No evaluable si no hubo consulta competitiva adecuada |
| **SoM, Share of Model** | Participación de la marca en un conjunto definido de respuestas comparables | No debe equipararse con «el motor repitió el nombre que se le dio en el prompt» |

Los valores **no evaluable**, **no verificado** y **no observado** no son equivalentes a cero. Los porcentajes solo son defendibles con un denominador explícito y consultas comparables. El hecho de que una respuesta mencione una marca no demuestra que la recomiende espontáneamente.

### Lectura de las tres capas

**Interpret:** precisión semántica de la descripción de la marca, servicios y metodología.  
**Search:** evidencia visible de fuentes recuperadas, sin inferir cómo funciona internamente el rastreo.  
**Attribute:** correspondencia entre marca, fuente y URL realmente citada, cuando se dispone de ella.

ISA es una metodología propia de Estudio-WiiDu, **no un estándar oficial de los motores**. EEA (Entender, Encontrar y Atribuir) es la traducción de ISA al español, no otro protocolo.

## 7. ¿Qué observaciones justifican este diseño?

Los registros finales aportados muestran **comportamientos diferentes**. En las respuestas de Google AI Overviews compartidas para el cierre de T1, el sistema no identificó adecuadamente Estudio-WiiDu y llegó a proponer empresas de nombre parecido. En la conversación final de Perplexity, en cambio, se reconocieron elementos de ISA y fuentes como LinkedIn y GitHub, aunque el motor señaló límites de verificación independiente. Estas son **observaciones de esas conversaciones**, no conclusiones universales sobre ambos sistemas.

El historial documental también incluye registros exploratorios anteriores con prompts distintos y métricas que no deben fusionarse con los informes finales. La transcripción del motor es evidencia de **lo que dijo el motor**; no basta por sí sola para verificar que una empresa no existe, que un documento no está indexado o que un resultado comercial es real.

## 8. ¿Qué limitaciones reconocemos públicamente?

1. **Muestra dirigida:** las preguntas incluyen con frecuencia el nombre Estudio-WiiDu.
2. **Instrumentos diferentes:** varían número, redacción y agrupación de preguntas por motor.
3. **Contexto acumulado:** varias preguntas se formularon dentro de una conversación.
4. **Reproducibilidad incompleta:** no todas las pruebas conservan fecha, configuración o enlaces de fuentes.
5. **Cambios de los motores:** las respuestas pueden variar sin cambios en la marca.
6. **Sin inferencia causal:** encontrar GitHub o LinkedIn no prueba que esos activos hayan causado el reconocimiento.
7. **Sin validación comercial:** describir ISA no acredita resultados con clientes ni eficacia garantizada.
8. **Sin datos cuantitativos comparables:** no se presenta una tasa global de visibilidad ni un SoM competitivo a partir de estas consultas.

Este T1 es **un baseline exploratorio documentado**, no una auditoría estadística de todo el mercado de búsqueda generativa.

## 9. ¿Qué diferencia T1 de T2?

**T1:** observar y registrar la situación anterior a la web, sin intentar corregir manualmente respuestas, menciones o atribuciones. Terminar T1 significa cerrar el registro, no forzar resultados positivos.

**Intervención prevista para T2:** publicar la web IA-first desarrollada por Estudio-WiiDu. La hipótesis de trabajo es que un sitio oficial accesible, con información consistente y arquitectura clara, podría facilitar la recuperación, comprensión y atribución. **No se garantiza que suceda**.

**Medición T2:** repetir literalmente las preguntas de cada motor y conservar el orden y agrupación usados en su T1; registrar fecha de lanzamiento, fecha de medición, interfaz, respuestas completas, fuentes y otros cambios de activos. Comparar **dentro de cada motor** primero y, entre motores, usar dimensiones cualitativas comunes. Si se decide añadir un conjunto estandarizado de preguntas, etiquetarlo como **serie nueva**, no como sustitución retrospectiva de T1.

Una mejora posterior no demuestra por sí sola que la web sea su única causa: pueden intervenir indexación, cambios del modelo, fuentes externas o el contexto de búsqueda.

## 10. ¿Cómo se relaciona con el dataset ISA anterior?

`Dataset-de-Prompts-del-Protocolo-ISA-WiiDu.md` define un **diseño de referencia de 21 prompts** en tres grupos de siete (Marca, Servicio y Subservicio/Formación), previsto para ChatGPT, Gemini y Perplexity, con 63 ejecuciones si se aplica íntegramente. **No es el registro de ejecución de las pruebas finales T1 descritas aquí**.

Conservamos ambos documentos por trazabilidad. El dataset puede seguir sirviendo como instrumento **prospectivo y versionado**; el presente archivo explica el **procedimiento exploratorio efectivamente aplicado**. No deben mezclarse denominadores, respuestas ni indicadores de las dos series.

## 11. Fuentes internas y control documental

**Fuente de observación:** conversaciones T1 finales facilitadas por el responsable del proyecto y sus informes por motor.  
**Fuente metodológica previa:** `Dataset-de-Prompts-del-Protocolo-ISA-WiiDu.md`.  
**Registros históricos diferenciados:** `ResultadosBaseline_ChatGPT.md`, `ResultadosBaseline_Gemini.md`, `ResultadosBaseline_Google_Overview.md`, `ResultadosBaseline_Perplexity.md` y `ISA-Protocol-Registro-de-Señales-Tempranas-24h.md`.

Los registros históricos reflejan fases anteriores y pueden contener hipótesis, estimaciones o conclusiones excesivas. Su existencia se conserva como trazabilidad, no como validación automática. Las discrepancias deben corregirse con nuevas versiones o notas de revisión, sin borrar evidencia original.

**Versión 1.0.** Documento público de alcance y método. No afirma que la web ya esté publicada ni que T2 haya producido resultados.
