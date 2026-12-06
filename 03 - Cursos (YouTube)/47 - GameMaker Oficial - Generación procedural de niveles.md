# 47 · GameMaker oficial — Generación procedural de niveles

> **Fuente:** canal oficial de GameMaker
> **Vídeo:** Procedural Level Generation in GameMaker (mazmorra estilo *Spelunky* con salas prehechas)

| | |
|---|---|
| **Canal** | **GameMaker** (oficial) |
| **Presenta** | PixelatedPope, con **Gleb Tsereteli** como invitado (autor de GMRoomLoader) |
| **URL** | <https://www.youtube.com/watch?v=gUlcha0e7Hg> |
| **Duración** | 30 min 23 s (1823 s) |
| **Publicado** | 29 de julio de 2026 |
| **Nivel** | Intermedio (el presentador lo pide explícitamente) |
| **Motor** | GameMaker (GML Code) |
| **Herramienta** | GMRoomLoader — ganador del GameMaker 2025 Award en la categoría *Best Tool* |
| **Código GML** | `choose()`, `irandom()`, `instance_create_depth()`, `tag_get_asset_ids()`, `array_shuffle()`, `array_sort()`, `array_length()`, `array_push()`, `instance_place()`, `noone`, `room_restart()` — más las funciones de la extensión GMRoomLoader (`room_loader.load()`, `room_loader.mirror()`) |
| **Repo companion (CC0)** | <https://github.com/GlebTsereteli/GMRoomLoader-Spelunky-Tutorial> — proyecto original completo, comentado, con herramientas de depuración |

El vídeo convierte un plataformas sencillo en un juego estilo *Spelunky*: el jugador explora
mazmorras generadas de forma procedural con **salas prehechas en el editor de rooms**, cargadas
en tiempo de ejecución por **GMRoomLoader**, extensión gratuita y de código abierto. La regla
de oro que el presentador repite desde el minuto uno: **esto no es generación aleatoria, es
generación procedural** — se crea siguiendo un plan, no al azar.

> **Aviso previo del presentador:** la guía asume nivel intermedio. Hay mucho código y, para
> caber en una hora, no explica todas las partes en detalle. Pide estar familiarizado con
> **arrays, structs, macros, bucles `for`** y, de preferencia, funciones avanzadas de arrays;
> si no, «puede ser difícil de seguir».

> **Nota sobre el código de este capítulo:** los bloques GML son una reconstrucción fiel de lo
> que se muestra y describe en el vídeo (la transcripción no cita el código literal). El código
> exacto, con comentarios y funciones extra, está en el repo companion CC0 enlazado arriba.

## Índice de contenido

1. Por qué las salas no son aleatorias (la idea de diseño)
2. Cómo genera *Spelunky* sus niveles
3. El proyecto inicial en GitHub
4. Diseñar los fragmentos de sala en el editor
5. Instalar GMRoomLoader y su configuración
6. Demo rápida: cargar una sala donde pulse el ratón
7. La biblioteca de salas con tags
8. La rejilla del dungeon y el objeto dummy `obj_room`
9. Cargar las 16 salas de golpe
10. Construir el camino crítico (la parte difícil)
11. Entrada: pared libre, jugador y puerta
12. Salida: la pared más baja del dungeon
13. Reiniciar al tocar la salida
14. Espejar salas con `room_loader.mirror()` y su advertencia
15. Ideas para practicar (las que el propio presentador deja)
16. Cambiar la dirección del camino: el reto final
17. Cómo encaja con el resto de la biblioteca

---

## 1. Por qué las salas no son aleatorias (la idea de diseño)

El vídeo arranca con la inspiración: *The Binding of Isaac*, *Enter the Gungeon*, *Dead Cells*
y *Spelunky*. Algo las une: **sus ubicación no se genera al azar**. Cada planta o nivel se
construye conectando **áreas de juego diseñadas con cuidado**. La combinación de salas es
aleatoria, pero nada de lo que encuentras lo es del todo.

> Opinions del presentador: los mejores rogue-likes hacen esto con razón — te dan lo mejor de
> los dos mundos. Como diseñador creas salas cuidadas para momentos de juego concretos, y la
> combinación aleatoria da al jugador una experiencia nueva en cada partida. Si además cambias
> la **ubicación** de enemigos, obstáculos y recursos dentro de la misma área, tienes una
> receta de **rejugabilidad infinita sin depender del caos 100 % aleatorio**.

La diferencia conceptual que rige todo el vídeo:

| Aleatorio | Procedural |
|---|---|
| Todo sale del azar; suele salir mal jugable | Se sigue un **plan** (una regla) y el azar solo rellena los huecos |
| Sin control de calidad | Salas diseñadas a mano + recorrido garantizado |

---

## 2. Cómo genera *Spelunky* sus niveles

*Spelunky* se desarrolló originalmente en GameMaker, así que su algoritmo está bien
documentado. El presentador cita tres fuentes que recomienda:

- El **libro que Derek Yu escribió** sobre el juego.
- El **código fuente** de *Spelunky*, disponible en línea.
- El vídeo de **Mark Brown (Game Maker's Toolkit)** sobre el algoritmo, que «recomienda mucho».

El esquema, contado en el vídeo:

1. Las «baldosas» (*tiles*) del dungeon **no** son las baldosas de construcción de rooms: son
   **salas enteras** o fragmentos pequeños del espacio de juego.
2. Cada dungeon tiene un número de baldosas en anchura y altura. El ejemplo del vídeo: un
   dungeon de **4 × 4** salas.
3. Antes de colocar salas se crea un **camino crítico**: una línea de salas por la que el
   jugador va de la entrada a la salida.
   - Se elige una baldosa aleatoria de la **fila superior** (donde aparece el jugador).
   - Se elige otra aleatoria en la misma fila para poder bajar.
   - Se repite por cada fila hasta la inferior, donde se elige la baldosa de **salida**.
4. Cada baldosa del camino crítico recibe **requisitos de aberturas**:
   - la de arriba: abierta a **derecha y abajo**;
   - la del medio: abierta a **arriba y izquierda**;
   - las intermedias: conexión abierta a **izquierda y derecha**;
   - cualquier baldosa sin requisitos es **opcional**: el jugador no tiene por qué pasar por ahí.
5. Se rodea el nivel de **paredes sólidas** para que el jugador no se salga de los límites.
6. Con eso, se toma el conjunto de salas, se elige una al azar que cumpla los criterios, se
   inserta, se crea el jugador y la entrada/salida. «Y ya tienes un nivel completo.»

> Chiste del presentador sobre la parte que nadie ha cubierto aún: «¿Qué? ¿Que no tienes una
> colección de fragmentos de sala?» — Conseguir esos fragmentos es **una de las partes más
> difíciles de todo el proceso**.

**Cómo lo hacía el *Spelunky* original:** Derek Yu diseñó cada pieza con un **fichero de
texto**: `0` es vacío, `1` es obstáculo, cualquier otro símbolo es algo único (por ejemplo
`L` es una escalera). creó cientos de esos bloques de texto para representar cada parte de
cada zona del juego.

> Opinión del presentador: «No quiero hacer esto. Es muy agotador y nada divertido, y además
> incómodo para diseñar fragmentos de sala.» Afortunadamente no estamos usando una versión de
> GameMaker de casi 20 años: **se diseñan los fragmentos en el editor de rooms** y GMRoomLoader
> los copia y pega en la room del juego.

---

## 3. El proyecto inicial en GitHub

El proyecto original se puede descargar del enlace de la descripción del vídeo. El
presentador **recomienda mucho** trabajarlo primero antes de intentar implementar nada en tu
propio juego. Aunque es básico, trae varias piezas que el vídeo no cubre y que **facilitan
encontrar errores**:

- un objeto de jugador;
- objetos de construcción del dungeon, paredes, pinchos, monedas, puertas y una cámara (*chamber*);
- varios scripts para macros y para llamar funciones que hacen los gráficos vectoriales y el
  texto visualmente atractivos;
- una carpeta especial con fragmentos de sala ya creados y nombrados (para quien use el
  starter project);
- la room principal del juego con un pequeño nivel de prueba.

---

## 4. Diseñar los fragmentos de sala en el editor

### 4.1 La room plantilla

Se crea una primera room como **plantilla** que se duplicará cuantas salas nuevas hagan falta:
`RM tile template`. Se borran todas las capas para empezar en limpio.

**Tamaño del fragmento.** Puede ser cualquiera, pero en el *Spelunky* clásico cada fragmento
era de **10 × 8 baldosas**. El proyecto usa gráficos vectoriales en alta resolución con
baldosas de **64 × 64 px**, así que la room se fija en **640 × 512 px**. El presentador añade
**macros en su script de constantes** para rastrear esos parámetros y acceder a ellos desde el
código si hace falta. (La sintaxis exacta de macros depende de la versión de tu proyecto;
compruébala antes de apoyarte en ella.)

**Capas.** Las salas del ejemplo son simples: paredes, pinchos y decoraciones. Se usan dos
capas de objetos y una capa de recursos, aunque puedes usar las que quieras:

| Capa | Contenido |
|---|---|
| `Walls` | paredes |
| `Spikes` | pinchos |
| `Decor` | decoraciones (capa de recursos) |

> **Clave para GMRoomLoader:** los **nombres de capa deben coincidir** entre los fragmentos y
> la room del juego, para que al cargar cada recurso acabe en la capa correcta.

**Rejilla.** Con baldosas de 64 × 64 se cambia el tamaño de rejilla de las capas de objetos a
**64 × 64** (opción de la esquina superior derecha); las capas de recursos se dejan en 32 × 32
porque el decorado tiene el origen centrado.

### 4.2 Duplicar y llenar de salas

Se cierra la plantilla, se **duplica** desde la lista de recursos y se abre la copia. Las salas
se llenan a gusto — paredes, pinchos, decoraciones —, pero con una restricción que sale del
plan de la sección 2: una sala completamente cerrada por paredes **no sirve** para el camino
crítico.

> Decisión del presentador para simplificar y dar sensación de espacio: **todos los
> fragmentos del camino crítico están abiertos de izquierda a derecha**. Además habrá salas
> abiertas por arriba, por abajo, por las cuatro direcciones, y una última tipo: **side rooms**
> completamente opcionales, que se pueden rodear de paredes. Como el juego aún no tiene bombas
> ni picoxas para romper paredes, todo lo que se meta ahí es inaccesible para el jugador — pero
> sigue siendo una opción válida.

### 4.3 Nomenclatura

El presentador nombra cada sala según sus aberturas: `RM` (es una *room*), `LR` (abierta a
**L**eft y **R**ight) y un número `00` porque habrá muchas y esta es la primera. Ejemplos del
vídeo: `RM LR00`, y del mismo patrón las `LRU`, `LRD`, `LR UD` (cuatro direcciones) y la
*side room*.

> Aviso suyo: **no hace falta seguir esta convención**, pero es una forma de organizar el
> proyecto. Otra forma es agruparlas en carpetas — la que él usa.

Con un fragmento de **cada tipo**, ya se puede empezar a construir dungeons. El presentador
bromea con la edición de vídeo: «chasqueando los dedos, todas estas salas están listas».

---

## 5. Instalar GMRoomLoader y su configuración

GMRoomLoader es software **gratis y de código abierto**; está en GitHub (enlace en la
descripción del vídeo). El presentador aprovecha para pedir un **star al repositorio**: «la
mejor forma de apoyar[lo]», seguro que a Gleb le agradará.

Pasos de instalación contados en el vídeo:

1. En la página principal del repositorio, ir a **Releases** (a la derecha).
2. Descargar el fichero que termina en **`.yympps`**.
3. Arrastrarlo al proyecto; clic en **Yes**, **Add All** e **Import**.

Dentro de la carpeta nueva hay un script **`room loader config`** con *flags* que controlan el
funcionamiento; el presentador insiste en **leerlo**. El que interesa aquí:

| Flag | Efecto |
|---|---|
| `room_loader_merge_layers` | Si vale `true`, GMRoomLoader comprueba las capas de la sala que se carga: si ya existe una capa **con el mismo nombre** en la room destino, los objetos nuevos se cargan **en la capa existente**. Por defecto, siempre se crea una capa nueva por cada capa de la sala cargada. |

Por eso los nombres de capa de la sección 4.1 tienen que coincidir. Tras cambiarlo, se cierra el
script, se minimiza la carpeta y ya se puede construir.

> Las funciones de GMRoomLoader (`room_loader.load()`, `room_loader.mirror()`, etc.) pertenecen
> a la **extensión**, no al runtime de GameMaker: **no están en el índice de símbolos de esta
> biblioteca**. Sus nombres y firmas exactos salen de la documentación de GMRoomLoader (el vídeo
> anima a leerla entera); en este capítulo se marcan como no verificadas contra el runtime.

---

## 6. Demo rápida: cargar una sala donde pulse el ratón

Antes del código denso, el presentador hace algo divertido para mostrar lo fácil que es
GMRoomLoader. En el objeto `obj_dungeon` (ya existente, arrastrado a la room de juego junto a
la cámara, con las demás capas limpiadas), se añade un evento **Global Left Pressed**:

```gml
// Global Left Pressed de obj_dungeon — demo; se BORRA justo después
var _sala = choose(asset_sala_1, asset_sala_2, asset_sala_3);  // salas al azar
room_loader.load(_sala, mouse_x, mouse_y, 0);                  // cargar donde pulse el ratón
```

> «Es así de simple.» Al ejecutar y hacer clic por la room, las salas aparecen hechas. «GMRoom
> Loader es realmente fácil de usar.» El evento se elimina a continuación: ya no hace falta.

(`choose()` está verificada en el runtime: `choose(val1, ...)`. Las funciones de
`room_loader` son de la extensión, como se dijo arriba.)

---

## 7. La biblioteca de salas con tags

En el Create event de `obj_dungeon` se recogen las colecciones de salas para construir el
nivel. Las salas ya están nombradas y organizadas por dirección de apertura, pero el
presentador añade un sistema mucho más cómoda para encontrarlas **desde código**:

1. Mantener **Shift** y seleccionar un grupo entero de salas.
2. Pulsar el botón **Tags** del inspector.
3. Dar al grupo la tag con el mismo criterio del nombre: `Room LR`; repetir para
   `Room LRU`, `Room LRD`, `Room LRUD` y la *side room*. «Siguiendo esta plantilla, etiquetar
   cada sala es muy rápido.»

Con las tags, la biblioteca se construye con una struct:

```gml
// Create event de obj_dungeon: biblioteca de salas por tipo
assets = {
    LR:   tag_get_asset_ids(["Room LR"],   asset.ROOMS),
    LRU:  tag_get_asset_ids(["Room LRU"],  asset.ROOMS),
    LRD:  tag_get_asset_ids(["Room LRD"],  asset.ROOMS),
    LRUD: tag_get_asset_ids(["Room LRUD"], asset.ROOMS),
    Side: tag_get_asset_ids(["Room Side"], asset.ROOMS)
};
```

- `tag_get_asset_ids(tags, asset_type)` está **verificada** en el runtime (firma arriba).
- ⚠️ `asset.ROOMS` (la constante del tipo de recurso *room*) **no se comprobó en esta sesión
  contra el índice de símbolos**; es el valor estándar para ese tipo, pero confírmalo con
  `python3 "_indice/buscar.py" asset.ROOMS` antes de apoyarte en él.

El presentador añade una línea helper con un **breakpoint** y ejecuta el juego en modo debug:
en la pestaña *Variables* se ven todas las salas ordenadas por tipo. «Esto simplifica enormemente
seleccionar al azar una sala del tipo adecuado.»

---

## 8. La rejilla del dungeon y el objeto dummy `obj_room`

Para cada celda de la rejilla se necesita un bloque de datos con toda la información para
crear esa celda. Se usa un **doble bucle `for`** que construye una matriz 2D. Pero en vez de
guardar structs literales (lo convencional), el presentador hace algo «no convencional»:

> Crea un objeto nuevo, **`obj_room`**, al que **no añade nada**: un objeto *dummy* que no hace
> nada más que **almacenar datos**. «A veces llamamos a las structs objetos ligeros; esto sería
> una estructura pesada. Y la presencia de estos objetos nos va a permitir hacer algo
> interesante en un rato» (la sección 9).

En el nivel más profundo del doble bucle se crea una **instancia de `obj_room`** en la posición
donde eventualmente se cargará esa sala, y con el último argumento de `instance_create_depth()`
se fija la información de la celda. Firma **verificada** en el runtime:
`instance_create_depth(x, y, depth, obj, [var_struct])`.

```gml
// Create event de obj_dungeon: rejilla 2D del dungeon (4x4 en el ejemplo)
dungeon_w = 4;
dungeon_h = 4;
rooms_2d = [];

for (var _y = 0; _y < dungeon_h; _y++)
{
    rooms_2d[_y] = [];
    for (var _x = 0; _x < dungeon_w; _x++)
    {
        // Por defecto, cada celda empieza con una side room al azar
        array_shuffle(assets.Side);
        var _asset = assets.Side[0];

        rooms_2d[_y][_x] = instance_create_depth(
            _x * TILE_W, _y * TILE_H, 0, obj_room,
            {
                room_type: "Side",
                asset:     _asset,      // la sala que se cargará en esta celda
                payload:   undefined    // aquí vivirá lo que devuelva room_loader.load()
            }
        );
    }
}
```

> «Si lo hiciste bien, deberías ver 16 side rooms.» (TILE_W y TILE_H son los macros del script
> de constantes de la sección 4.1.)

---

## 9. Cargar las 16 salas de golpe

Debajo del bucle anterior, un `with` recorre cada instancia de `obj_room` y llama a
`room_loader.load()` para cargar la sala elegida, igual que con el ratón hace un momento — pero
esta vez **guardando el valor de retorno en `payload`**:

```gml
// Create event de obj_dungeon, después de construir la rejilla
with (obj_room)
{
    payload = room_loader.load(asset, x, y, 0);   // función de la extensión GMRoomLoader
}
```

> «Esto es por lo que usamos instancias de `obj_room` para guardar los datos de las salas en vez
> de structs literales: nos permite usar un bucle `with` cuando queremos procesar todas nuestras
> salas. Muy cómodo.» El `payload` «servirá más adelante».

Si todo está bien, se ven **16 side rooms** — y el dungeon está lleno de callejones sin salida:
casi seguro que **no se puede atravesar**. Toca construir el camino.

---

## 10. Construir el camino crítico (la parte difícil)

> «Esta es definitivamente la etapa más difícil. Así que concéntrate.»

Se programa **encima** del `with` de carga (que seguirá allí y se usará al terminar). El plan,
tal y como se describe en el vídeo:

1. Una matriz vacía que guardará las salas del **camino crítico**.
2. Se elige al azar una **columna de entrada** (se publicará más adelante).
3. Doble bucle `for` por filas. En cada fila:
   - comprobaciones rápidas de si es la **primera** o la **última** fila, guardadas en dos
     variables para después;
   - se elige al azar una **columna de salida** hacia la fila siguiente;
   - la dirección desde la columna de entrada hasta la de salida: si la salida es ≥ entrada, se
     va a la derecha (`+1`); si no, a la izquierda (`-1`).
4. Bucle interior que va **paso a paso** de la columna de entrada a la de salida, empezando en
   la entrada y sumando la dirección — «empieza en cualquier columna y se mueve a la objetivo
   de uno en uno sin saltarse ninguna».
5. Para cada celda se decide el **tipo de sala** según si viene de arriba y/o baja abajo, se
   elige una sala al azar de ese tipo (shuffle + primer elemento, igual que en la sección 8) y
   se actualiza la rejilla.
6. Al cerrar el bucle interior (¡con cuidado con los paréntesis!), todavía dentro del bucle
   exterior, la **columna de entrada pasa a ser la columna de salida actual**.

Reconstrucción del código:

```gml
// Create event de obj_dungeon, entre la rejilla y el with de carga
camino = [];                                  // salas del camino crítico
var _entrada = irandom(dungeon_w - 1);         // columna de entrada aleatoria

for (var _y = 0; _y < dungeon_h; _y++)
{
    var _primera_fila = (_y == 0);
    var _ultima_fila  = (_y == dungeon_h - 1);

    var _salida = irandom(dungeon_w - 1);          // columna de salida de esta fila
    var _dir = (_salida >= _entrada) ? 1 : -1;     // hacia la derecha o hacia la izquierda

    // Paso a paso de la entrada a la salida, sin saltarse ninguna columna
    for (var _x = _entrada; _x != _salida + _dir; _x += _dir)
    {
        var _viene_arriba = (!_primera_fila && _x == _entrada);  // acaba de bajar de la fila superior
        var _baja_abajo   = (!_ultima_fila  && _x == _salida);   // en esta fila baja a la siguiente

        var _tipo = "LR";                          // el camino crítico siempre abre a izquierda y derecha
        if (_viene_arriba && _baja_abajo) { _tipo = "LRUD"; }
        else if (_baja_abajo)             { _tipo = "LRD"; }
        else if (_viene_arriba)           { _tipo = "LRU"; }

        array_shuffle(assets[$ _tipo]);            // baraja la lista de ese tipo y elige la primera
        var _asset = assets[$ _tipo][0];

        rooms_2d[_y][_x].asset = _asset;           // actualiza la celda del dibujo
        array_push(camino, rooms_2d[_y][_x]);      // esta sala forma parte del camino crítico
    }

    _entrada = _salida;                            // la entrada de la fila siguiente es la salida de esta
}
```

Detalles que el presentador subraya:

- La condición `_x != _salida + _dir` funciona **en ambas direcciones**: si `_dir` es `1`, el
  bucle cubre hasta `_salida`; si es `-1`, hasta `_salida` también (la condición es
  `_salida - 1`).
- «Fíjate bien en los paréntesis: cerramos el `with`…» — en su versión, el `with` de carga
  queda **debajo** de todo este bloque y el `_entrada = _salida` se ejecuta todavía dentro del
  bucle exterior.
- Al pulsar *Play*, el dungeon ya tiene **una celda en la fila superior y un camino despejado
  hasta la fila inferior**, aunque sin entradas ni salidas todavía «puede ser difícil ver el
  camino previsto».

> «Esto es tan mono.» Y aún no se puede jugar: faltan entrada y salida.

---

## 11. Entrada: pared libre, jugador y puerta

Hay que elegir un punto de entrada y crear **una puerta y el jugador** en esa celda: buscar una
baldosa de suelo del primer room tile **sin obstáculos encima**.

**¿Qué cuenta como obstáculo?** En el proyecto de ejemplo se usa el botón *filter* del
navegador de assets filtrando por la tag **`blocker`**: pinchos, descendientes del objeto
*collider*, paredes y bloques de borde. Se pasa esa lista de objetos como matriz para comprobar
colisiones con todos. En tu propio proyecto puedes añadir la misma tag a cualquier objeto que
deban evitar que aparezcan cosas en su posición.

**La pared de la entrada** es la del **primer room tile** añadido al dungeon. GMRoomLoader tiene
una función práctica: **acceder a los datos de cualquier sala cargada y recuperar solo las
instancias que forman parte de ella** (⚠️ el nombre exacto de esa función sale de la
documentación de la extensión; no está en el índice del runtime). Como sabemos cuál es el primer
tile —el primero de nuestra matriz de salas—, «con una sola línea de código» se obtiene la
matriz de todas las paredes de la sala inicial.

Se baraja esa matriz y se elige una pared **sin obstáculos encima** mediante un método rápido:

```gml
// Script: devuelve una pared con espacio libre encima, o noone
function obtener_pared_libre(_paredes)
{
    for (var _i = 0; _i < array_length(_paredes); _i++)
    {
        var _pared = _paredes[_i];
        var _bloqueado = false;
        for (var _j = 0; _j < array_length(bloqueadores); _j++)
        {
            if (instance_place(_pared.x, _pared.y - TILE_H, bloqueadores[_j]) != noone)
            {
                _bloqueado = true;
                break;
            }
        }
        if (!_bloqueado) return _pared;
    }
    return noone;   // imposible, salvo que haya un error gordo
}
```

- `instance_place(x, y, obj)` y `noone` están **verificados** en el runtime.
- Con la pared elegida se calcula su **centro horizontal** y se crean el jugador y la entrada
  sobre la capa correspondiente, encima de la pared.

> Al ejecutar: la puerta frontal y el jugador. Pulsando `C` (zoom out del proyecto) se ve el
> dungeon completo… **y sigue sin haber salida**.

---

## 12. Salida: la pared más baja del dungeon

De vuelta al Create de `obj_dungeon`: se recuperan **todas las paredes del último room tile
cargado**, igual que con el primero, pero en vez de barajarlas se **ordenan de la más baja a la
más alta dentro de la sala**, para que la salida caiga siempre en la baldosa de pared más baja
disponible — «esto ayuda a garantizar que el jugador siempre pueda alcanzarla»:

```gml
// Create event de obj_dungeon: salida en la pared más baja del último tile
var _paredes_salida = paredes_del_tile_cargado(salas_cargadas[array_length(salas_cargadas) - 1]);
array_sort(_paredes_salida, function(_a, _b) { return _a.y - _b.y; });  // de arriba abajo
var _pared = obtener_pared_libre(_paredes_salida);

if (_pared != noone)
{
    // Se usa el ancho y la posición de la pared para instanciar la salida encima
    instance_create_depth(_pared.x, _pared.y - TILE_H, 0, obj_exit);
}
```

- `array_sort(array, sorttype_or_function)` está **verificada**: admite una función de
  comparación que recibe dos elementos.
- ⚠️ `paredes_del_tile_cargado(...)` es la función de la extensión GMRoomLoader para recuperar
  instancias de una sala cargada: **nombre reconstruido, no verificado**; consulta su
  documentación.

> «Volvemos a ejecutar, pulsamos C, y ahora la salida se muestra correctamente abajo. Y tiene
> que haber un camino abierto a través del dungeon para que el jugador llegue al final.
> Perfectamente.»

---

## 13. Reiniciar al tocar la salida

Último detalle del bucle jugable: cuando el jugador toca la salida, se genera un dungeon nuevo.
En el objeto del jugador, un evento de **colisión con la salida**:

```gml
// Collision event de obj_player con obj_exit
room_restart();
```

`room_restart()` está **verificada** (`room_restart()`). Al ejecutar: se atraviesa el dungeon y
al tocar la salida **se genera un dungeon nuevo para explorar**.

---

## 14. Espejar salas con `room_loader.mirror()` y su advertencia

El presentador anima a explorar la documentación de GMRoomLoader; una de las capacidades es
**voltear o espejar** las salas cargadas. Es fácil de añadir: en el bloque donde se cargan las
salas (el `with` de la sección 9), una selección 50/50 con `choose()`:

```gml
// Create event de obj_dungeon, dentro del bucle de carga
if (choose(true, false))                        // 50/50
{
    room_loader.mirror(true);                   // espeja la próxima sala cargada horizontalmente
}
payload = room_loader.load(asset, x, y, 0);
```

Como todas las baldosas críticas del camino tienen salidas a izquierda y derecha, el volteado
«no debería causar problemas con la progresión».

> **Advertencia real del vídeo («una condición» del Espejado):** las salas cargadas por GMRoom
> Loader tienen un **punto de partida por defecto en la esquina superior izquierda**. Igual que
> con un sprite alignado a la izquierda, si escalas la imagen en X se desplaza a la izquierda.
> Si espejas la sala, **hay que ajustar su posición de aparición sumando el ancho de la sala
> tileada a su coordenada X**. Con ese cambio, el dungeon vuelve a ser normal — y ahora algunas
> baldosas están espejadas.

---

## 15. Ideas para practicar (las que el propio presentador deja)

El vídeo termina dejando una lista de retos, tal cual los enumera:

1. **Monedas coleccionables**: se crearon puerta y jugador sobre las paredes; ¿se puede usar la
   misma técnica para esparcir monedas por el dungeon? Probablemente no en todas las paredes, pero
   quizá aleatoriamente.
2. **Quitar pinchos al azar**: hay muchos pinchos; al añadir mecánicas de muerte dejarán de ser
   inocuos. Si se pueden crear monedas al azar, ¿se pueden quitar pinchos al azar? «Cuanto
   mayor la probabilidad de retirada, menor la dificultad.»
3. **Dimensiones no cuadradas**: no hay ninguna razón para que el dungeon sea de 4 × 4 salas de
   room. Prueba a cambiar las dos variables del inicio del Create de `obj_dungeon` y mira qué
   pasa.
4. **Rareza de salas**: ahora las salas del mismo tipo tienen la misma probabilidad de aparecer.
   ¿Cómo harías algunas más raras, o garantizarías que una sala concreta aparezca en un dungeon?
5. **Filtrado de capas**: GMRoomLoader permite crear una sala con **solo un subconjunto de
   capas**. Puedes añadir varias colocaciones alternativas de paredes y pinchos en la misma sala
   para más variedad. «Consulta la documentación y pruébalo.»

> El presentador admite que podría alargar el vídeo una hora entera mostrando personalizaciones
> posteriores; lo deja como tarea del lector.

---

## 16. Cambiar la dirección del camino: el reto final

El algoritmo de *Spelunky* está diseñado para un plataformas donde **caer es gratis y subir
cuesta recursos** (cuerdas con gancho, o objetos caros como una *jetpack*); por eso todo está
pensado para que el jugador avance **de arriba abajo**.

> «Pero no hay ninguna razón para que tenga que ser así.» Según el tipo de juego, se puede
> cambiar por completo el algoritmo de creación del camino. «Esto será un gran reto, pero si
> puedes hacerlo, casi no habrá límites para tu creatividad.»

Ideas que él mismo lanza:

- Hacer que el dungeon progresse **de la columna izquierda a la derecha**, o **de la fila
  inferior a la superior**.
- Para un juego con vista *top-down*, crear un **laberinto real** que lleve de cualquier celda a
  cualquier otra.

Cierre del vídeo: el proyecto terminado está en GitHub (junto al original), muy comentado, con
funciones extra y herramientas de depuración; los enlaces están en la descripción. Para dudas
específicas, el canal de GMRoomLoader en el servidor de Discord de **GM Kitchen** (enlace de
invitación en la descripción). «Gracias por ver. Ahora ve y crea algo increíble.»

---

## 17. Cómo encaja con el resto de la biblioteca

Este capítulo es la **implementación concreta en videojuego** de dos documentos que cubren el
mismo territorio desde otro ángulo; no los duplica:

- [`04 · 05 — Roguelike y generación procedural`](<../04 - Recetas por género/05 - Roguelike y generación procedural.md>)
  es la **receta de género**: qué sistemas de procgen necesita un rogue-like y en qué orden.
  Aquí se implementa una de sus técnicas (salas prehechas conectadas por un camino crítico, el
  algoritmo de *Spelunky*) con una herramienta concreta (GMRoomLoader). La receta dice *qué*
  construir; este vídeo muestra *cómo* construirlo piso a piso en GameMaker.
- [`13 · 07 — Generación procedural avanzada`](<../13 - Diseño y producción de videojuegos/07 - Generación procedural avanzada.md>)
  cubre el terreno **técnico general** de la generación procedural (algoritmos, garantía de
  jugabilidad, variabilidad). El algoritmo de tiles de *Spelunky* de la sección 2 es exactamente
  el tipo de técnica que ese documento analiza en abstracto; el valor añadido de este capítulo
  es la versión ejecutable con rooms del editor y su código.

Si vas a construir un rogue-like, lee la receta primero y vuelve aquí para la implementación de
salas; si solo quieres entender el algoritmo, la sección 2 más `13 · 07` bastan.

---

## Puntos clave

1. **Procedural ≠ aleatorio**: salas diseñadas a mano + combinación aleatoria + reubicación de
   enemigos y recursos = rejugabilidad infinita sin caos.
2. El algoritmo de *Spelunky*: rejilla de «tiles» que son **salas**, un **camino crítico** con
   requisitos de aberturas (LR/LRU/LRD/LRUD), el resto opcional, y borde de paredes sólidas.
3. Los fragmentos se diseñan **en el editor de rooms** (10 × 8 baldosas de 64 px = 640 × 512),
   con capas nombradas igual que en la room del juego.
4. **GMRoomLoader** (ganador del GameMaker 2025 Award *Best Tool*, gratis y open source) se
   instala arrastrando el `.yympps` de sus Releases; el flag `room_loader_merge_layers` hace que
   las capas se **fusionen por nombre** en vez de duplicarse.
5. Las salas se etiquetan (`tag_get_asset_ids()` + tags `Room LR`, `Room LRU`, …) y se guardan en
   una struct por tipo.
6. Cada celda de la rejilla es una **instancia dummy de `obj_room`** creada con
   `instance_create_depth(x, y, depth, obj, var_struct)` que guarda `room_type`, `asset` y
   `payload`.
7. El camino crítico se construye con **doble bucle `for`**: columna de entrada y de salida
   aleatorias por fila, dirección ±1, y tipo de sala según venir de arriba / bajar abajo.
8. Entrada y salida se colocan en **paredes libres de obstáculos** (tag `blocker` +
   `instance_place()`); la salida se elige entre las paredes **más bajas** del último tile con
   `array_sort()`.
9. `room_restart()` al tocar la salida genera un dungeon nuevo.
10. `room_loader.mirror()` espeja la próxima sala; hay que **corregir la posición de aparición
    sumando el ancho de la sala** en X.
11. Las funciones `room_loader.*` son de la **extensión**: no están en el índice del runtime; su
    documentación es la fuente.
12. El reto final: cambiar la **dirección** del camino (horizontal, ascendente o laberinto
    top-down) — el algoritmo de *Spelunky* es solo un caso particular.

---

## Ejercicio propuesto

> **Objetivo:** un dungeon 4 × 4 estilo *Spelunky* generable, jugable de entrada a salida, y
> reiniciado al llegar.

**Parte A — Los fragmentos**

1. Descarga el proyecto companion (CC0) y recórrelo **antes** de tocar nada: objetos, scripts de
   macros, carpeta de salas y room de prueba.
2. Crea la room plantilla `RM tile template` de 640 × 512 con capas `Walls`, `Spikes` y `Decor`
   (rejilla 64 × 64 en capas de objetos; 32 × 32 en la de recursos).
3. Duplica la plantilla y crea al menos **un fragmento de cada tipo**: LR, LRU, LRD, LRUD y una
   *side room* cerrada. Nómbralos con convención propia y etiquétalos (`Room LR`, …).

**Parte B — La carga**

4. Instala GMRoomLoader desde su release `.yympps` y lee `room loader config`; activa
   `room_loader_merge_layers`.
5. Haz la demo del ratón (`choose()` + `room_loader.load()` en Global Left Pressed) y bórrala
   después.
6. Construye la struct `assets` con `tag_get_asset_ids()` y comprueba en debug (breakpoint +
   pestaña *Variables*) que cada tipo contiene sus salas.

**Parte C — El dungeon**

7. Crea `obj_room` dummy y la rejilla 2D con `instance_create_depth()` pasando
   `{room_type, asset, payload}`; verifica que aparecen 16 side rooms.
8. Añade el bucle de carga con `with (obj_room)` guardando el `payload`.
9. Implementa el camino crítico (sección 10) y comprueba que existe una ruta despejada de la
   fila superior a la inferior.

**Parte D — Jugar**

10. Coloca entrada (jugador + puerta) y salida usando paredes libres de obstáculos; la salida
    debe caer en la pared más baja del último tile.
11. Añade la colisión jugador–salida con `room_restart()` y juega hasta el final: debe generarse
    un dungeon nuevo.
12. Activa el espejado 50/50 con `room_loader.mirror()` y corrige la posición de aparición
    sumando el ancho de la sala; comprueba que el jugador sigue apareciendo dentro del dungeon.

**Reto extra (el que deja el presentador):** cambia las dimensiones a un dungeon **no cuadrado**
(3 × 5, por ejemplo), luego invierte la dirección del camino para que progrese **de arriba abajo
en horizontal** (columna izquierda → derecha), y por último prueba una variante *top-down* con
laberinto. Anota qué partes del algoritmo dependían de la dirección vertical y cuáles no.