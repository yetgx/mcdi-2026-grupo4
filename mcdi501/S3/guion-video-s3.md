# Guion del video · Sumativa 3 · Grupo 4

¿A quién ofrecer apoyo al cierre del primer semestre? · MCDI501 · Modelamiento predictivo integrado. Cuatro partes, una por integrante.

**Duración objetivo: 9:35** (la rúbrica pide 10 minutos). Con el ritmo de lectura de cada voz, el total estimado es **8:56** (8:18 si se lee más rápido, 9:41 si se lee más lento), incluyendo unos 15 s de portada, transiciones y cierre en pantalla.

El guion sigue las cifras y el orden del notebook `mcdi501/S3/sumativa3_op1.ipynb` (PR #105, con las secciones 4.4 y 4.5 del PR #107). Si el notebook cambia antes de la entrega, hay que revisar la tabla «Cifras del guion y su fuente».

## Qué pide la rúbrica y dónde se cubre

| Pide la rúbrica (6 pts) | Dónde |
| --- | --- |
| Problema | Parte 1 |
| Metodología integrada | Partes 2 y 3 (imputación, modelos, bootstrap) |
| Principales resultados | Partes 3 y 4 |
| Conclusiones y recomendaciones finales | Parte 4 |
| Progresión S1 → S2 → S3 | La parte 1 la presenta y cada parte dice qué recibe de la anterior |

## Cómo se usa

- Cada integrante lee **solo su parte**. Lo que está entre corchetes o en «PANTALLA» no se lee.
- Las pausas marcadas van **dentro** del bloque, para que el público alcance a leer el gráfico.
- Ritmo de referencia: 2,3 palabras por segundo (unas 138 por minuto). Ensayen con cronómetro y avisen si su parte se pasa más de 10 segundos.
- Formato del video: fondo animado a pantalla completa, con una miniatura de cámara de quien habla y su nombre y rol al comenzar su parte.
- Cada uno graba **audio y cámara** de su parte por separado, con el mismo micrófono si es posible. La imagen de fondo se genera después, a partir del audio real.
- Las figuras salen del notebook ya ejecutado (celdas 12, 20, 25 y 29). Exportarlas a PNG antes de montar el video.

## Resumen

| Parte | Quién | Tema | Tiempo | Palabras | Figura |
| --- | --- | --- | --- | --- | --- |
| 1 | Yestxander Rada | Problema y recorrido S1 → S2 | 0:00–2:05 | 238 | Línea de tiempo |
| 2 | Daniela Baeza | Faltantes e imputación | 2:05–4:35 | 309 | Figura 1 |
| 3 | Elías Manríquez | Modelos, desempeño y estabilidad | 4:35–6:50 | 261 | Figuras 2 y 3 |
| 4 | Juan Pablo González | Impacto, capacidad y decisión | 6:50–9:35 | 323 | Figura 4 |
| | | **Total** | **0:00–9:35** | **1131** | |

## Parte 1 · Yestxander Rada — Problema y recorrido S1 → S2

**Tiempo:** 0:00–2:05 · **Palabras:** 238 · **Lectura estimada:** 1:47

**PANTALLA**

- 0:00–0:05 · Portada con los cuatro nombres. Luego, nombre y rol de quien habla en la miniatura de cámara.
- Línea de tiempo S1 → S2 → S3 con una cifra por etapa: −3,833 puntos de admisión · RR de mora 3,07 · 357 de 426 abandonos detectados.
- Tarjeta: 4.424 estudiantes → 3.630 con desenlace → 2.541 de entrenamiento y 1.089 de prueba.

**TEXTO**

> Una universidad quiere ofrecer apoyo a quienes están por abandonar, pero no puede entrevistar a todos. Nuestra pregunta es: al cierre del primer semestre, ¿a quién ofrecer apoyo? Este video muestra cómo las tres sumativas se fueron alimentando una a otra hasta responderla.

> Trabajamos con el conjunto de la UCI sobre deserción y éxito académico: 4.424 estudiantes y 37 variables. Excluimos a 794 que seguían matriculados, porque todavía no tienen desenlace. Quedan 3.630, y el 39,1 por ciento abandonó. Esa es la clase que queremos detectar.

> En la Sumativa 1 describimos los datos. Las 37 variables no tenían faltantes. Los desertores entran con 3,8 puntos menos de admisión que los graduados, y la deserción sube de 25 por ciento entre los 17 y 19 años a 67 por ciento entre los 25 y 34.

> En la Sumativa 2 pusimos a prueba esos hallazgos. La permutación confirmó la diferencia de admisión, pero el efecto es pequeño: d de menos 0,26. En cambio, estar en mora multiplica el riesgo de abandono por 3,07, con intervalo BCa de 2,90 a 3,25. Aun así, 964 desertores estaban al día en sus pagos: la mora sola no alcanza.

> *[PAUSA 4 s · mostrar la línea de tiempo]*

> La Sumativa 3 usa todo eso para construir un clasificador. Responde tres preguntas: qué hacer con los datos faltantes, qué modelo elegir y cuán estables son sus coeficientes. Y una cuarta, que atraviesa el trabajo: ¿cuándo se conoce cada señal? Daniela parte por los faltantes.

## Parte 2 · Daniela Baeza — Faltantes e imputación

**Tiempo:** 2:05–4:35 · **Palabras:** 309 · **Lectura estimada:** 2:20

**PANTALLA**

- Esquema: partición 70/30 estratificada (2.541 / 1.089) → faltantes simulados solo en entrenamiento → cinco estrategias.
- Tabla corta de error normalizado: RLM académica 0,884 · RLM de F2 0,978 · media 1,001 · mediana 1,047.
- FIGURA 1 · distribuciones acumuladas de edad y admisión por estrategia (celda 12); resaltar la curva de admisión.

**TEXTO**

> En la Sumativa 1 no había ningún faltante, así que no existe un patrón MCAR, MAR o MNAR que identificar. Por eso, igual que en la Formativa 2, los simulamos al azar: ocultamos el 10 por ciento de la edad y el 10 por ciento de la admisión en el entrenamiento, con semilla 42. Son 254 valores por campo y 477 estudiantes afectados. La prueba queda completa, para evaluar a los mismos estudiantes con todas las estrategias.

> Comparamos cinco formas de resolverlo: eliminar a los 477, imputar la media, imputar la mediana y dos regresiones lineales múltiples. La primera usa los auxiliares de la Formativa 2: mora, aprobadas, beca y deuda. Pero esas variables sirven para predecir el abandono, no para reconstruir edad y admisión. La segunda, la regresión académica, usa tres auxiliares disponibles al cierre del semestre: calificación previa, nota y aprobadas para la admisión, y calificación previa, nota e inscritas para la edad. Los elegimos con las correlaciones de la Sumativa 1, como la de admisión con calificación previa, 0,58, y con lo validado en la Sumativa 2. La correlación entre admisión y edad resultó inestable, así que no imputamos una con la otra.

> *[PAUSA 6 s · figura 1; señalar la curva de admisión]*

> Para decidir, ajustamos con cuatro pliegues y reconstruimos el quinto. La regresión académica obtuvo el menor error normalizado, 0,88, frente a 0,98 de la regresión de la Formativa 2, 1,00 de la media y 1,05 de la mediana. En admisión, el error baja de 14,5 a 11,9 puntos y el R cuadrado ajustado sube de 0,01 a 0,32.

> Revisamos los supuestos: los VIF son menores que 2, pero hay varianza desigual y residuos no normales, por eso usamos errores robustos HC3. Y una advertencia: la desviación estándar de la edad imputada baja de 7,9 a 7,6 años, así que esos valores son estimaciones, no mediciones. Elías cuenta qué modelos construimos con estos datos.

## Parte 3 · Elías Manríquez — Modelos, desempeño y estabilidad

**Tiempo:** 4:35–6:50 · **Palabras:** 261 · **Lectura estimada:** 2:05

**PANTALLA**

- Tabla: M1 (mora, admisión, edad) · M2 (aprobadas, mora, beca, edad, deuda) · M3 (aprobadas, mora, beca) con su AIC.
- FIGURA 2 · curvas ROC (celda 20), panel de prueba; resaltar el punto de operación de M3.
- Tres cifras grandes: 357 de 426 detectados · 81 falsas alertas · 69 omisiones.
- FIGURA 3 · histogramas bootstrap (celda 25), fila ponderada; resaltar Mora.

**TEXTO**

> Construimos tres modelos logísticos. M1 usa lo que sugerían la Sumativa 1 y la 2: mora, admisión y edad. M2 es una selección por pasos hacia adelante con el criterio AIC entre seis candidatas, y termina con aprobadas, mora, beca, edad y deuda. M3 parte de M2 y va quitando variables hasta quedar con tres: aprobadas, mora y beca. Verificamos que esa terna tiene el menor AIC entre las veinte posibles. Para clasificar ponderamos las clases según su tamaño y usamos el umbral 0,50.

> *[PAUSA 6 s · figura 2; señalar el punto de M3]*

> En la prueba, con 1.089 estudiantes, M3 detectó 357 de los 426 abandonos, con 81 falsas alertas y 69 omisiones. Su exactitud fue 0,862, frente a 0,609 de predecir siempre graduación, y su AUC, 0,903. M2 ordena un poco mejor, con AUC 0,909, pero omite 77. M1 omite 199. Elegimos M3 porque su sensibilidad en validación fue apenas superior, 0,787 contra 0,780, y porque es más simple. Los diagnósticos muestran VIF bajo 1,1 y curvatura en aprobadas: los odds ratios deben leerse con cautela en los extremos.

> Para saber cuánto confiar en los coeficientes, remuestreamos estudiantes 10.000 veces.

> *[PAUSA 6 s · figura 3; señalar Mora]*

> En el ajuste ordinario y en el ponderado, los intervalos de aprobadas, mora y beca excluyen el cero, y ningún signo cambia. La mora es la más incierta: su odds ratio en el clasificador es 37,9, con intervalo bootstrap de 19,5 a 92,0, mientras que el de Wald llega solo hasta 70. Hay una razón: apenas 29 graduados estaban en mora. Son asociaciones, no efectos causales. Juan Pablo muestra qué cambia con la imputación y cómo usar el modelo.

## Parte 4 · Juan Pablo González — Impacto, capacidad y decisión

**Tiempo:** 6:50–9:35 · **Palabras:** 323 · **Lectura estimada:** 2:27

**PANTALLA**

- Tabla corta: eliminación (2.064 estudiantes · AUC 0,903 · 356 detectados) frente a media, mediana y regresión (2.541 · 0,903 · 357).
- FIGURA 4 · cobertura según capacidad de atención (celda 29); resaltar la línea de 200 contactos y el 83,6 %.
- Tabla de tres filas en la reserva: M3 con AUC 0,903 y 357 detectados · sin mora ni deuda con 0,885 y 340 · alerta académica con 0,911 y 354.
- Cierre: tres conclusiones en una línea cada una + «Gracias».

**TEXTO**

> Ahora, ¿importa cómo imputamos? Ajustamos M3 con los tres conjuntos de la rúbrica y lo evaluamos sobre la misma prueba. Con eliminación quedan 2.064 estudiantes en vez de 2.541, la exactitud baja de 0,862 a 0,860 y se pierde una detección: 356 en vez de 357. El AUC se mantiene en 0,903. Con media o con regresión, los resultados son idénticos, y hay una razón: M3 no usa edad ni admisión, así que lo imputado no entra al modelo. Eso no prueba que los imputadores sean equivalentes, así que repetimos la comparación con la alerta académica, que sí usa la edad: con media o con regresión detecta 354 casos, con eliminación 351, y las conclusiones no cambian. Recomendamos la regresión académica, que conserva todas las filas.

> Segundo, la capacidad de atención. Supusimos 200 entrevistas por cada 500 estudiantes; es un supuesto de planificación, no un dato de la universidad. Con ese cupo, ordenando por puntaje, M3 cubriría el 83,6 por ciento de los abandonos; M1, el 64,6.

> *[PAUSA 7 s · figura 4; señalar la línea de 200 contactos]*

> Tercero, la temporalidad. La mora puede registrarse tarde. Sin mora ni deuda, el AUC baja de 0,903 a 0,885 y la sensibilidad, de 83,8 a 79,8 por ciento, y un bootstrap pareado confirma que es peor que M3. En cambio, la alerta académica, con aprobadas, inscritas y edad, detecta 354 casos con 74 falsas alertas y no se distingue de M3: la diferencia de AUC va de menos 0,009 a 0,025. Con 200 contactos cubre el 83,3 por ciento de los abandonos.

> En síntesis: la Sumativa 1 y la 2 mostraron que la mora importa, pero no basta. La Sumativa 3 la combinó con aprobadas y beca y detectó 357 de 426 abandonos. Pero el modelo solo sirve al cierre del semestre si las fechas de matrícula, pago y beca están confirmadas; si no, la alternativa académica es la opción. Recomendamos ordenar por puntaje, ofrecer una vía voluntaria a quienes quedan fuera y que cada alerta inicie una conversación de apoyo. Excluimos a los matriculados, y no podemos estimar cuántos abandonos evitaría una tutoría. Gracias.

## Cifras del guion y su fuente

Todo número que se dice sale del notebook `mcdi501/S3/sumativa3_op1.ipynb` (sección entre paréntesis) o de los resultados de S1 y S2 que este cita. Si una cifra cambia, se corrige aquí y en el informe.

| Se dice | Valor exacto | Fuente |
| --- | --- | --- |
| 4.424 estudiantes, 37 variables; 794 *Enrolled* excluidos; 3.630 con desenlace | (4424, 37); 794; 3.630 | Celda 1 y sección 1.1 |
| 39,1 % abandonó | 39,146 % | Sección 1.1 |
| 2.541 de entrenamiento y 1.089 de prueba | 2.541 + 1.089 (tasas 0,392 y 0,391) | Sección 1.1, tabla de partición |
| Faltantes de S1: ninguno | 0 % en las 37 variables | Sección 1.1 |
| Admisión −3,8 puntos; d = −0,26 | −3,833; d = −0,264 | Sección 1.1 (S1 y S2) |
| Deserción 25 % a 67 % por edad | 25,23 % (17–19) y 67,12 % (25–34) | Sección 1.1 (S1) |
| RR de mora 3,07, BCa 2,90 a 3,25; 964 desertores al día | 3,067 [2,897; 3,249]; 964 | Sección 1.1 (S2) |
| 10 % de edad y de admisión, semilla 42; 254 valores; 477 afectados | 254 + 254; ambos 31; 477 | Sección 1.3 |
| Correlación admisión–calificación previa 0,58; admisión–edad inestable | 0,58 (S1); IC [−0,075; 0,004] (S2) | Sección 1.3 |
| Error normalizado 0,88 / 0,98 / 1,00 / 1,05 | 0,884 · 0,978 · 1,001 · 1,047 | Sección 1.5, «NRMSE promedio en cinco pliegues» |
| RMSE de admisión 14,5 → 11,9 | 14,454 → 11,865 | Sección 1.5, decisión |
| R² ajustado de admisión 0,01 → 0,32 | 0,011 → 0,320 | Sección 1.4 |
| VIF menores que 2; errores HC3 | máximo 1,982 | Sección 1.4 |
| Desviación estándar de la edad 7,9 → 7,6 | 7,925 → 7,595 | Sección 1.5, decisión |
| M1, M2 y M3: variables y 20 ternas | listas en la celda 16; AIC de M3 = 1.998,7 | Sección 2.1 |
| M3: 357 de 426, 81 falsas alertas, 69 omisiones | TP 357 · FP 81 · FN 69 (prueba) | Sección 2.3 |
| Exactitud 0,862 contra 0,609; AUC 0,903 | 0,862; 60,882 %; 0,903 | Sección 2.3 |
| M2: AUC 0,909, omite 77; M1 omite 199 | 0,909; FN 77; FN 199 | Sección 2.3 |
| Sensibilidad en validación 0,787 contra 0,780 | 0,787 (M3) y 0,780 (M2) | Sección 2.3 |
| VIF de M3 bajo 1,1; curvatura en aprobadas | 1,095 máximo; p < 1e−22 | Sección 2.4 |
| 10.000 remuestras; intervalos excluyen cero; sin cambio de signo | 10.000 convergentes; «Cruza 0» = falso | Sección 2.5 |
| OR de mora 37,9; bootstrap 19,5 a 92,0; Wald hasta 70 | 37,921 [19,502; 91,971]; Wald [20,533; 70,034] | Sección 2.5 |
| 29 graduados en mora | 29 | Sección 1.1 |
| Eliminación: 2.064; exactitud 0,860; 356 detectados; AUC 0,903 | 2.064; 0,860; TP 356; 0,903 | Sección 3.1 |
| Coeficiente de mora 3,64 → 3,77 | 3,635 → 3,767 | Sección 3.1 |
| 200 contactos por 500 | supuesto de planificación | Sección 3.2 |
| Cobertura con cupo fijo: M3 83,6 %; M1 64,6 % | 0,836; 0,646 | Sección 3.2 |
| Sin mora ni deuda: AUC 0,885; sensibilidad 83,8 → 79,8; peor que M3 | 0,885; 0,838 → 0,798; ΔAUC [−0,029; −0,006]; ΔRecall [−0,066; −0,014] | Secciones 4.2 y 4.4 |
| Alerta académica: AUC 0,911; 354 detectados; 74 falsas alertas; no se distingue de M3 | 0,911; TP 354; FP 74; ΔAUC [−0,009; 0,025]; ΔRecall [−0,037; 0,023] | Sección 4.4 |
| Alerta académica con 200 contactos: 83,3 % | 0,833 (M3: 0,836) | Sección 4.4 |
| Imputación en la alerta académica: 354 con media o regresión, 351 con eliminación | TP 354 · 354 · 351 | Sección 4.5 |

## Lo que no se debe afirmar

- Que una tutoría evita abandonos o que los odds ratios son efectos causales: son asociaciones, y el estudio no estima el efecto de intervenir.
- Que M3 es mejor que M2 en todo: M2 tiene mayor AUC en prueba (0,909 contra 0,903). M3 se elige por parsimonia y por sensibilidad, con una ventaja pequeña frente a la dispersión de los pliegues.
- Que los faltantes son reales: son simulados al azar (MCAR) para comparar estrategias, porque el conjunto original no tiene ninguno.
- Que los imputadores son equivalentes: M3 no usa edad ni admisión, y por eso su resultado no cambia entre media, mediana y regresión.
- Que M3 puede usarse hoy al cierre del semestre: depende de que las fechas de matrícula, pago y beca estén confirmadas.
- Que la alerta académica es mejor que M3 o que reemplaza a M3: no se distingue de él. Se validó con pliegues internos y bootstrap pareado, pero comparte la misma reserva de prueba y falta comprobarla con registros del momento de la alerta.
- Que 200 entrevistas por 500 estudiantes es un dato de la universidad: es un supuesto de planificación.
- Que el RR de mora de S2 (3,07) y el OR de S3 (37,9) son lo mismo: miden cosas distintas y el OR está ajustado por aprobadas y beca.

## Antes de grabar

- [ ] Confirmar que las cifras de la tabla siguen siendo las del notebook (#105 y #107 ya están en `main`; falta el informe y las observaciones del grupo: M3 como terna de menor AIC, parámetros inestables del bootstrap y referencias de los métodos).
- [ ] Contrastar la rúbrica con el enunciado de Canvas (en `criterios.yaml` es provisional) y la fecha de entrega.
- [ ] Revisar la retroalimentación del docente a la F2 y a la S2 y, si corresponde, decir en el video qué cambió (observación → cambio).
- [ ] Exportar las cuatro figuras del notebook ejecutado (celdas 12, 20, 25 y 29) y armar la línea de tiempo de la parte 1.
- [ ] Cada integrante ensaya su parte con cronómetro, con la figura a la vista.
- [ ] Verificar la duración final en Canvas Studio: la rúbrica pide 10 minutos.
