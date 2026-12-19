# Experimento 01 - Shakespeare a nivel de caracter (nanoGPT)

Este primer experimento consistio en correr nanoGPT (Karpathy) si modificar, para poder ver el ciclo completo de un LLM (de los datos al entrenamiento hasta la generacion), antes de escribir mi version propia.

## Hardware utilizado:
- GPU: Nvidia RTX 3090 24 GB VRAM
- OS: Ubuntu 26.04
- Software: PyTorch con CUDA, Pytho 3.12 (uv)

## Datos:
- Dataset: Tiny Shakespeare (~1MB, ~1,1 millones de caracteres)
- Tokenizacion a nivel caracteres: vocabulario de 65 simbolos.
- Split: 90% trai 10% validacion
- Guardado como enteros uint16 (train.bin, val.bin)

## Modelo:
| Parámetro       | Valor  | Qué significa                                  |
|-----------------|--------|------------------------------------------------|
| n_layer         | 6      | bloques transformer apilados                   |
| n_head          | 6      | cabezas de atención por bloque                 |
| n_embd          | 384    | dimensión del vector de cada token             |
| block_size      | 256    | contexto: caracteres que ve para predecir      |
| batch_size      | 64     | secuencias procesadas en paralelo por paso     |
| dropout         | 0.2    | regularización contra memorización             |
| learning_rate   | 1e-3   |                                                |
| max_iters       | 5000   |                                                |
| Parámetros      | ~10,7M |                                                |

## Resultados:
- Loss inicial: 4.17 (= l 65, practicamentne adiviar al azar)
- Mejor checkpoit: paso 1750: train 1.1044, val 1.4661**
- Final (paso 5000): train 0.6221, val 1.7042
- Velocidad: ~28,5ms por paso, co 64 * 256 = 16.384 tokens/paso, aproximadamennte 575k tokens/s
- MFU: ~13%

## Overfitting:
A partir del paso 1750 el train loss continuo bajando. Sin embargo, el val loss empezo a subir. El modelo paso de aprender patrones generales a memorizar el set de entrenamiento. nanoGPT solo guarda el checkpoint cuando el val loss mejora, asi que el modelo final es el del paso 1750.

## Generacion:
Lo generado fue en ingles. Puedo destacar errores en gramatica, como que las exclamacioes que deberia de escribirse "Ah" o "Oh", es decir, la hache al final, algunas veces las escribio al inicio. En este mismo sentido, algunas veces podia escribir una oracion que suena shakespeareana pero sin significado, como "Ho2 doth be made the good farewell?" 
Tambien hay algunas palabras que podemos ver que invento, seguramente al confundir patrones de palabras reales. Puedo destacar la palabra "barken", la cual es inexistente y seguro fue por querer combinar palabras como bark o hearken. Me sorprendio particularmente que mantiene el formato de la obra de teatro, es decir, los nombres en mayusculas, dos puntos y luego salto de linea. 
Otra cosa a destacar es el hecho de como mezcla personajes de obras diversas. Puede aparecer una interaccion entre los famosos Romeo y Julieta pero acto seguido que aparezca Cominius y Coriolaus. Es decir, no distingue entre personajes de orbas distintas. 

## Diferencia entre temperaturas (0.5 vs 1.2):
La temperatura 1.2 tuvo mucho mas errores gramaticales, palabras inventadas, patrones mezclados. Podia mezclar entre singular y plurar, poner verbos que en oraciones no fucionaban ("he'll worth you a birds?"). Sigue mezclando personajes de obras distintas y con mucha menos logica en las obras, casi como si los personajes que interactuasen estuviesen hablando de temas distintos y que no tuviesen una conexion. 
A grandes rasgos, diria que las diferencia simplemente fue en la cantidad de veces que aparecian los problemas y la magnitud. Es decir, e 1.2 aparecian errores mucho mas grotescos y en multiples ocasiones, mientras que en la 0.5 aparecian menos y mas sutiles.

## Que aprendi:
Diria que a nivel de funcionamiento de LLMs ya tenia la nocion teorica de como se los entrena, como funciona, tokenizar, generar texto, etc. Pero es la primera vez que realmente he tenido que ejecutar todo en el hardware y utilizar un dataset para realmente ver como se debe de aprender y luego como ejecuta eso. Tambien me llamo la atencion como nanoGPT o guarda el modelo con menor train loss, sino el que tiene menor val loss. Tuve que investigar esto y la razon es porque el val loss mide que tan bien generaliza a texto nuevo, que seria lo verdaderamente importante. En este experimento pudimos observar como el menor train loss fue de 0.62 y en el paso 5000, pero en ese momento el modelo estaba sobreajustado a un val 1.70. El mejor modelo fue el del paso 1750 que tenia un train superior pero un val inferior. Entoces me quedo con esta parte; quedarte con el modelo en el punto donde deja de generalizar mejor, aunque el entrenamiento en si siga.

## Preguntas abiertas:
Algunas preguntas que me quedan son mas bien filosoficas y otras tecnicas.
De las tecnicas me quedo con la duda de como se mejora la gramatica y la logica del modelo, sobre todo pensandolo en escala, cuando el modelo se hace aun mas grande. Supongo que un modelo de 10M de parametros (este) no es lo mismo que uno de 10B. Tambien debe influir como se tokeniza, como va "desmenuzando" las palabras. 
Otra pregunta tecnica es como entiende el contexto. Justamente destaque que mezcla personajes de una obra, como se hace para que sepa que personaje es de cada obra y no mezcle historias. Entiendo justamente que al tener mas memoria y caracteres tambienn puede guardar mas contexto. 
Estas preguntas tecnicas me gustaria profundizar.
La otra pregunta mas filosofica es, Romeo y Julieta es una historia de amor. Como entiennde el modelo que es una "historia de amor"? Entiendo la logica de que, al leer miles de millones de fases que son prototipicas, las puede encasillar en lo que se podria denominar como "historia de tipo...". Pero, como le explicas que eso es amor? Lo cual nos llevaria a plantearnos incluso como un humano entiende e interpreta el amor. Como un bebe, un niño o un adulto entiende que es el amor?

- Cuanto mejora la coherencia y la gramatica co mas parametros, datos y mejor tokenizacion?
- Mezcla personajes por un contexto reducido? Mejoraria si se le amplica el contexto? O habria que enseñarle los limites de cada obra?
- Como se puede representar conceptos abstractos como el amor si nunca se le es definido? 
