# 45 · DragoniteSpam — Introducción a las matrices (arrays)

> **Serie:** vídeo suelto del canal · **fuera** de la playlist *Getting Started*
> **Siguiente en el canal:** *Structs in GameMaker* — documentado en el capítulo 46 de esta biblioteca

| | |
|---|---|
| **Canal** | DragoniteSpam (Michael) |
| **URL** | <https://www.youtube.com/watch?v=proSkMQyEys> |
| **Duración** | 24 min 37 s |
| **Publicado** | 5 de diciembre de 2026 |
| **Nivel** | Principiante |
| **Motor** | GameMaker LTS 2026 |
| **Código GML** | literal de array (`[...]`), `array_length()`, `array_push()`, `array_pop()`, `array_shift()`, `array_delete()`, `array_create()`, `array_insert()`, `array_first()`, `array_last()`, `array_sort()`, `array_contains()`, `array_find_index()`, `array_copy()` |

Un vídeo corto y muy práctico: parte de un sistema de inventario deliberadamente malo
para llegar a la única idea que importa: **guardar varios valores en una sola variable**.
El autor avisa desde el minuto cero que el ejemplo del inventario **no** es una forma
robusta de hacerlo; sirve solo para comunicar qué se puede hacer con las matrices.

## Índice de contenido

1. El inventario de tres ranuras (el problema)
2. DS lists: por qué el autor las ignora
3. Definir una matriz: corchetes
4. Los índices empiezan en 0
5. Leer y escribir por índice
6. Recorrer la matriz con un bucle
7. El error más común: `index out of bounds`
8. `array_push()`: añadir al final
9. `array_length()`: el tamaño lo lleva GameMaker
10. Consumir un item: `array_pop()` y su guarda
11. `array_delete()`: borrar desde cualquier posición
12. `array_shift()`: el «pop» del principio
13. El resto de la familia `array_*`
14. `array_create()` y `array_insert()`
15. Cierre: las matrices bajo cualquier estructura de datos

---

## 1. El inventario de tres ranuras (el problema)

El ejemplo del vídeo: el jugador recoge verduras al chocar con ellas. La versión «mala»
consiste en hardcodear cada ranura como una variable suelta:

```gml
// Create event: una ranura, o tres, cada una con su variable
item_1 = -1;
item_2 = -1;
item_3 = -1;

// Al chocar con una verdura
if (item_1 == -1)      { item_1 = other.sprite_index; instance_destroy(other); }
else if (item_2 == -1) { item_2 = other.sprite_index; instance_destroy(other); }
else if (item_3 == -1) { item_3 = other.sprite_index; instance_destroy(other); }
```

Y para dibujarla, el mismo `draw_sprite_ext()` repetido tres veces a mano.

> **Por qué esto es una forma «completamente loca» de escribir un inventario** (las
> palabras del autor): es facilísimo equivocarse al hardcodear cada ranura — en el propio
> vídeo se equivoca en directo — y si más adelante quieres pasar de 3 a 4 ranuras, tienes
> que volver a **cada** punto del juego que toca el inventario y editar a mano.

La moraleja: cuando notes que estás repitiendo la misma variable con un número detrás,
una matriz ya está pidiendo entrar en escena.

---

## 2. DS lists: por qué el autor las ignora

GameMaker trae *DS lists*, que el autor describe como «matrices pero peores». Tuvo sentido
usarlas en una época en la que las matrices **no** tenían algunas de sus funciones
actuales; esos días quedaron atrás.

> En la era moderna, dice el autor, **no hay una razón real** para usar DS lists sobre
> matrices, y en esta serie las ignora.

Regla práctica de la biblioteca: para guardar varios valores en secuencia, **matrices**.

---

## 3. Definir una matriz: corchetes

Un par de corchetes crea la matriz; dentro van los valores iniciales (el *literal*):

```gml
// Create event: matriz vacía
inventory = [];

// O con valores iniciales
inventory = [ spr_carrot, spr_lettuce ];
```

> Los corchetes **denotan** que estás creando una matriz. Sin ellos, es una variable normal.

---

## 4. Los índices empiezan en 0

Para acceder a un elemento, se escribe la variable seguida de corchetes con el índice:

```gml
inventory[0];   // primer elemento
inventory[1];   // segundo elemento
```

> El primer elemento de una lista es el **índice 0**; el segundo, el **índice 1**. Es
> habitual en «el 97 % de los lenguajes de programación existentes», según el autor. A bajo
> nivel el índice desde 0 facilita calcular direcciones en memoria, pero aquí no entra en
> ese detalle: basta con saber que **las matrices de GameMaker se indexan desde 0**.

El autor añade que casi todas las demás estructuras de datos de GameMaker se indexan desde
0, **salvo las cadenas de texto**, decisión con la que dice tener «bronca». Es una
afirmación suya sobre las cadenas; si la necesitas para algo concreto, comprueba el manual
de la versión de tu proyecto antes de apoyarte en ella.

---

## 5. Leer y escribir por índice

Leer y escribir por índice es la misma asignación de siempre:

```gml
// Al chocar con una verdura: guardar su sprite en la primera ranura
inventory[0] = other.sprite_index;
instance_destroy(other);
```

> No es nada distinto de asignar a una variable normal: el corchete solo elige **qué**
> posición recibe el valor.

---

## 6. Recorrer la matriz con un bucle

Para dibujar todo el inventario en columna, se recorre con un contador y se usa ese
contador como índice:

```gml
// Draw event: la lista en la esquina, una debajo de otra
for (var _i = 0; _i < 2; _i++)
{
    draw_sprite_ext(inventory[_i], 0, 32, 32 + _i * 32, 2, 2, 0, c_white, 1);
}
```

Fíjate en la coordenada `y`: `32 + _i * 32` separa los sprites verticalmente. Sin ese
pequeño cálculo, todos se dibujarían encima del mismo punto.

---

## 7. El error más común: `index out of bounds`

Si el bucle pide un índice que no existe, el juego peta con el mensaje de error más
frecuente en programación con matrices:

```
Index out of bounds (array index ...)
```

Con una matriz de **dos** elementos, los índices válidos son `0` y `1`. Pedir el `2`
rompe el juego: «GameMaker va a decir: no existe el índice 2, estás loco».

Quedan dos salidas:

1. **Contar tú mismo el tamaño** y limitar el bucle a él (`_i < 2`).
2. **Preguntarle a GameMaker** cuánto mide la matriz: `array_length()` (sección 9).

---

## 8. `array_push()`: añadir al final

Para añadir un item nuevo al **final** de la matriz, existe `array_push()`:

```gml
// Al chocar con una verdura
array_push(inventory, other.sprite_index);
instance_destroy(other);
```

> Ojo con la forma de llamarla: se pasa **la variable entera** de la matriz y el valor a
> añadir, **no** un índice concreto. Las funciones `array_*` tratan la matriz como una
> única estructura de datos; el corchete con número es para referirse a un elemento suelto.

El problema que abre: el bucle de dibujo seguiría pintando solo las dos ranuras iniciales,
así que los items nuevos se recogerían **sin verse**. Ahí entra el tamaño.

---

## 9. `array_length()`: el tamaño lo lleva GameMaker

```gml
for (var _i = 0; _i < array_length(inventory); _i++)
{
    draw_sprite_ext(inventory[_i], 0, 32, 32 + _i * 32, 2, 2, 0, c_white, 1);
}
```

> `array_length(array)` devuelve el tamaño de la matriz. Se le pasa **la variable entera**,
> sin corchetes ni número detrás.

> **Dato histórico del autor:** en los años «viejos» de GameMaker (2010-2011) esta función
> **no existía** y había que llevar el tamaño a mano; era «una porquería». Su comentario
> sobre por qué gente sigue usando versiones viejas queda fuera del tema.

Sobre el bucle `for` sobre matrices, el autor desactiva el debate: hay gente en la
comunidad con opiniones «rara vez fuertes» de que **no** es la forma eficiente. Su
veredicto: son «técnicamente correctos de una forma que no es graciosa» y, a este nivel,
**no les caso**; «read the room». Solo cuando entras en material avanzado de GameMaker
empieza a importar ese tipo de detalle.

---

## 10. Consumir un item: `array_pop()` y su guarda

Para «usar» un item se puede quitar el **último**:

```gml
// Step event: comer el último item con la barra espaciadora
if (keyboard_check_released(vk_space))
{
    if (array_length(inventory) > 0)
    {
        var _eaten = array_pop(inventory);
        show_message("Te comiste un item.");
    }
}
```

> `array_pop(array)` **elimina el último elemento y te lo devuelve**. Igual que las demás
> funciones `array_*`: se le pasa la variable entera.

> **⚠️ Vaciar una matriz con `array_pop()` da error.** Si el array está vacío, peta. La
> guarda `array_length(inventory) > 0` evita que el juego exploate cuando el jugador
> intente comer algo que no existe.

El autor se equivoca en directo al recordar el nombre de la función y lo corrige («estoy
perdiendo la cabeza») — buen recordatorio de que el nombre exacto sale del manual o del
autocompletado (`array_` + Control-Espacio en el IDE).

---

## 11. `array_delete()`: borrar desde cualquier posición

Para borrar el **primero** (comer en el orden en que llegaron) o borrar desde el medio:

```gml
// Borrar el primer elemento
array_delete(inventory, 0, 1);

// Borrar DOS elementos a la vez desde el índice 0
array_delete(inventory, 0, 2);
```

Firma verificada en el runtime 2026.0.0.23: `array_delete(array, index, number)`.

> El tercer argumento es **cuántos** elementos borrar desde ese índice. El autor muestra
> el caso de borrar dos de golpe («si pulsas la barra y comes dos a la vez»).

Para borrar desde el **medio** de una matriz, `array_delete()` es la herramienta; las
funciones de los extremos (`array_pop`, `array_shift`) solo cubren los bordes.

---

## 12. `array_shift()`: el «pop» del principio

```gml
var _first = array_shift(inventory);   // quita y devuelve el PRIMER elemento
```

> Es el equivalente frontal de `array_pop()`: obtiene el primer elemento **y lo elimina**
> en un solo paso, sin necesidad de `array_delete()` manual.

> El autor cree que `array_shift()` es una adición **más reciente** que `array_pop()`,
> aunque no está seguro de si se añadieron a la vez. No verificado en el índice: tómalo
> como comentario del autor.

---

## 13. El resto de la familia `array_*`

Escribiendo `array_` + Control-Espacio en el IDE sale la lista completa. Las que el autor
considera conocer:

| Función | Para qué | Firma verificada (2026.0.0.23) |
|---|---|---|
| `array_contains(array, value, [offset], [length])` | ¿está este valor en la matriz? | `Bool` |
| `array_find_index(array, function, [offset], [length])` | índice donde una **función** de comparación encuentra el puesto | `Real` |
| `array_copy(dest, dest_index, src, src_index, length)` | copiar un trozo de una matriz a otra | `Undefined` |
| `array_insert(array, index, ...)` | insertar valores en una posición | `Undefined` |
| `array_first(array)` | el primer elemento (sin borrarlo) | `ArgumentIdentity` |
| `array_last(array)` | el último elemento (sin borrarlo); útil sin conocer el tamaño | `ArgumentIdentity` |
| `array_sort(array, sorttype_or_function)` | ordenar; `true` ascendente, `false` descendente, o función de comparación | `Undefined` |

Dos matices del autor:

- `array_first()` le parece «graciosamente poco útil» porque `inventory[0]` da lo mismo;
  `array_last()` sí aporta, porque sin conocer el tamaño el último elemento costaría
  `inventory[array_length(inventory) - 1]`.
- `array_find_index()` **no** busca un valor suelto: se le pasa una **función** que recibe
  dos elementos y devuelve `0`, `≤ -1` o `≥ 1` (entero). Para «¿está este valor?» está
  `array_contains()`; para el puesto de un valor concreto, el bucle.

> **⚠️ `array_create_extended()`:** el autor la menciona de pasada como la versión con más
> control de relleno. **No existe** en el runtime 2026.0.0.23 que indexa esta biblioteca
> (comprobado con `buscar.py`). No la uses sin verificar la versión de tu proyecto.

---

## 14. `array_create()` y `array_insert()`

Para matrices grandes desde el principio, sin escribir el literal entero:

```gml
// 100 elementos con valor por defecto
inventory = array_create(100, spr_carrot);

// O simplemente 100 huecos
inventory = array_create(100);
```

> Evita el «array literal» (escribir cada elemento a mano) y el truco de crear la vacía e
> ir haciendo `array_push()` cien veces. El segundo argumento es opcional: el **valor por
> defecto** de cada posición.

> El autor bromea con darle al jugador 100 zanahorias: la lista se sale de la pantalla y
> recoger items nuevos pierde sentido. Ejemplo didáctico, no recomendación.

`array_insert(array, index, ...)` mete valores en una posición concreta sin borrar nada:
el «push» con índice.

---

## 15. Cierre: las matrices bajo cualquier estructura de datos

> Las matrices son «la base de todas las estructuras de datos en ciencias de la
> computación»: las estructuras complejas se construyen encima de matrices, salvo
> quizá las *linked lists* — y de casi todo lo de una linked list se puede hacer con una
> matriz, así que el autor no las considera interesante la mayoría de las veces.

El vídeo termina anunciando el siguiente tema del canal: **structs** en GameMaker
(<https://youtu.be/FUSrE2GPMbs>), documentado en el capítulo 46 de esta biblioteca.

---

## Puntos clave

1. **Corchetes** crean y acceden matrices: `inventory = [a, b]`, `inventory[0]`.
2. Los índices **empiezan en 0**; el último elemento válido es `array_length() - 1`.
3. Pedir un índice inexistente peta con **`index out of bounds`**: el error más común.
4. **`array_push(array, valor)`** añade al final; **`array_insert(array, index, ...)`**, en una posición.
5. **`array_length(array)`** da el tamaño: no lleves el contador a mano.
6. **`array_pop()`** quita y devuelve el último; **`array_shift()`**, el primero. Guarda con
   `array_length() > 0` antes de vaciar.
7. **`array_delete(array, index, number)`** borra desde cualquier posición, cuántos digas.
8. Las funciones `array_*` reciben **la variable entera**; el corchete numérico, un elemento suelto.
9. **`array_create(size, [valor])`** crea matrices grandes con relleno opcional.
10. `array_first()`/`array_last()` leen los extremos sin borrar; `array_sort()` ordena con
    `true`/`false` o función de comparación.
11. **DS lists**: el autor las descarta; hoy no hay razón para preferirlas.
12. `array_create_extended()` **no existe** en el runtime 2026.0.0.23 indexado aquí.

---

## Ejercicio propuesto

> **Objetivo:** un inventario que crece, se dibuja en columna y se consume en orden.

**Parte A — La matriz**

1. Crea un objeto `obj_player` y en su Create event una matriz vacía: `inventory = [];`.
2. Crea un objeto de verdura con sprite; en el Step event del jugador, al chocar, haz
   `array_push(inventory, other.sprite_index); instance_destroy(other);`.
3. En el Draw event, recorre con `for` + `array_length()` y dibuja cada sprite en
   `32 + _i * 32`, escalado x2.
4. Recoge cuatro verduras distintas y comprueba que la lista crece **y se dibuja entera**.

**Parte B — El error**

5. Cambia temporalmente el límite del bucle a un número fijo mayor que el tamaño real y
   provoca el `index out of bounds`. Anota el mensaje exacto.
6. Vuelve a `array_length()` y comprueba que desaparece.

**Parte C — Consumir**

7. Con la barra espaciadora, consume el **último** item con `array_pop()` dentro de una
   guarda `array_length(inventory) > 0`.
8. Vacía la lista del todo y pulsa la barra: **no** debe peta.
9. Reinicia la lista y consume el **primero** con `array_shift()`.
10. Llena tres posiciones y borra dos de golpe con `array_delete(inventory, 0, 2)`;
    comprueba el tamaño resultante con `array_length()`.

**Parte D — Para pensar**

11. Crea una matriz con `array_create(10, -1)` y comprueba que sus diez posiciones valen `-1`.
12. Ordena una lista de números con `array_sort(lista, true)` y vuelve a probarla con
    `false`; anota la diferencia.
13. Pregúntate: ¿qué estructuras de tu juego futuro caben en una matriz de sprites, de
    posiciones o de nombres? Esa es la pregunta que este vídeo responde.