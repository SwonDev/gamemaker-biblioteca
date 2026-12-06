# 46 · DragoniteSpam — Structs en GameMaker

> **Serie:** Getting Started with GameMaker — DragoniteSpam
> **Anterior en el canal:** *Introducción a las matrices* (capítulo 45 de esta biblioteca)

| | |
|---|---|
| **Canal** | DragoniteSpam (Michael) |
| **URL** | <https://www.youtube.com/watch?v=FUSrE2GPMbs> |
| **Duración** | 26 min 37 s |
| **Publicado** | 27 de octubre de 2026 |
| **Nivel** | Principiante |
| **Motor** | GameMaker LTS 2026 |
| **Código GML** | literal de struct (`{ nombre: valor }`), operador de punto (`.`), sentencia `with`, funciones `variable_clone()`, `show_message()` |

> `struct` y `with` son **sintaxis del lenguaje**, no funciones: no aparecen en el índice
> de símbolos de 3 486 entradas (derivado del `GmlSpec.xml` del runtime 2026.0.0.23). Todo
> lo demás que se cita aquí está verificado en ese índice.

Vídeo en el que el autor («me gusta los magos, los dragones y hacer juegos») cumple una
promesa que llevaba desde que empezó la serie: hablar de **structs**. Son «extremadamente
útiles»: en esencia, una forma de **organizar datos** dentro del juego y de manejarlos más
fácilmente. Sería, según él, el primero de «probablemente muchos» vídeos sobre el tema.

## Índice de contenido

1. Qué es un struct
2. Variables locales y de instancia (el punto de partida)
3. Definir un struct: llaves, dos puntos y comas
4. Acceder con el operador de punto; struct frente a instancia
5. Refactorizar el disfraz (y el truco de Alt + arrastrar)
6. Dato histórico: los structs llegaron en 2020
7. Puntos y vectores: la X y la Y de un struct NO son integradas
8. Pasado por valor vs pasado por referencia
9. Por qué se pasa por referencia (rendimiento e intención)
10. `variable_clone()`: copiar a propósito
11. Devolver structs desde funciones
12. Pasar un struct como argumento
13. Parámetros: `create_point(px, py)`
14. El atajo «nombre: nombre»
15. Cierre

---

## 1. Qué es un struct

El ejemplo de arranque del vídeo es un proyecto tonto y simple que el autor hizo un par de
semanas antes: caminas sobre unas caritas sonrientes amarillas e **inexplicables** que
empiezan a girar en círculos. Entre ellas hay un pato mago cuyo **disfraz** (sombrero,
bastón, alas…) se alternará a lo largo del vídeo.

> Sobre la palabra: «struct» es de esas que **dejan de sonar a palabra real** porque las
> oyes tanto. Viene del mismo sentido que *structure* o *construct*: es una forma de
> **estructurar** tus datos.

En lenguajes de bajo nivel como C y C++ los structs son más rígidos y menos flexibles.
Los de GameMaker, dice el autor, son «bastante sueltos y algo ‘a mano’»; se parecen mucho
más a **los objetos de JavaScript** si ya trabajas con ellos.

> El autor confiesa el porqué del nombre del struct del ejemplo: pensó en llamarlo
> `appearance`, pero «no iba a pasar el tiempo suficientes escribiéndolo»; acabó siendo
> `dress_up` (disfraz).

---

## 2. Variables locales y de instancia (el punto de partida)

Antes de los structs, el vídeo repasa lo que ya deberías conocer:

- **Variable local**: se evapora al terminar el script o el evento de GameMaker donde
  ejecutas el código.
- **Variable de instancia**: se queda y es accesible mientras ejecutes código en el alcance
  de una instancia.

> Regla de GML: si usas una variable que **no** es local, GameMaker asume que es una
> variable de instancia y la trata como tal: la enganchas a una instancia del objeto y la
> puedes leer cuando haces referencia a esa instancia.

Las instancias también se pueden tocar desde fuera con la sentencia `with` (vista un par de
semanas antes en la serie):

```gml
// Ejecuta código dentro del alcance de OTRA instancia:
with (obj_duck) image_angle += rotacion;
```

Y lo mismo se puede hacer con el operador de punto sobre la instancia ajena:

```gml
otro.image_angle += rotacion;   // misma idea, vía punto
```

> «Las instancias de GameMaker son, como el 90 %, un surtido suelto de variables»: las tuyas
> (`has_hat`, `has_staff`…) más unas dos docenas de integradas — `x`, `y`, `depth`,
> `image_xscale`, `image_yscale`, `image_angle` para girar, y un montón más que el autor no
> recita —. Además tienen **eventos**: bloques de código que se ejecutan cuando se cumplen
> condiciones (cada fotograma, al dibujarse, los de entrada, `game_start`, `game_end`,
> `room_start`, `room_end`…).

A veces quieres agrupar un conjunto de variables relacionadas de forma **más sofisticada**
que listarlas sueltas en el Create event. Ahí entran los structs.

---

## 3. Definir un struct: llaves, dos puntos y comas

Se crea con un par de llaves, y dentro las variables se definen con **dos puntos** y se
separan con **comas** — una notación tomada de JSON (JavaScript Object Notation):

```gml
// Create event del pato: el struct del disfraz
dress_up = {
    has_hat: false,
    has_staff: false,
    sprite_hat: spr_disfraz_0,      // handles de sprite; el vídeo usa nombres propios
    sprite_staff: spr_disfraz_0,
    sprite_staff_wing: spr_disfraz_0
};
```

> **⚠️ Cuidado con la notación.** Fuera de un struct, las variables se definen con `=` y
> punto y coma (`has_hat = false;`). **Dentro**, con dos puntos: si escribes
> `has_hat = false;` dentro de las llaves, Feather (el IntelliSense de GameMaker) marca
> **líneas rojas** y el juego no funciona.

Dos matices del autor:

- Al final de la **última** definición puedes dejar una **coma colgante** o saltártela: no
  da error, pero «parece raro», como terminar una frase en inglés con una coma. Él **no la
  incluye**.
- Dentro puedes definir **tantas variables como quieras**.

---

## 4. Acceder con el operador de punto; struct frente a instancia

Una vez definido, se accede a sus variables con el operador de punto, igual que con las
variables de instancia ajenas:

```gml
// Step event: alternar el disfraz con las teclas de función del vídeo
// (el transcript no fija exactamente cuáles; el patrón de asignación es este)
dress_up.has_hat = true;      // poner el sombrero
dress_up.has_hat = false;     // quitárselo
dress_up.has_staff = true;    // poner el bastón
dress_up.has_staff = false;   // quitárselo
```

> Salvo la notación de definición (ese JSON raro), puedes usar un struct **casi igual que
> una instancia**. La única diferencia que importa: **los structs no tienen eventos de
> objeto**. No tienen Step event ni Draw event; existen solo como **colección de variables**.

Desde ahí puedes organizar los datos «como te apetezca».

---

## 5. Refactorizar el disfraz (y el truco de Alt + arrastrar)

Como las variables ya **no viven** en el Create event, todos los sitios que las leían
deben anteponer `dress_up.` — sobre todo los sprites (`sprite_hat`, `sprite_staff`,
`sprite_staff_wing`) del Draw event.

> **Truco de editor** (el autor recibe preguntas por él cada vez): mantén **Alt** y haz
> clic y arrastra para hacer una **selección rectangular** y editar varias líneas a la vez.
> Muy cómodo para refactorizar: añadir el prefijo a muchas líneas en un solo gesto.

Con los prefijos puestos, el juego funciona **exactamente igual** que antes: te pones el
sombrero y el bastón, y todo se dibuja igual. La diferencia es puramente organizativa: las
variables del disfraz viven ahora **juntas dentro de un struct** en vez de como surtido
suelto en el Create event. «Como herramienta puramente organizativa, los structs son
bastante molenos.»

---

## 6. Dato histórico: los structs llegaron en 2020

> «Créelo o no, los structs son una adición **bastante reciente** a GML: se añadieron
> oficialmente a GameMaker en **2020**.»

No fue ayer, pero sí unos **21 años** de vida del motor. Antes «se sobrevivía»: los juegos
pre-2020 llevaban montones de variables sueltas por el Create event con **nombres largos y
prefijados** para que se supiera qué iba con qué. «No era lo peor que me ha tocado lidiar
en un lenguaje de programación, pero desde luego prefiero tener structs para ese tipo de
cosa hoy.»

---

## 7. Puntos y vectores: la X y la Y de un struct NO son integradas

El autor cierra el proyecto del disfraz y crea uno nuevo en blanco, *struct extra stuff*,
con un simple script: «sin el juego delante es más fácil hablar de los detalles». El
ejemplo extremadamente común: un **objeto punto** o **vector 2D**:

```gml
var _puntos = { x: 10, y: 15 };

show_message(_puntos.x);   // muestra 10
_puntos.x = 100;
show_message(_puntos.x);   // muestra 100
```

> **⚠️ Detalle que engaña:** en un struct, `x` e `y` se pintan **siempre en verde**, como
> si fueran integradas. **No lo son.** En una instancia de GameMaker `x`, `y` y compañía sí
> son variables integradas (y por eso se resaltan). Dentro de un struct no hay nada
> integrado detrás de esos nombres: «es un poco molesto, porque hace que la gente crea que
> aquí pasa algo que no pasa».

---

## 8. Pasado por valor vs pasado por referencia

Lo interesante llega al asignar el struct **entero** a otra variable:

```gml
// Los primitivos (números, cadenas…) se pasan POR VALOR:
var _valor = _puntos.x;    // copia del 100
_valor = 42;
show_message(_valor);      // 42
show_message(_puntos.x);   // sigue 100: el original NO se toca
```

> Nada raro: la mayoría asume que los números se comportan así. Al asignarlos, **se copia
> el valor**; no guardas una referencia al original como con punteros en C.

Los structs, en cambio, se pasan **por referencia**:

```gml
// Los structs se pasan POR REFERENCIA:
var _copia = _puntos;      // NO se clona: misma estructura en memoria
_copia.x = 1337;
show_message(_copia.x);    // 1337
show_message(_puntos.x);   // ¡1337 también! Los dos apuntan al MISMO struct
```

> Internamente, la variable guarda una **dirección en la memoria** del ordenador, y ahí es
> donde vive el struct con su X, su Y y lo que hayas definido. Al asignar un struct a otra
> variable **no se copian los contenidos ni se crea una copia nueva**: solo se guarda la
> referencia al puntero.

> El autor avisa de que esto **suele sorprender a casi nadie**, pero «la gente se mete en
> problemas de vez en cuando» con ello: conviene aprenderlo pronto, «para no chocar de
> frente a mitad de un proyecto».

---

## 9. Por qué se pasa por referencia (rendimiento e intención)

Dos razones, dice el autor:

1. **Rendimiento.** Copiar un struct grande y clonarlo cada vez que lo asignas puede ser
   caro. Su aviso estándar: eso **no** significa que todas las operaciones de memoria de
   GameMaker sean «atrozmente caras», pero si dejas que se desmadre — un struct con cientos
   de variables copado cientos o miles de veces **por fotograma** — «acabarás teniendo
   problemas».
2. **Intención** (posiblemente más importante): **es lo que normalmente quieres**. Si un
   struct representa la posición de un objeto y lo pasas a otra variable o función, casi
   seguro **no** quieres una copia independiente: quieres la referencia al original. Si
   copias y modificas la copia esperando que el jugador se mueva, «el jugador simplemente
   no se va a mover».

---

## 10. `variable_clone()`: copiar a propósito

Si quieres copiar un struct **a propósito**, existe la función `variable_clone()`: hace una
duplicación explícita y ambas variables dejan de referenciar el mismo struct.

```gml
var _copia = variable_clone(_puntos);   // copia real de todos los datos
_copia.x = 1337;
show_message(_puntos.x);                // 10: la original intacta
```

Firma verificada en el runtime 2026.0.0.23: `variable_clone(value, [depth])`.

> **Opinión del autor, con datos de su propia carrera:** «¿con qué frecuencia uso la copia
> explícita en mi trabajo? **Casi nunca.**» Quizá «de vez en cuando» si quiere duplicar un
> valor del archivo de guardado del jugador o algún caso bastante oscuro. En «prácticamente
> todos los casos, en todos los juegos en los que he trabajado, **pasado por referencia es
> lo que de verdad quieres**».

---

## 11. Devolver structs desde funciones

No es nada nuevo, pero el autor quiere señalarlo porque **sale bastante a menudo**: puedes
crear structs y **devolverlos desde funciones**.

```gml
function create_point()
{
    var _punto = { x: 10, y: 16 };   // la Y «subida a 16 por generosidad»
    return _punto;
    // También puedes devolver el struct directamente:
    // return { x: 10, y: 16 };
}

var _punto = create_point();
show_message(_punto.x);   // se comporta igual que si lo crearas fuera
```

---

## 12. Pasar un struct como argumento

También puedes pasar un struct **como parámetro** a una función:

```gml
function move_point(puntos)
{
    puntos.x += 10;
    puntos.y += 10;
}

move_point(_punto);       // mueve el struct que le pasas
show_message(_punto.x);   // 20 si empezó en 10
```

> Nota del autor en directo: se equivoca al escribir el `+=` (una línea roja que no se iba)
> y lo corrige. Y bromea con que «point» también «deja de parecer palabra real» por cuanto
> lo ha tenido que escribir ahí.

«Probablemente nada que sorprenda demasiado, pero definitivamente sigue siendo útil.»

---

## 13. Parámetros: `create_point(px, py)`

En vez de hardcodear el 10 y el 16 dentro del struct, puedes **parametrizar** la función:

```gml
function create_point(px, py)
{
    return { x: px, y: py };
}

var _punto = create_point(10, 17);   // la Y «subida a 17» esta vez
```

> Los argumentos pueden ser **expresiones tan complejas como quieras**; no tienen por qué
> ser un único valor, aunque hasta ese momento el autor solo había usado valores sueltos en
> sus structs.

---

## 14. El atajo «nombre: nombre»

¿Y si los argumentos de la función se llaman igual que las variables del struct?

```gml
function create_point(x, y)
{
    return { x: x, y: y };   // ¿algo raro? No: es totalmente válido
}
```

> Visualmente «parece raro», pero **no hay efectos raros**: los dos valores a cada lado de
> los dos puntos son, de hecho, **variables distintas** que casualmente comparten nombre.
> No hay «efectos secundarios raros por crear una variable con el mismo nombre que ella
> misma dentro de un struct».

De ahí sale un **atajo** útil: si quieres un struct con variables cuyo nombre coincide con
una variable local o un argumento ya definido, puedes escribir directamente `x: x` (o, más
compacto hablado, el par de nombre duplicado).

> **⚠️ Límite:** si esas variables **no existen ya**, no funciona: da error, porque `y` no
> está definida previamente.

> **Observación del autor, no verificada en el índice:** prueba el atajo desde el alcance
> de un objeto (Create event), donde no hay variables locales `x`/`y` pero sí **variables de
> instancia** con esos nombres — y funciona: al no encontrar una local, parece buscar una
> variable de instancia con el mismo nombre. Cree que esto **no funcionaba** cuando la
> notación se introdujo por primera vez en GameMaker, «pero es el tipo de cosa que debería
> funcionar». Tómalo como comentario del autor; el índice de símbolos no acredita
> comportamiento histórico.

> Valor del atajo, según él: «no es algo importante de saber; ni mucho menos es lo más
> importante que saber sobre structs». Pero ahora ya sabes que puedes usarlo.

---

## 15. Cierre

> «Hay un montón más de cosas que puedes hacer con structs, pero esto es todo lo que yo
> considero **lo básico**, lo importante que saber sobre structs de entrada.»

El autor termina recomendando su juego **Wizard Duck** (link a la Steam page abajo en el
vídeo), uno de los títulos en los que trabaja cuando no hace YouTube; hace vídeos de todo
tipo, «desde cosas de principiante hasta cosas raras, esotéricas y complicadas como 3D», y
tiene Patreon para quien quiera contribuir. Agradecimientos a una veintena de mecenas.

---

## Puntos clave

1. Un **struct** agrupa datos relacionados en una sola variable: `{ nombre: valor, ... }`,
   con **dos puntos y comas** (notación tipo JSON), no `=` ni `;`.
2. Dentro de un struct, usar `=` en vez de `:` marca líneas rojas en Feather y rompe el juego.
3. Se accede con el **operador de punto**: `dress_up.has_hat = true`.
4. Los structs **no tienen eventos** (ni Step ni Draw): solo son una colección de variables;
   se usan casi igual que una instancia.
5. **Alt + arrastrar** = selección rectangular para editar varias líneas a la vez.
6. Los structs se añadieron oficialmente en **2020**; antes, nombres largos prefijados en el
   Create event.
7. En un struct, `x`/`y` se pintan en verde pero **no son integradas**; en una instancia sí.
8. Los **primitivos** (números, cadenas) se pasan **por valor**: la copia es independiente.
9. Los **structs** se pasan **por referencia**: asignar a otra variable apunta al **mismo**
   struct; modificar la copia modifica el original.
10. Eso es intencional: rendimiento (no clonar structs grandes por fotograma) e intención
    (casi siempre quieres la referencia al original).
11. **`variable_clone(value, [depth])`** copia de forma explícita; el autor casi nunca la usa.
12. Puedes **devolver** structs desde funciones y **pasarlos como argumento**.
13. Atajo válido: `return { x: x, y: y }` cuando `x` e `y` ya existen (locales, argumentos, o
    de instancia según la observación del autor); si no existen, da error.

---

## Ejercicio propuesto

> **Objetivo:** organizar datos con structs, entender la referencia y practicar los dos
> patrones del vídeo (funciones que devuelven y que reciben structs).

**Parte A — El struct del disfraz**

1. Crea un objeto `obj_duck` con su sprite y en el Create event un struct de disfraz con al
   menos `has_hat: false`, `has_staff: false` y los handles de sus sprites.
2. Alterna `has_hat` y `has_staff` con dos teclas en el Step event usando el operador de
   punto.
3. En el Draw event, dibuja cada sprite **solo** si su flag es `true`, leyendo todo vía
   `dress_up.`
4. Cambia un valor del struct en mitad de la partida y comprueba que se refleja al dibujo.

**Parte B — Valor contra referencia**

5. Crea `var _puntos = { x: 10, y: 15 };` y muestra `_puntos.x` con `show_message()`.
6. Asigna `_puntos.x` a una variable, modifícala y comprueba que el original **no cambia**
   (pasado por valor).
7. Asigna el struct **entero** a otra variable, modifica su `x` y comprueba con dos
   `show_message()` que el original **también cambió** (pasado por referencia). Anota los
   dos valores.
8. Repite el paso 7 con `variable_clone()` y comprueba que ahora la original queda intacta.

**Parte C — Funciones**

9. Escribe `create_point()` que devuelva el struct `{ x: 10, y: 16 }` directamente y úsalo.
10. Parametrízala como `create_point(px, py)` y créala con dos coordenadas distintas;
    comprueba los valores.
11. Escribe `move_point(puntos)` que sume `+10` a x e y, pásale tu struct y verifica el
    resultado con `show_message()`.

**Parte D — Para pensar**

12. Prueba el atajo `return { x: x, y: y }` con argumentos `x` e `y`; luego quita los
    argumentos y comprueba el error por variable no definida.
13. Desde un Create event de objeto (sin locales `x`/`y`), prueba el atajo y anota si usa la
    variable de instancia con ese nombre (la observación del autor de la sección 14).
14. Pregúntate: ¿qué grupos de datos de tu juego futuro caben en un struct (un jugador con
    estadísticas, una partícula, un punto de guardado)? Esa es la pregunta que este vídeo
    responde.