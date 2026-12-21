# Experimento 02 - Explorando los embeddings del modelo de Shakespeare

El objetivo era abrir el checkpoint del experimento 01 y ver que habia aprendindido el modelo en su tabla de embeddings (`wte`), sin modificar ni reentrenar nada.

## Metodo
- Cargue `ckpt.pt` (mejor checkpoint, paso 1750) y liste todos los tensores de pesos con su forma.
- Tome la matriz `wte` (65 × 384): un vector de 384 dimensiones por caracter.
- Calcule la similitud coseno entre todos los pares de caracteres y busque los 5 vecinos mas cercanos de algunos.

## Arquitectura observada
| Tensor | Forma | Qué es |
|---|---|---|
| wte | (65, 384) | embedding por caracter |
| wpe | (256, 384) | embedding por posicion |
| attn.c_attn | (1152, 384) | Q, K, V juntas (3 × 384) |
| attn.c_proj | (384, 384) | proyeccion de salida de la atencion |
| mlp.c_fc | (1536, 384) | expansion 4× |
| mlp.c_proj | (384, 1536) | compresion de vuelta a 384 |
| ln_1, ln_2, ln_f | (384,) | LayerNorm |

- 6 bloques identicos en estructura (h.0 a h.5), cada uno con valores propios.
- No hay `lm_head` separado: weight tying (comparte la matriz con `wte`).
- No hay bias (`bias=False`).
- Total: ~10,7M parámetros.

## Resultados (vecinos por similitud coseno)
'a' -> A 0.29, o 0.21, e 0.20, i 0.18, u 0.13
'e' -> a 0.20, i 0.18, o 0.17, E 0.11, y 0.08
'A' -> O 0.35, B 0.33, U 0.32, T 0.30, M 0.29
't' -> T 0.32, c 0.15, d 0.14, n 0.14, s 0.14
'.' -> ? 0.52, ; 0.51, ! 0.50, : 0.49, , 0.39
'\n' -> . 0.27, 3 0.22, ' ' 0.20, ? 0.19, ; 0.19
'z' -> Z 0.38, x 0.35, $ 0.35, & 0.35, v 0.29


## Observaciones
- Agrupo las vocales con las vocales (y su mayuscula correspondiente)
- Agrupo mayusculas con mayusculas (Nombres de personajes)
- Hizo un grupo de consonantes.
- Armo un grupo con puntuacion.
- Hay algunos caracteres que podriamos denominar "raros" que los agrupo todos juntos (por aparecer poco en las obras)

Nadie le dio al modelo las categorías "vocal", "mayuscula" o "puntuacion".
Las infirio completamente solo, a partir de observar como se usa cada caracter en el texto (esto es lo conocido como hipotesis distribucional: el significado sale del contexto de uso).

Relacionado: el "sentiment neuron" de OpenAI (Radford et al., 2017), donde un modelo a nivel caracter entrenado solo para predecir reseñas de Amazon desarrollo una neurona que detectaba el sentimiento sin etiquetas.

## Conclusión
Esto explica principalmente mi duda con respecto al experimento anterior sobre como el modelo podia representar modelos abstractos si nunca se le habia definido. El experimento desarrollado por OpenAI tuvo este mismo esfecto y demostro como, al ser expuesto a multiples datos, puede llegar a inferir la relacion que existe entre ciertos parametros y algunos conceptos abstractos asociados a ellos; como la ira, frustracion, tristeza. La pregunta era como podia aprender que Romeo y Julieta era una historia de amor, y esto puede ser a raiz de que la palara "amor" termina cerca de "pasion" y tambien de "Julieta", "tragedia" o "Shakespeare".
