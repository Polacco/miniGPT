# Experimento 03 - Visualizando la atencion por capa

El objetivo era ver a donde "mira" cada cabeza de atencion del modelo del experimento 01, y comparar una capa temprana (0) con la última (5).

## Metodo
- Texto de entrada: `"ROMEO:\nO Juliet, I lov"` (22 caracteres, posiciones 0 a 21).
- Calcule la atención a mano (la versión flash de PyTorch no expone los pesos): embeddings → capas anteriores → LayerNorm → Q y K → `q @ k.T / sqrt(64)` → mascara causal → softmax.
- Para el ultimo caracter (`v`, pos 21), liste los 5 caracteres que mas atiende cada una de las 6 cabezas.

Posiciones de referencia: `R`=0, `O`=1, `M`=2, `E`=3, `O`=4, `:`=5, `\n`=6, `J`=9, `,`=15, `l`=19, `o`=20, `v`=21.

## Resultados — Capa 0

cabeza 0: o (pos 20) 0.65, v (21) 0.24, : (5) 0.03, O (4) 0.02, , (15) 0.02
cabeza 1: o (pos 20) 1.00
cabeza 2: o (pos 20) 0.99
cabeza 3: l (pos 19) 0.90, ' ' (18) 0.04, o (20) 0.02
cabeza 4: l (pos 19) 0.47, o (20) 0.20, J (9) 0.05, v (21) 0.05, M (2) 0.03
cabeza 5: l (pos 19) 0.77, o (20) 0.05, ' ' (18) 0.04, J (9) 0.02


## Resultados — Capa 5

cabeza 0: R (pos 0) 0.31, : (5) 0.15, O (4) 0.14, M (2) 0.10, \n (6) 0.06
cabeza 1: O (pos 4) 0.18, i (12) 0.10, O (1) 0.10, ' ' (8) 0.09, ' ' (18) 0.07
cabeza 2: O (pos 1) 0.17, R (0) 0.12, , (15) 0.11, O (7) 0.11, o (20) 0.09
cabeza 3: M (pos 2) 0.24, R (0) 0.23, O (1) 0.09, O (4) 0.08, J (9) 0.06
cabeza 4: O (pos 1) 0.13, E (3) 0.12, O (4) 0.09, \n (6) 0.07, R (0) 0.07
cabeza 5: v (pos 21) 0.25, ' ' (8) 0.19, , (15) 0.16, ' ' (18) 0.14, ' ' (16) 0.09


## Comparacion
| | Capa 0 | Capa 5 |
|---|---|---|
| Distancia | 1–2 caracteres atras | hasta el principio del texto |
| Concentracion | muy concentrada (0.9–1.0) | repartida (0.1–0.3) |
| Que mira | letras vecinas (`l`, `o`) | estructura: nombre del personaje, espacios, comas |

## Observaciones
- **Capa 0:** cabezas especializadas en distancias fijas. Las cabezas 1 y 2 miran al caracter anterior; la 3 y la 5, dos atras. Juntas arman el contexto local "lov", que alcanza para predecir una `e`.
- **Capa 5:** las cabezas 0, 3 y 4 miran `ROMEO:` (quien habla); la 5 mira espacios y comas (limites de palabras y frases).
- Patron general: las capas tempranas resuelven lo local y las profundas lo global.

## Precauciones
- En la capa 5, el vector de cada posicion ya mezcla informacion de todo lo anterior: "la R de la pos 0" no es solo una R.
- Atender mucho a la posicion 0 puede ser un *attention sink* (las cabezas la usan como descarte), no necesariamente "recordar al personaje".
- La atencion muestra de donde trae informacion cada cabeza, no que hace con ella (eso pasa en el MLP).

## Conclusión
Me resulta interesante analizar esto desde mi background de psicologia y poder verlo en lo que nos daban en clases de Cognitiva y Neurociencias. El cerebro puede ser visto como una maquina capaz de realizar diversas actividades y tareas que le sean encargadas; estas tareas traen una demanda de las funciones ejecutivas cognitivas, como la memoria, el lenguaje, inhibicion y flexibilidad, etc. Se ha demostrado como la atencion es el factor definitorio a la hora de la ejecucion de las tareas que se les ponga. Es decir, una misma actividad realizada por una misma persona pero en distintos momentos del dia (y por ende, con distinta atencion) va a tener desempeños muy diferentes. 
Me resulta particularmente interesante observar como un mecanismo inspirado en la atencion condiciona la ejecucion de una tarea, tanto en un cerebro como en una red neuronal artificial. En ambos casos, la atencion funciona como un filtro que decide que información del entorno (o del contexto, en este caso) se prioriza y cual sera dejada de lado, y de esta seleccion depende el desempeño que se vaya a obtener. En el modelo esto se ve con claridad, las capas tempranas atienden a lo inmediato (las letras vecinas), mientras que las profundas atienden a la estructura global (quien habla, donde termina una frase), algo que me recuerda al procesamiento jerarquico que se describe en la percepción humana, de lo local a lo global.
Sin embargo, considero que la analogía tiene sus limites. En el ser humano la atencion es un recurso limitado, que fluctua con el cansancio, la motivacion o el momento del dia, tal y como ejemplificabla antes. En el modelo, en cambio, es un calculo fijo; con el mismo texto, la atencion es siempre exactamente la misma.
