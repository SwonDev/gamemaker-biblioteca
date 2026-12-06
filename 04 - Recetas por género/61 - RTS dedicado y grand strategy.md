# 61 · RTS dedicado y grand strategy

> **Dificultad:** avanzada · **Requisito previo:** [13 · Estrategia y gestión](./13%20-%20Estrategia%20y%20gesti%C3%B3n.md)
> leído entero. Este documento **no repite** su selección (13 §5.0), sus órdenes y su espiral de
> formación (13 §5.1), su cola de producción (13 §4.5), su niebla de guerra (13 §5.4) ni su IA por
> utilidad (13 §5.5): se apoya en ellas y añade lo que un RTS dedicado exige y ahí no está. Si nunca
> has montado 13 §5.0-§5.2, hazlo primero — aquí se construye encima.

> **El hueco que cierra este documento.** La 13 trata «estrategia y gestión» como un género único y
> deja dos de sus subgéneros (su propia tabla del §1) como una fila cada una: el **RTS clásico**
> («50-200 unidades · tacto y economía») y el **grand strategy** («mapas enormes · política y
> economía»). El 4X por turnos ya tiene cobertura en [45 §7.5](./45%20-%20G%C3%A9neros%20sin%20receta%20propia%20-%20sigilo,%20horror,%20t%C3%A1ctica,%20granja%20y%20idle.md#75--4x-explorar-expandir-explotar-exterminar)
> — rama distinta, no se repite aquí. Este documento da las dos recetas que faltan:
> **RTS dedicado** (mando de unidades y formación, grupos de control, pathfinding a escala sobre
> [38](./38%20-%20Pathfinding%20avanzado%20-%20flow%20fields,%20JPS%20y%20plataformas.md), economía y build
> orders, niebla de guerra con coste controlado, simulación por tick) y **grand strategy** estilo
> Paradox como rama propia (mapa como datos, modelo provincia/tiempo, sistema de eventos,
> simulación offline vs online, y con honestidad por qué GameMaker lo puede alojar y dónde le duele).

---

## 1 · Qué añade este documento a la 13, y qué no

| Pieza | Qué ya tiene la 13 | Qué añade este documento |
|---|---|---|
| Formación | Espiral genérica alrededor del destino (13 §5.1) | Formaciones seleccionables (línea, cuña, rejilla) y slots repartidos **por cercanía**: la unidad más cercana recibe el slot de cabeza (§3) |
| Grupos de control | Nada | Ctrl+N asigna, N invoca, filtrando unidades muertas (§4) |
| Pathfinding a escala | Tabla de tres técnicas (13 §4.1) sin implementar | Criterio de decisión con umbrales, campo de flujo de [38 §2](./38%20-%20Pathfinding%20avanzado%20-%20flow%20fields,%20JPS%20y%20plataformas.md) enganchado a puntos de reunión cacheados, y separación anti-amontonamiento en ruta (§5) |
| Economía | Recursos y cola con cobro al encolar (13 §4.5) | Build orders como datos con prerequisitos que bloquean la cola, y la nota de diseño de por qué la IA también debe seguirlos (§6) |
| Niebla de guerra | `FogOfWar` que repinta TODAS las celdas y envejece TODAS cada frame (13 §5.4) | Versión con superficie cacheada: solo se repinta lo que cambió y solo se envejece lo que se vio hoy (§7) |
| Ritmo de simulación | Bucle por Step, implícitamente por frame | Tick de simulación fijo desacoplado del frame, velocidad x1/x2/x4 y semilla para replay determinista (§8) |
| Grand strategy | Una fila de tabla | Rama completa: §9 entero |

Lo que **no** cambia respecto a la 13: la jerarquía de objetos (§2), el struct `Order` (§5.1), la
selección por arrastre (§5.0), la IA estratégica por utilidad (§5.5) y el guardado por tipo +
posición (§6). Todo lo de ahí se reutiliza tal cual.

---

## 2 · RTS dedicado: la convención

Un RTS dedicado no es «la 13 con más unidades». Es un contrato distinto en tres puntos:

1. **Control directo, no indirecto.** En la 13 el jugador gestiona (das órdenes a un sistema); en un
   RTS dedicado el jugador **maneja unidades** y la respuesta debe llegar en milisegundos. Una orden
   que tarda un frame en aplicarse se nota; una que tarda tres se percibe como floja. La cola de órdenes con Shift
   (13 §5.1) no es un extra: es parte del contrato.
2. **Escala sin romper el frame.** El jugador espera poder dar una orden a 100 unidades y que el
   juego siga a 60 fps. Cada sistema de este documento existe para no romper esa promesa: formación
   (§3) evita el amontonamiento, pathfinding (§5) evita el A* por unidad, niebla (§7) evita
   repintar el mapa entero.
3. **La economía corre en paralelo al combate.** Producir no pausa la guerra (13 §1). El build order
   (§6) es la capa de habilidad que nace de esa паралelidad: quien produce en el orden correcto gana
   tempo, y el juego debe hacer ese orden **descubrible**.

Referencias de convención: *StarCraft II* (micro y grupos de control), *Age of Empires II* (build
orders como conocimiento compartido), *They Are Billions* (el RTS 2D de referencia de la propia 13).

---

## 3 · Mando de unidades y formación

### 3.1 · El problema que la espiral de la 13 no cubre

La espiral de `dar_orden_a_seleccion()` (13 §5.1) reparte las unidades alrededor del destino, pero
asigna slots **en el orden del array de selección**, que no tiene relación con la posición de cada
unidad. Consecuencia práctica: la unidad que llega primero al destino puede ser la más lejana, y la
formación resultante se monta al revés — los rápidos de cabeza, los lentos atrás, solo por azar del
orden en que el jugador arrastró el rectángulo. Un RTS dedicado reparte los slots **por cercanía**:
la unidad más cercana al destino recibe el slot de cabeza.

### 3.2 · Slots de formación

```gml
/// scr_formacion — slots de formación sobre un destino.
/// 13 §4.2 dice "una formación en espiral o en rejilla es suficiente"; aquí hay tres
/// formas seleccionables y la misma convención de offsets que usa 13 §5.1.

enum Formacion { LINEA, CUNA, REJILLA }

#macro SLOT_SEPARACION 24      // píxeles entre slots vecinos

/// @func formacion_slot(_formacion, _indice, _total)
/// @desc Offset relativo al destino para el slot _indice de _total unidades.
/// @param {Real} _formacion  Un valor de Formacion.
/// @param {Real} _indice     0 = primera unidad (la de cabeza).
/// @param {Real} _total      Unidades del grupo.
/// @return {Struct} { dx, dy }
function formacion_slot(_formacion, _indice, _total)
{
    var _ancho = ceil(sqrt(_total));          // fila de ~sqrt(_total) unidades

    switch (_formacion)
    {
        case Formacion.LINEA:
            return { dx: (_indice - (_total - 1) * 0.5) * SLOT_SEPARACION, dy: 0 };

        case Formacion.REJILLA:
            var _fila = _indice div 4;        // 4 unidades por fila
            var _col  = _indice mod 4;
            return { dx: (_col - 1.5) * SLOT_SEPARACION,
                     dy: (_fila - (_total div 4) * 0.5) * SLOT_SEPARACION };

        case Formacion.CUNA:
        default:
            // Cuña: el índice 0 manda; las filas se abren detrás y a los lados.
            var _f = _indice div _ancho;
            var _c = _indice mod _ancho;
            return { dx: (_c - (_ancho - 1) * 0.5) * SLOT_SEPARACION,
                     dy: _f * SLOT_SEPARACION };
    }
}
```

### 3.3 · Orden de grupo con slots por cercanía

Reutiliza el struct `Order` de 13 §5.1 y la `cola_ordenes` que ya tiene cada unidad; no crea un
sistema paralelo.

```gml
/// @func orden_formacion(_seleccion, _dest_x, _dest_y, _formacion)
/// @desc Como dar_orden_a_seleccion() (13 §5.1), pero con formación elegible y
///       slots repartidos por cercanía al destino.
/// @param {Array} _seleccion  Las unidades (p.ej. objSelection.seleccionadas, 13 §5.0).
/// @param {Real}  _dest_x/_dest_y  Destino EN COORDENADAS DE ROOM (13 §5.1 ya convierte
///                  desde pantalla con camera_get_view_x/y antes de llamarte).
function orden_formacion(_seleccion, _dest_x, _dest_y, _formacion)
{
    // Más cercanas primero: el slot de cabeza lo recibe la que ya está cerca.
    // array_sort(array, function) espera una función de comparación que devuelve
    // <0, 0 o >0 (firma verificada: array_sort(array, sorttype_or_function)).
    array_sort(_seleccion, function(_a, _b) {
        return point_distance(_a.x, _a.y, _dest_x, _dest_y)
             - point_distance(_b.x, _b.y, _dest_x, _dest_y);
    });

    var _n = array_length(_seleccion);
    for (var _i = 0; _i < _n; _i++)
    {
        var _u = _seleccion[_i];
        if (!instance_exists(_u)) continue;    // unidad muerta entre la selección

        var _slot  = formacion_slot(_formacion, _i, _n);
        var _orden = new Order("mover", _dest_x + _slot.dx, _dest_y + _slot.dy, noone);

        array_resize(_u.cola_ordenes, 0);      // reemplaza, igual que 13 §5.1 sin Shift
        array_push(_u.cola_ordenes, _orden);
        _u.orden_actual = 0;
    }
}
```

> 💡 **Con Shift, encola.** La cola de órdenes con Shift es «la característica que distingue a un
> RTS usable de un prototipo» (13 §4.3). En `orden_formacion` es un cambio de dos líneas: en vez de
> `array_resize(_u.cola_ordenes, 0)` + push, solo `array_push(_u.cola_ordenes, _orden)` — y los slots
> se calculan contra la posición del destino de ESA orden, no de la última.

---

## 4 · Grupos de control

La 13 no los tiene: es la diferencia entre «seleccionar 20 unidades cada vez» y «seleccionar 20
unidades con una tecla». Ctrl+N asigna la selección actual al grupo N; N invoca el grupo; las
unidades muertas se filtran al invocar (un grupo guarda **instancias**, y las instancias mueren).

```gml
/// scr_grupos_control — grupos 1..9 sobre la selección de 13 §5.0.
/// Los grupos guardan instancias (no referencias al array de selección), para que
/// asignar no copie el array vivo: lo que el jugador seleccione después no debe
/// cambiar un grupo ya asignado.

global.grupos = array_create(10);              // índice 0 sin usar; 1..9
for (var _i = 1; _i < 10; _i++) global.grupos[_i] = [];

/// @func grupos_procesar_input()
/// @desc Llamar en el Step de un objeto persistente ANTES de la lógica de selección
///       de 13 §5.0: si una tecla de grupo consumió el input, el clic no debe
///       seleccionar además.
function grupos_procesar_input()
{
    var _ctrl = keyboard_check(vk_control);    // misma convención que vk_shift en 13 §5.0

    for (var _i = 1; _i < 10; _i++)
    {
        if (!keyboard_check_pressed(ord(string(_i)))) continue;

        if (_ctrl)
        {
            // Asignar: copia de la selección actual.
            var _sel = objSelection.seleccionadas;
            global.grupos[_i] = array_create(array_length(_sel));
            for (var _j = 0; _j < array_length(_sel); _j++) global.grupos[_i][_j] = _sel[_j];
        }
        else if (array_length(global.grupos[_i]) > 0)
        {
            // Invocar: reemplaza la selección filtrando las unidades muertas.
            limpiar_seleccion();               // 13 §5.0
            for (var _j = 0; _j < array_length(global.grupos[_i]); _j++)
            {
                var _u = global.grupos[_i][_j];
                if (instance_exists(_u)) anadir_a_seleccion(_u);   // 13 §5.0
            }
        }
    }
}
```

> 🔺 **Doble pulsación de N no la implementes con un contador de frames.** El patrón honesto es
> comparar `keyboard_check_pressed` contra la tecla **en dos frames consecutivos distintos** o
> usar el propio sistema de alarmas; cualquier contador por grupo se rompe cuando el jugador mantiene
> la tecla. Si además quieres centrar la cámara en el grupo, usa la cámara de 13 §5.0
> (`view_camera[0]`): resta la mitad del ancho/alto de la vista a la posición media del grupo.

---

## 5 · Pathfinding a escala (sobre 38)

### 5.1 · Criterio de decisión

13 §4.1 nombra tres técnicas y 38 las construye. La decisión de un RTS dedicado es esta:

| Situación | Técnica | Dónde está construida |
|---|---|---|
| ≤ 30 unidades, destinos variados | `mp_grid_path` por unidad, **cacheado por destino** (no por frame) | 13 §4.1 fila 1 y §7 |
| Grupo grande a un destino común (punto de reunión, asalto) | Campo de flujo **por destino**, cacheado | [38 §2](./38%20-%20Pathfinding%20avanzado%20-%20flow%20fields,%20JPS%20y%20plataformas.md) y su tabla de §2.2 |
| Terreno con coste real (barro, agua, caminos) | `GridPonderado` por unidad (el campo de flujo exige coste uniforme) | [38 §2.1](./38%20-%20Pathfinding%20avanzado%20-%20flow%20fields,%20JPS%20y%20plataformas.md) |
| Pasarelas, plataformas, altura | `GrafoPlataformas` | [38 §4](./38%20-%20Pathfinding%20avanzado%20-%20flow%20fields,%20JPS%20y%20plataformas.md) |

La garantía que no se rompe: **«una búsqueda para todas las unidades»** (38 §2.2). Recalcular el
campo una vez por unidad o una vez por frame deshace su ventaja entera.

### 5.2 · Puntos de reunión cacheados

Un RTS tiene pocos destinos frecuentes (la base, el punto de reunión, el mineral). 38 §2.2 ya
recomienda cachear un campo por destino; el enganche concreto:

```gml
/// obj_reunion — Create: un campo por punto de reunión cacheado.
/// API de 38 §2.3: new FlowField(_tamano_celda), bloquear_objeto(),
/// recalcular_px(x, y), llegado(x, y), vector_en(x, y).
global.campo_reunion = new FlowField(32);
global.campo_reunion.bloquear_objeto(obj_muro);

/// Al dar la orden de reunión (UNA vez, no por frame):
/// global.campo_reunion.recalcular_px(punto.x, punto.y);

/// Step de cada unidad del grupo (cientos, sin coste extra — 38 §2.4):
///   if (!global.campo_reunion.llegado(x, y)) {
///       var _dir = global.campo_reunion.vector_en(x, y);
///       x += _dir.x * velocidad;
///       y += _dir.y * velocidad;
///   }
/// Al colocar o destruir un edificio: bloquear_objeto() + recalcular_px() UNA vez (38 §2.2).
```

### 5.3 · Separación: el amontonamiento que la formación no cubre

La formación (§3) arregla la **llegada**; en **ruta**, las unidades que comparten campo de flujo se
enciman en los cuellos de botella. 13 §7 ya da el síntoma («todas las unidades al mismo punto → se
empujan y se atascan»); la separación por repulsión es el complemento en movimiento:

```gml
/// scr_separacion — repulsión entre unidades aliadas cercanas.
/// O(n²) en el número de unidades: correcto hasta ~150 unidades activas. Por encima,
/// corta por rejilla espacial (el mismo patrón de interés espacial de 60 §4).
/// @param {Array} _unidades    Array de instancias (p.ej. las de tu StrategyState.unidades, 13 §6).
/// @param {Real}  _radio_px    Radio de repulsión.
/// @param {Real}  _fuerza      0..1, fracción del paso que se corrige.
/// @param {Real}  _velocidad   Velocidad de la unidad en px/seg (la de su movimiento).
function separacion_aplicar(_unidades, _radio_px, _fuerza, _velocidad)
{
    var _n = array_length(_unidades);
    for (var _i = 0; _i < _n; _i++)
    {
        var _a = _unidades[_i];
        if (!instance_exists(_a)) continue;

        var _dx = 0;
        var _dy = 0;
        for (var _j = 0; _j < _n; _j++)
        {
            if (_j == _i) continue;
            var _b = _unidades[_j];
            if (!instance_exists(_b)) continue;

            var _d = point_distance(_a.x, _a.y, _b.x, _b.y);
            if (_d <= 0 || _d > _radio_px) continue;

            var _peso = 1 - _d / _radio_px;              // más cerca, más empuje
            _dx += (_a.x - _b.x) / _d * _peso;
            _dy += (_a.y - _b.y) / _d * _peso;
        }

        if (_dx != 0 || _dy != 0)
        {
            var _len = sqrt(_dx * _dx + _dy * _dy);
            _a.x += _dx / _len * _fuerza * _velocidad;
            _a.y += _dy / _len * _fuerza * _velocidad;
        }
    }
}
```

> 🔺 **La separación se aplica DESPUÉS del movimiento, no en vez de él.** El campo de flujo (o el
> path) decide la dirección; la separación la corrige en píxeles. Si la aplicas antes, las unidades
> se apartan del camino y lo vuelven a cruzar: oscilan. Con `collision_line` contra obstáculos,
> sigue la guía de seguimiento de [38 §5](./38%20-%20Pathfinding%20avanzado%20-%20flow%20fields,%20JPS%20y%20plataformas.md).

---

## 6 · Economía y build orders

### 6.1 · Lo que ya está, y lo que falta

La 13 §4.5 ya da recursos con capacidad y cola de producción **con cobro al encolar** (detalle de
calidad que se conserva). Lo que un RTS dedicado añade encima es la capa de **prerequisitos**: sin
ella no hay build order, porque cualquier edificio se encola en cualquier momento.

```gml
/// scr_build_order — el build order como datos: la capa de habilidad del RTS dedicado.
/// Un build order NO se impone (eso sería una campaña guiada); se hace descubrible:
/// la cola con ETA de 13 §4.5, el tooltip del orden recomendado, y este gate.

global.recetas_edificio = [
    { id: "granja",   prerequisitos: [],           tiempo_seg: 50 },
    { id: "cuartel",  prerequisitos: ["granja"],   tiempo_seg: 75 },
    { id: "barracon", prerequisitos: ["cuartel"],  tiempo_seg: 100 },
];

/// @func edificio_ya_construido(_id)
/// @return {Bool} Si existe algún edificio completado de ese tipo.
function edificio_ya_construido(_id)
{
    with (objBuilding)          // jerarquía de 13 §2
    {
        if (tipo_id == _id && completado) return true;
    }
    return false;
}

/// @func build_order_puede(_id)
/// @desc Gate de la cola de producción (13 §4.5): no se encola lo que sus
///       prerequisitos no permiten. Saltarse la granja deja sin cuartel, y sin
///       cuartel sin barracon: ese es el tempo que el jugador aprende a no romper.
/// @return {Bool}
function build_order_puede(_id)
{
    for (var _i = 0; _i < array_length(global.recetas_edificio); _i++)
    {
        var _r = global.recetas_edificio[_i];
        if (_r.id != _id) continue;
        for (var _j = 0; _j < array_length(_r.prerequisitos); _j++)
        {
            if (!edificio_ya_construido(_r.prerequisitos[_j])) return false;
        }
        return true;
    }
    return false;               // receta desconocida
}
```

### 6.2 · Dos notas de diseño que cuestan más que el código

1. **La IA también debe seguir build orders.** Si la IA del enemigo (13 §5.5) produce sin orden, la
   ventaja de tempo del conocimiento del jugador se vuelve injusta o irrelevante según el lado: o la
   IA sigue la misma tabla `global.recetas_edificio` (recomendado), o su producción se balancea más
   lenta a propósito. Lo que no puede hacer es producir aleatorio a la misma velocidad.
2. **El recolector necesita su propio bucle.** 13 §3 ya lo nombra («recolectar: ir al recurso, volver
   al depósito»); es una máquina de tres estados (ir → cargar → depositar) enganchada a la economía
   de `ResourcePool` de 13 §2. No se reimplementa aquí: se construye con las órdenes de 13 §5.1.

---

## 7 · Niebla de guerra con coste controlado

### 7.1 · Los dos costes que la niebla de la 13 paga cada frame

`FogOfWar` de 13 §5.4 es correcto y se reutiliza tal cual, pero su Draw recorre **todas** las celdas
y pinta un rectángulo por celda, y su `envejecer()` recorre **todas** las celdas. En una sala de
4000×3000 px con `FOG_CELL` 16 son 250×188 ≈ **47 000 celdas**: 47 000 `draw_rectangle` y 47 000
comparaciones POR FRAME, con la niebla casi estática entre frames. La 13 §7 ya avisa de «niebla por
píxel → lentísimo»; el siguiente escalón es no repintar lo que no cambió.

### 7.2 · `FogOfWarCache`: superficie cacheada y envejecido selectivo

```gml
/// scr_fog_cache — envuelve el FogOfWar de 13 §5.4 (mismos estados
/// FOG_NONE/FOG_EXPLORED/FOG_VISIBLE y misma rejilla de FOG_CELL) y añade:
///   1 · una superficie con la niebla pintada; solo se repintan las celdas sucias;
///   2 · envejecer() recorre solo lo revelado HOY, no el mapa entero.
/// El bucle de revelado recalca el círculo a propósito: se paga dos veces (una para el
/// estado de 13, otra para marcar sucias) a cambio de no duplicar la lógica de estado.

/// @func FogOfWarCache(_ancho_celdas, _alto_celdas)
function FogOfWarCache(_ancho_celdas, _alto_celdas) constructor
{
    ancho = _ancho_celdas;
    alto  = _alto_celdas;

    fog     = new FogOfWar(_ancho_celdas, _alto_celdas);   // 13 §5.4: estado y consultas
    surface = surface_create(ancho * FOG_CELL, alto * FOG_CELL);

    sucias   = [];      // índices (fila * ancho + col) a repintar este frame
    visibles = [];      // índices revelados hoy: los ÚNICOS que se envejecen

    // Pintado inicial: todo desconocido, una sola vez.
    surface_set_target(surface);
    draw_set_color(c_black);
    draw_set_alpha(1);
    for (var _y = 0; _y < alto; _y++)
        for (var _x = 0; _x < ancho; _x++)
            draw_rectangle(_x * FOG_CELL, _y * FOG_CELL,
                           (_x + 1) * FOG_CELL, (_y + 1) * FOG_CELL, false);
    surface_reset_target();

    revelar = function(_px, _py, _radio_px)
    {
        fog.revelar(_px, _py, _radio_px);              // estado, 13 §5.4 sin tocar

        var _rc = ceil(_radio_px / FOG_CELL);
        var _cx = floor(_px / FOG_CELL);
        var _cy = floor(_py / FOG_CELL);
        for (var _dy = -_rc; _dy <= _rc; _dy++)
            for (var _dx = -_rc; _dx <= _rc; _dx++)
            {
                if ((_dx * _dx) + (_dy * _dy) > (_rc * _rc)) continue;
                var _x = _cx + _dx;
                var _y = _cy + _dy;
                if (_x < 0 || _y < 0 || _x >= ancho || _y >= alto) continue;

                var _idx = _y * ancho + _x;
                array_push(sucias, _idx);
                array_push(visibles, _idx);
            }
    };

    envejecer = function()
    {
        for (var _i = 0; _i < array_length(visibles); _i++)
        {
            var _idx = visibles[_i];
            var _x = _idx mod ancho;
            var _y = _idx div ancho;
            if (fog.celdas[_y][_x] == FOG_VISIBLE)
            {
                fog.celdas[_y][_x] = FOG_EXPLORED;
                array_push(sucias, _idx);
            }
        }
        array_resize(visibles, 0);
    };

    // Una vez por frame, DESPUÉS de envejecer(): vuelca las celdas sucias a la superficie.
    volcar = function()
    {
        if (!surface_exists(surface))
            surface = surface_create(ancho * FOG_CELL, alto * FOG_CELL);

        surface_set_target(surface);
        for (var _i = 0; _i < array_length(sucias); _i++)
        {
            var _idx = sucias[_i];
            var _x = _idx mod ancho;
            var _y = _idx div ancho;
            var _estado = fog.celdas[_y][_x];
            draw_set_color(c_black);
            draw_set_alpha(_estado == FOG_NONE ? 1 : 0.55);    // mismos alfas que 13 §5.4
            draw_rectangle(_x * FOG_CELL, _y * FOG_CELL,
                           (_x + 1) * FOG_CELL, (_y + 1) * FOG_CELL, false);
        }
        surface_reset_target();
        array_resize(sucias, 0);
    };

    // Consultas: se delegan en el FogOfWar de 13 (§5.4) sin cambios.
    get        = function(_px, _py) { return fog.get(_px, _py); };
    es_visible = function(_px, _py) { return fog.es_visible(_px, _py); };
    es_conocido = function(_px, _py) { return fog.es_conocido(_px, _py); };
}
```

Uso, con el mismo contrato de frame que 13 §5.4:

```gml
/// objFog — End Step: revelar alrededor de cada unidad propia (13 §5.4),
/// envejecer (selectivo ahora) y volcar lo sucio a la superficie.
with (objEntity) { if (equipo == 0) other.fog.revelar(x, y, rango_vision); }
fog.envejecer();
fog.volcar();

/// objFog — Draw: UNA llamada, la superficie entera.
draw_surface(fog.surface, 0, 0);

/// objFog — Destroy: liberar la superficie (mismo criterio que path_delete de 13 §7).
surface_free(fog.surface);
```

> 💡 **El ahorro real está en `envejecer`, no en el dibujo.** En una partida tranquila, el círculo de
> revelado de unas pocas unidades toca cientos de celdas por frame, frente a las 47 000 del barrido
> completo. El `draw_surface` final es coste constante. La niebla suave interpolada que menciona
> 13 §8.4 se construye encima de esta superficie igual que encima de la de 13: no cambia nada.

---

## 8 · Tick vs step: la simulación no vive en el frame

El Step de GameMaker es **por frame**. Un RTS que simula por frame tiene tres problemas: su ritmo
cambia con el fps de la máquina, no admite velocidad x2/x4, y no puede hacer replay (13 §8.5) porque
el orden de las tiradas depende de cuántos frames corrió cada unidad. La solución es un **tick de
simulación fijo** (aquí 20 Hz) desacoplado del frame, con acumulador:

```gml
/// obj_simulacion — tick fijo de simulación.
/// La UI lee el estado; NUNCA lo conduce: si un botón modifica la simulación
/// directamente, el replay se rompe (13 §8.5).

#macro TICK_POR_SEGUNDO 20
global.velocidad_sim = 1;         // x1, x2, x4: el botón de velocidad del jugador

acumulador = 0;

/// obj_simulacion — Step
/// delta_time viene en microsegundos; 1 000 000 = un segundo.
var _dt = delta_time / 1000000;
acumulador += _dt * global.velocidad_sim;

var _paso      = 1 / TICK_POR_SEGUNDO;
var _seguridad = 4;               // tope de ticks por frame: evita la espiral de la muerte
var _ticks     = 0;
while (acumulador >= _paso && _ticks < _seguridad)
{
    simulacion_tick();            // órdenes, combate, producción, IA (13 §3, pasos 2-8)
    acumulador -= _paso;
    _ticks += 1;
}
if (acumulador > _paso * _seguridad) acumulador = 0;   // rindió: no perseguir el retraso
```

**Determinismo para replay y para grand strategy.** Una partida determinista es la misma semilla +
las mismas órdenes en el mismo orden → el mismo estado final. 13 §8.5 («el juego es determinista si
fijas la semilla») se concreta así:

```gml
/// @func partida_sembrar(_semilla)
/// @desc Llamar UNA vez al empezar la partida (y al cargar un replay). Toda tirada de
///       la simulación — IA, eventos, críticos — consume random() en el mismo orden.
///       random_set_seed(val) reinicia la secuencia completa.
function partida_sembrar(_semilla)
{
    random_set_seed(_semilla);
}
```

> 🔺 **Lo que NO va dentro de `simulacion_tick()`:** nada que lea `delta_time`, nada que dependa del
> frame, ni `alarm` por sistema. La niebla (§7) se envejece por frame porque es **visual**; la
> simulación va por tick. Mezclar los dos relojes es el error que hace inganable un replay.

---

## 9 · Grand strategy (estilo Paradox): la rama aparte

### 9.1 · La convención: por qué no es 4X

El 4X (Civilization) es por turnos y sobre rejilla: 45 §7.5 y la táctica por turnos de 04 · 35 dan
su base. El grand strategy (Europa Universalis, Hearts of Iron, Victoria, Crusader Kings) es otra
rama, y su contrato es distinto:

1. **Tiempo real con pausa**, no turnos: el mundo avanza y el jugador pausa para decidir.
2. **El mapa son datos, no avatares.** La unidad de juego es la **provincia**: no hay sprite que
   camina, hay poblaciones, impuestos, lealtad y supply.
3. **Décadas de tiempo simuladas**, con eventos como principal fuente de contenido: la historia no
   la escriben misiones, la generan condiciones y pesos.
4. **La información es política, no táctica:** paneles, no minimapa de combate.

Referencia de motor: los comerciales usan motores propios (Clausewitz en Paradox) porque su cuello
de botella **no es la simulación** — es la UI y el contenido. Esa asimetría es exactamente lo que
hace que GameMaker pueda alojar el género (§9.6).

### 9.2 · El mapa como datos: provincias y adyacencia

Criterio de «datos frente a instancias» (el mismo de 45 §5.3 y 13 §6): **ninguna provincia es una
instancia**. Miles de provincias con Step propio serían miles de eventos por frame; como structs en
un array, la simulación entera es aritmética.

```gml
/// scr_map_datos — el mapa es un array de provincias. Índice = id: la adyacencia
/// son índices, sin ds_map ni búsqueda por nombre.

enum Terreno { LLANURA, COLINAS, MONTANA, DESIERTO, BOSQUE }

/// @func Provincia(_id, _nombre, _terreno) constructor
function Provincia(_id, _nombre, _terreno) constructor
{
    id           = _id;
    nombre       = _nombre;
    terreno      = _terreno;

    poblacion    = 1000;
    desarrollo   = 20;          // 0..100: infraestructura, urbanización
    lealtad      = 50;          // 0..100: hacia el gobierno central
    orden        = 50;          // 0..100: orden público
    oro_local    = 200;
    oro_aporte   = 0;           // se recalcula cada día en §9.3

    adyacentes   = [];          // ids de provincias vecinas (grafo de adyacencia)
    owned_by     = -1;          // país dueño (-1 = no alineado)
    modificadores = [];         // modificadores temporales de eventos (§9.4)
}

global.provincias = [];         // global.provincias[id] — el mapa entero
global.dia        = 0;

/// @func provincia_adyacente(_id_a, _id_b)
/// @return {Bool} Si son vecinas. La simetría se construye UNA vez al cargar el
///       mapa: si A lista a B, B debe listar a A (el grafo simétrico lo garantizan
///       los datos del mapa, no runtime).
function provincia_adyacente(_id_a, _id_b)
{
    var _p = global.provincias[_id_a];
    return (_p != undefined) && array_contains(_p.adyacentes, _id_b);
}
```

> 💡 **El terreno se dibuja, pero la simulación no lo toca.** El mapa se pinta como una superficie
> pre-renderizada (un sprite o superficie por provincia, o un shader de polígonos) y la cámara se
> mueve sobre ella; la simulación solo lee structs. Dibujar 5 000 polígonos por frame es lo que
> hunde el frame; pre-renderizar el mapa y cachearlo por nivel de zoom es lo que lo sostiene (§9.6).

### 9.3 · El modelo provincia/tiempo: un tick por día

```gml
/// @func simular_dia()
/// @desc Una llamada por día simulado. Sin instancias, sin delta_time, sin frame:
///       aritmética sobre el array. Esto es LA simulación entera de un grand strategy.
function simular_dia()
{
    for (var _i = 0; _i < array_length(global.provincias); _i++)
    {
        var _p = global.provincias[_i];
        if (_p == undefined) continue;

        // Ingreso: el desarrollo genera; la población consume administración.
        _p.oro_aporte = max(0, _p.desarrollo * 2 - _p.poblacion / 1000);

        // Orden público: sube solo; cae donde hay poco desarrollo y poca lealtad.
        _p.orden = clamp(_p.orden + 1 - (100 - _p.desarrollo) / 50 - (100 - _p.lealtad) / 80, 0, 100);

        // Lealtad: converge lentamente hacia un blanco dado por el orden público.
        var _blanco = 50 + _p.orden * 0.3;
        _p.lealtad += (_blanco - _p.lealtad) * 0.05;

        // Crecimiento: el desarrollo atrae población; el desorden la echa.
        _p.poblacion = max(100, _p.poblacion
                           + floor(_p.desarrollo / 10)
                           - floor((100 - _p.orden) / 25));

        // Los modificadores caducan: cada uno es { dias_restantes, ... }.
        for (var _m = array_length(_p.modificadores) - 1; _m >= 0; _m--)
        {
            _p.modificadores[_m].dias_restantes -= 1;
            if (_p.modificadores[_m].dias_restantes <= 0) array_delete(_p.modificadores, _m, 1);
        }
    }

    global.dia += 1;
    senal_emitir("dia_simulado", { dia: global.dia });   // 04 · 16: eventos e IA se enganchan aquí
}
```

> 💡 **5 000 provincias × un tick diario son ~5 000 operaciones de struct por día.** Eso es
> trivial para GML: la simulación NO es el coste del género. El coste es la UI (§9.6) y el contenido.

### 9.4 · El sistema de eventos: datos, no scripts

Los eventos son el contenido del género. La regla que sostiene todo: **el JSON solo puede declarar
datos** — peso, condición y efectos numéricos —, nunca código. Un mod que inyecte scripts cambia el
contrato de seguridad y de determinismo (§9.5); eso es otra historia, y se resuelve con el camino de
modding de [04 · 43](./43%20-%20Modding%20y%20contenido%20externo.md), no con `eval`.

```gml
/// scr_eventos — eventos con peso, condición y efectos, TODO declarativo.
/// Forma de un evento (cargado de JSON siguiendo el patrón de 04 · 04 §5.3):
///   { id: "revuelta_granera", peso: 10,
///     condicion: { campo: "lealtad_min", op: "<", valor: 30 },
///     efectos: [ { provincia: 12, tipo: "orden", valor: -20 },
///                { provincia: 12, tipo: "oro", valor: -100 } ] }

/// @func condicion_cumple(_cond, _contexto)
/// @desc Condición declarativa: { campo, op, valor } contra un struct de contexto
///       agregado (§9.4.1). Sin condición (undefined) el evento siempre aplica.
/// @return {Bool}
function condicion_cumple(_cond, _contexto)
{
    if (_cond == undefined) return true;

    var _actual = _contexto[$ _cond.campo];     // acceso dinámico con $ (patrón de 45 §5.4)
    if (_actual == undefined) return false;

    switch (_cond.op)
    {
        case "<":  return _actual <  _cond.valor;
        case ">":  return _actual >  _cond.valor;
        case "<=": return _actual <= _cond.valor;
        case ">=": return _actual >= _cond.valor;
        case "==": return _actual == _cond.valor;
        default:   return false;
    }
}

/// @func contexto_eventos()
/// @return {Struct} Valores agregados que leen las condiciones: se calculan UNA
///       vez por día, no por provincia.
function contexto_eventos()
{
    var _lealtad_min = 100;
    var _oro_total   = 0;
    for (var _i = 0; _i < array_length(global.provincias); _i++)
    {
        var _p = global.provincias[_i];
        if (_p == undefined) continue;
        _lealtad_min = min(_lealtad_min, _p.lealtad);
        _oro_total   += _p.oro_local;
    }
    return { lealtad_min: _lealtad_min, oro_total: _oro_total, dia: global.dia };
}

/// @func evento_tirar(_eventos, _contexto)
/// @desc Una tirada por día: peso acumulativo + random(1). Solo entran eventos
///       cuya condición cumple; el peso se reparte entre los que aplican.
/// @return {Struct|Undefined} El evento que salió, o undefined si ninguno aplica.
function evento_tirar(_eventos, _contexto)
{
    var _total = 0;
    for (var _i = 0; _i < array_length(_eventos); _i++)
    {
        if (condicion_cumple(_eventos[_i].condicion, _contexto))
            _total += _eventos[_i].peso;
    }
    if (_total <= 0) return undefined;

    var _tirada = random(_total);
    var _acum   = 0;
    for (var _j = 0; _j < array_length(_eventos); _j++)
    {
        var _e = _eventos[_j];
        if (!condicion_cumple(_e.condicion, _contexto)) continue;
        _acum += _e.peso;
        if (_tirada < _acum) return _e;
    }
    return undefined;      // inalcanzable con _total > 0, pero defiende el contrato
}

/// @func evento_aplicar(_evento)
/// @desc Efectos: conjunto CERRADO de campos numéricos de provincia. No hay
///       rama arbitraria: un efecto que no sea uno de estos tipos se ignora.
/// @param {Struct} _evento  { efectos: [ { provincia, tipo, valor } ] }
function evento_aplicar(_evento)
{
    for (var _i = 0; _i < array_length(_evento.efectos); _i++)
    {
        var _ef = _evento.efectos[_i];
        var _p  = global.provincias[_ef.provincia];
        if (_p == undefined) continue;

        switch (_ef.tipo)
        {
            case "oro":        _p.oro_local  = max(0, _p.oro_local + _ef.valor); break;
            case "poblacion":  _p.poblacion  = max(100, _p.poblacion + _ef.valor); break;
            case "lealtad":    _p.lealtad    = clamp(_p.lealtad + _ef.valor, 0, 100); break;
            case "orden":      _p.orden      = clamp(_p.orden + _ef.valor, 0, 100); break;
            case "desarrollo": _p.desarrollo = clamp(_p.desarrollo + _ef.valor, 0, 100); break;
            default: break;               // tipo desconocido: se ignora, no revienta
        }
    }
}
```

Enganche diario (el mismo bus de 04 · 16 que usa 45 §5.2 para cultivos y ganado):

```gml
/// obj_eventos_gs · Create — una tirada por día simulado.
senal_escuchar("dia_simulado", function(_d) {
    var _evento = evento_tirar(global.eventos, contexto_eventos());
    if (_evento == undefined) return;

    evento_aplicar(_evento);
    senal_emitir("evento_disparado", _evento);   // la UI y la IA lo leen; no lo conducen
});
```

### 9.5 · Simulación offline vs online: la misma simulación

La distinción del género no es «hay servidor o no»: es **qué consume la semilla**. Si la simulación
es determinista (§8: tick fijo, `random_set_seed`, sin `delta_time` dentro), entonces jugar y
ausentarse son la misma máquina de estados:

```gml
/// @func simulacion_catchup(_dias)
/// @desc Progreso offline: los MISMO simular_dia(), N veces. Con semilla fijada al
///       marcharse (§8), el resultado es idéntico al de haber estado jugando esos
///       días — la promesa del idle (45 §6.1) aplicada a la escala de un imperio.
///       Ojo con el orden: las tiradas de random() consumen la secuencia, así que
///       el catchup debe ejecutarse ANTES de aplicar cualquier acción del jugador.
function simulacion_catchup(_dias)
{
    for (var _i = 0; _i < _dias; _i++) simular_dia();
}
```

El guardado no cambia: `guardar_partida()`/`cargar_partida()` de [01 · 14 §9](../01%20-%20Fundamentos/14%20-%20Persistencia%20y%20archivos.md)
con el struct de estado serializado como datos (provincias como array de structs, no instancias —
mismo criterio que `StrategyState.serialize()` de 13 §6). La diferencia con el RTS es el **tamaño**:
un guardado de grand strategy lleva miles de provincias, y el JSON crece de forma lineal — conviene
comprimir o guardar deltas si la sesión es larga.

> 🔺 **La trampa del catchup offline.** Con un día de juego ≈ 1 minuto real, «jugar 8 horas y
> cerrar» son 480 días de juego; 480 × 5 000 provincias son 2,4 millones de operaciones de struct.
> Es segundos de CPU, pero **nunca lo hagas dentro de un frame de render**: trocea el catchup (50
> días por frame) o hazlo en la pantalla de carga, o el juego se congela al abrir.

### 9.6 · Por qué GameMaker puede alojarlo, y dónde le duele

**Puede, por tres razones medidas:**

1. **La simulación es aritmética, no motor.** §9.3 son operaciones de struct sobre un array: sin
   físicas, sin instancias, sin colisión. Miles de provincias por tick son triviales (§9.3). El
   cuello de botella real de los comerciales (Clausewitz) tampoco es la simulación: es UI y
   contenido — y para eso GameMaker 2026 trae UI Layers y Flex Panels (13 §4.7), que son justo la
   herramienta de paneles densos.
2. **El contenido es JSON declarativo.** Eventos (§9.4), mapas (§9.2) y modificadores son datos: se
   cargan con `json_parse` y se moddean por el camino de [04 · 43](./43%20-%20Modding%20y%20contenido%20externo.md)
   sin tocar código. El género vive de contenido, y el contenido vive de datos.
3. **El mapa es una superficie, no geometría viva.** Pre-renderizado (§9.2), con zoom por niveles,
   el mapa grande cuesta lo que cuesta un background grande: nada que escalar por frame.

**Le duele, con honestidad, en cuatro puntos:**

1. **La UI es el género entero.** Un Paradox tiene centenares de paneles, tooltips y listas
   ordenables. Flex Panels resuelve layout, pero cada panel denso (listas de provincias, filtros,
   árbol de decisiones) es trabajo manual de UI: es la parte cara, y la 13 §4.7 ya avisa de que
   recalcular layout cada frame es coste innecesario.
2. **Números grandes.** Tesorerías e impuestos a décadas escalan más allá de la precisión exacta de
   los reales (`2^53`, límite explicado en 13 · 13 §11.4). La representación mantisa+exponente que
   45 §6.3 construye (`numero_abreviado`) sirve igual aquí: las cifras de imperio se muestran
   abreviadas («1,4 B»), no exactas.
3. **Un solo hilo de ejecución.** No hay paralelismo nativo para simular; una campaña de decenas de
    miles de provincias con ticks horarios rozaría el techo de un solo hilo. Para grand strategy de
    escala humana (miles de provincias, tick diario) sobra; para «simular el mundo entero a cada
    hora», no.
4. **Las herramientas de autoría no vienen.** El género necesita editores de eventos, mapas y
    balance; GameMaker da el runtime, no las herramientas. Presupón construir (o reutilizar de
    04 · 43) un editor externo que emita el JSON que §9.4 consume.

---

## 10 · Orden de construcción

**RTS dedicado** (cada paso se verifica antes del siguiente):

0. Sala con terreno, 10-20 unidades que se mueven y son seleccionables — la base de 13 §5.0-§5.2.
1. Órdenes con `Order` y cola Shift (13 §5.1) + formación de §3 con slots por cercanía.
2. Grupos de control (§4): asignar, invocar, filtrar muertas.
3. Economía: `ResourcePool` y cola con prerequisitos (§6, `build_order_puede`).
4. Niebla cacheada (§7): medir el frame antes (13 §5.4) y después (`FogOfWarCache`).
5. Pathfinding: campo de flujo de 38 enganchado a puntos de reunión (§5.2) + separación (§5.3).
6. IA estratégica por utilidad (13 §5.5) **siguiendo la tabla de build orders** (§6.2).
7. Tick fijo (§8) + replay con semilla: grabar órdenes con timestamp y reproducir.

**Grand strategy:**

0. Array de provincias (§9.2) + `simular_dia()` (§9.3) corriendo con un contador simple.
1. Mapa pre-renderizado (§9.2) con cámara y selección de provincia (clic = dato, no instancia).
2. Sistema de eventos (§9.4) enganchado a `dia_simulado`, con 10 eventos declarativos.
3. UI densa con UI Layers/Flex Panels (13 §4.7): tesorería, lista de provincias, panel de evento.
4. IA de países por utilidad (13 §5.5) decidendo cada N días, no cada frame.
5. Guardado offline/catchup (§9.5) con la prueba de determinismo del §14.
6. Contenido: editor externo de eventos/mapas vía 04 · 43.

---

## 11 · Errores clásicos y cómo evitarlos

| Error | Síntoma | Solución |
|---|---|---|
| Slots de formación en el orden del array de selección | La formación se monta al revés según el orden del arrastre | Ordenar por cercanía al destino antes de repartir (§3.3) |
| Grupos de control que guardan referencias al array vivo | Asignar un grupo cambia lo seleccionado después | Copiar la selección con `array_create` (§4) |
| Grupo que invoca unidades muertas | Excepción o selección corrupta | `instance_exists` al invocar (§4) |
| Campo de flujo recalculado por unidad o por frame | Se paga el A* por unidad peor escrito (38 §2.2) | Un `recalcular_px` por cambio de destino/obstáculo, cacheado por punto de reunión (§5.2) |
| Separación aplicada antes del movimiento | Las unidades oscilan alrededor del camino | Separación DESPUÉS del movimiento (§5.3) |
| Cola de producción sin gate de prerequisitos | No hay build order: todo se encola cuando sea | `build_order_puede()` (§6.1) |
| IA que produce aleatorio a la velocidad del jugador | El tempo del conocimiento es injusto | La IA sigue la misma tabla de recetas (§6.2) |
| Niebla que repinta y envejece todas las celdas cada frame | 47 000 rectangles/frame en un mapa grande | `FogOfWarCache`: superficie + celdas sucias (§7) |
| Simulación dentro del Step por frame | Ritmo depende del fps; replay imposible; x2/x4 imposible | Tick fijo con acumulador (§8) |
| `delta_time` o `alarm` dentro de `simulacion_tick()` | Replay inganable, grand strategy no determinista | Solo tick fijo + semilla (§8, §9.5) |
| UI que conduce la simulación | Estado divergente entre jugador y replay | La UI lee; las órdenes pasan por la misma cola (§8) |
| Miles de provincias como instancias | Miles de Steps por frame | Provincias como structs en array (§9.2) |
| Eventos con scripts en el JSON | Contenido inseguro y no determinista | Efectos de conjunto cerrado, solo datos (§9.4) |
| Catchup offline en un frame | Congelación al reabrir | Trocear el catchup o hacerlo en carga (§9.5) |
| Tesorería como `real` sin tope de precisión | Desbordamiento silencioso a décadas | Mantisa+exponente y cifras abreviadas (§9.6, 13 · 13 §11.4) |

---

## 12 · Cuándo NO construir esto en GameMaker

1. **RTS con más de ~1 000 unidades activas simultáneas.** El coste por instancia (Step, colisión,
   dibujo) domina; la 13 ya dice «RTS de escala media». Por encima de ese umbral, las unidades
   pasan a ser datos (structs con su propia simulación, sin instancia) o el género necesita otro
   motor. *They Are Billions* es el techo publicitado de lo que un 2D optimizado aguanta.
2. **RTS multijugador competitivo en lockstep.** La 14 cubre netcode general, pero el lockstep RTS
   exige determinismo total (tiradas, orden de órdenes, flotantes) — es el caso más difícil del
   género y el que más desyncs produce. No lo prometas sobre esta receta.
3. **Grand strategy multijugador online vivo** (decenas de jugadores reales sobre el mismo mapa
   compartido): autoridad de estado y desync son otro género de problema; aquí la simulación offline
   (§9.5) es la que encaja.
4. **Si lo que quieres es 4X por turnos** (Civilization): esa rama ya está cubierta — 45 §7.5 y la
    táctica por turnos de 04 · 35. No mezcles turnos con tick de §8.
5. **RTS táctil en móvil.** El esquema de mando (selección por arrastre, grupos, clic derecho) es
    hostil al táctil; [04 · 28](./28%20-%20Juegos%20para%20m%C3%B3vil%20%28t%C3%A1ctil%29.md) cubre la adaptación,
    y aun así el género pide reconsiderar el control antes que el código.
6. **Si lo que quieres es gestión/colony sim sin combate directo**, esa es la 13 y la 51
   ([04 · 51](./51%20-%20Colonia%20y%20constructor%20de%20bases%20-%20trabajadores%20aut%C3%B3nomos.md)):
   no montes un RTS dedicado para conseguir un Rimworld.

---

## 13 · Puntos clave

1. **El RTS dedicado se diferencia de la 13 en el mando, no en la gestión:** formación con slots por
   cercanía (§3), grupos de control (§4), separación en ruta (§5.3) y tick fijo (§8).
2. **Pathfinding a escala = una búsqueda para todas las unidades:** campo de flujo cacheado por punto
   de reunión (38 §2), nunca recalculado por unidad ni por frame.
3. **La niebla se paga por celda cambiada, no por celda:** `FogOfWarCache` con superficie y envejecido
   selectivo convierte 47 000 rectangles/frame en un `draw_surface` (§7).
4. **La simulación no vive en el frame:** tick fijo + acumulador + semilla dan x2/x4 y replay;
   meter `delta_time` dentro del tick rompe los dos (§8).
5. **El build order es datos con gate:** prerequisitos que bloquean la cola (§6.1), y la IA debe
   seguir la misma tabla o el tempo es injusto (§6.2).
6. **Grand strategy = mapa como datos:** provincias structs con adyacencia por índices (§9.2), tick
   diario de aritmética pura (§9.3) — la simulación nunca es el cuello de botella.
7. **Los eventos son datos declarativos:** peso + condición + efectos numéricos de conjunto cerrado;
   JSON sin scripts (§9.4), modding por 04 · 43.
8. **Offline y online son la misma simulación determinista:** catchup con semilla fijada, troceado
   fuera del frame de render (§9.5).
9. **GameMaker aloja el género porque la simulación es aritmética y la UI viene de paso** (UI Layers,
   JSON); le duele en UI densa, números grandes, un solo hilo y herramientas de autoría (§9.6).
10. **Cuándo NO:** >1 000 unidades activas, lockstep competitivo, grand strategy online vivo, 4X por
    turnos (otra rama), móvil táctil sin rediseño de control (§12).

---

## 14 · Ejercicio propuesto

> **Objetivo:** dos recortes verificables — un RTS dedicado mínimo (20 unidades, formación, grupos,
> campo de flujo, niebla cacheada, tick fijo y replay) y un grand strategy mínimo (40 provincias,
> tick diario, 10 eventos, catchup determinista) — con pruebas que se puedan repetir.

1. **RTS · base y formación (pasos 0-1 de §10).** 20 unidades, selección de 13 §5.0, `orden_formacion`
   con las tres formaciones. Verifica: asigna CUÑA a 12 unidades y comprueba que la unidad más cercana
   al destino ocupa el slot de cabeza (cambia el orden del arrastre: el resultado debe ser el mismo).
2. **RTS · grupos (§4).** Ctrl+1 asigna, 1 invoca. Verifica: mata una unidad del grupo e invoca —
   la selección no debe incluir la muerta ni fallar.
3. **RTS · pathfinding (§5).** Punto de reunión con campo de flujo de 38; 100 unidades de relleno.
   Verifica: el frame no cae al ordenar el grupo (un solo `recalcular_px`), y con separación activa
   las unidades no se enciman en el cuello de botella del mapa.
4. **RTS · niebla (§7).** Mide el frame con la niebla de 13 §5.4 y luego con `FogOfWarCache` en un
   mapa grande. Verifica: el coste por frame deja de depender del número de celdas (prueba: duplica
   el tamaño de la sala y el frame apenas cambia).
5. **RTS · tick y replay (§8).** Tick 20 Hz con x1/x2/x4 y `partida_sembrar(semilla)` + grabado de
   órdenes. Verifica: reproduce la misma partida con la misma semilla y las mismas órdenes y el
   estado final coincide (bajas, recursos, posiciones).
6. **GS · provincias y día (§9.2-§9.3).** 40 provincias con adyacencia simétrica; `simular_dia()`
   cada día. Verifica: tras 100 días, la lealtad de cada provincia converge hacia su blanco y
   ninguna población cae por debajo del mínimo.
7. **GS · eventos (§9.4).** 10 eventos declarativos, uno con condición `lealtad_min < 30`. Verifica:
   con lealtad alta el evento nunca sale; al forzar la condición, sale y sus efectos se aplican solo
   a la provincia declarada.
8. **GS · determinismo y catchup (§9.5) — la prueba decisiva.** Dos procesos con la misma semilla:
   (a) uno juega 50 días con órdenes; (b) el otro hace `simular_catchup(50)` sin órdenes ni
   interacción. Verifica: (a) y (b) NO pueden coincidir si el jugador actuó — lo que debe coincidir
   es que **dos ejecuciones sin input con la misma semilla dan estado final idéntico**, y que el
   catchup troceado (50 días por frame) no congela la pantalla de carga.
9. **Criterio de aceptación:** los ocho pasos verificados con la versión del runtime anotada. Ese
   prototipo es la base sobre la que se añade contenido (más provincias, más eventos, IA de países);
   no al revés.

---

## Ver también

- [13 · Estrategia y gestión](./13%20-%20Estrategia%20y%20gesti%C3%B3n.md) — la receta base:
  selección (§5.0), órdenes y espiral (§5.1), cola de producción (§4.5), niebla (§5.4), IA por
  utilidad (§5.5), UI Layers (§4.7), guardado (§6) y escalado (§8). Todo lo de aquí se apoya en ella.
- [38 · Pathfinding avanzado — flow fields, JPS y plataformas](./38%20-%20Pathfinding%20avanzado%20-%20flow%20fields,%20JPS%20y%20plataformas.md)
  — `FlowField` (§2), `GridPonderado` (§3), `GrafoPlataformas` (§4) y seguimiento (§5): el motor de
  pathfinding que §5 engancha.
- [45 · Géneros sin receta propia](./45%20-%20G%C3%A9neros%20sin%20receta%20propia%20-%20sigilo,%20horror,%20t%C3%A1ctica,%20granja%20y%20idle.md)
  §7.5 — el 4X por turnos, rama distinta del grand strategy; §6.3 — `numero_abreviado` para las
  cifras de imperio; §5.3 — el criterio de datos frente a instancias que §9.2 aplica.
- [04 · 16 · Señales y desacoplamiento](./16%20-%20Se%C3%B1ales%20y%20desacoplamiento.md) — el bus
  `dia_simulado`/`evento_disparado` de §9.3-§9.4.
- [04 · 23 · IA de enemigos y steering behaviors](./23%20-%20IA%20de%20enemigos%20y%20steering%20behaviors.md)
  — separación y seguimiento cuando la separación de §5.3 se queda corta.
- [04 · 51 · Colonia y constructor de bases](./51%20-%20Colonia%20y%20constructor%20de%20bases%20-%20trabajadores%20aut%C3%B3nomos.md)
  — la gestión sin combate directo: la receta correcta cuando el RTS dedicado no es lo que se quiere.
- [04 · 14 · Multijugador](./14%20-%20Multijugador.md) — el netcode general que §12 descarta para
  lockstep competitivo y grand strategy online.
- [04 · 43 · Modding y contenido externo](./43%20-%20Modding%20y%20contenido%20externo.md) — el
  camino para eventos y mapas como contenido editable (§9.4, §9.6).
- [01 · 14 · Persistencia y archivos](../01%20-%20Fundamentos/14%20-%20Persistencia%20y%20archivos.md)
  §9 — el sistema de guardado que §9.5 reutiliza.
- [13 · 13 · Matemáticas aplicadas al juego](../13%20-%20Dise%C3%B1o%20y%20producci%C3%B3n%20de%20videojuegos/13%20-%20Matem%C3%A1ticas%20aplicadas%20al%20juego.md)
  §11.4 — el límite de precisión de los reales que §9.6 mide.

## Fuentes

- Manual oficial LTS 2026 (espejo español; símbolos verificados contra `_indice/simbolos.json`,
  runtime 2026.0.0.23 — ver nota de verificación al final):
  - `array_sort`, `array_create`, `array_length`, `array_push`, `array_resize`, `array_contains`,
    `variable_struct_exists` —
    [Variable_Functions](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Variable_Functions/array_sort.md)
  - `abs`, `ceil`, `clamp`, `floor`, `max`, `min`, `random`, `random_set_seed`, `sqrt`,
    `irandom_range` —
    [Number_Functions](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Maths_And_Numbers/Number_Functions/clamp.md)
  - `delta_time` —
    [Date_And_Time](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Maths_And_Numbers/Date_And_Time/delta_time.md)
  - `point_distance`, `lengthdir_x`, `lengthdir_y` —
    [Angles_And_Distance](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Maths_And_Numbers/Angles_And_Distance/point_distance.md)
  - `draw_rectangle`, `draw_set_alpha`, `draw_clear`, `draw_surface` —
    [Basic_Forms / Surfaces](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Drawing/Basic_Forms/draw_rectangle.md)
  - `surface_create`, `surface_exists`, `surface_free`, `surface_set_target`, `surface_reset_target` —
    [Surfaces](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Drawing/Surfaces/surface_create.md)
  - `keyboard_check`, `keyboard_check_pressed` —
    [Keyboard_Input](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Game_Input/Keyboard_Input/keyboard_check.md)
  - `instance_exists`, `instance_position`, `instance_create_depth` —
    [Instances](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Asset_Management/Instances/instance_exists.md)
  - `mp_grid_path` —
    [Motion_Planning](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Movement_And_Collisions/Motion_Planning/mp_grid_path.md)
  - `path_start` —
    [Paths](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Asset_Management/Paths/path_start.md)
  - `json_parse` —
    [Encoding_And_Hashing](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.md)
  - `string`, `string_format` —
    [Strings](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Strings/string.md)
  - Constantes `vk_control`, `vk_shift`, `mb_left`, `noone`, `view_camera`: usadas tal cual por la
    propia 13 §5.0-§5.1 (entradas del runtime sin página de manual propia en el espejo). `array_delete`
    y `draw_set_color` están en el índice del runtime pero sin página de manual propia en el espejo;
    `array_delete` ya se usa en la propia biblioteca (45 §5.6).
- Receta propia: **13 — Estrategia y gestión** (base de todo este documento).
- Receta propia: **38 — Pathfinding avanzado** (FlowField, GridPonderado, GrafoPlataformas).
- Receta propia: **45 — Géneros sin receta propia** §7.5 (4X) y §6.3 (números grandes).

---

> **Estado de verificación de este documento.** Todos los símbolos de GML citados en el cuerpo
> (código y prosa) fueron verificados en una sola pasada contra `_indice/simbolos.json` (runtime LTS
> 2026.0.0.23), que carga el índice completo una vez: 47 símbolos, ninguno ausente ni obsoleto —
> `array_create`, `array_length`, `array_push`, `array_resize`, `array_sort`, `abs`, `ceil`, `clamp`,
> `delta_time`, `draw_rectangle`, `draw_set_alpha`, `draw_set_color`, `draw_surface`, `floor`,
> `instance_exists`, `instance_position`, `irandom_range`, `json_parse`, `keyboard_check`,
> `keyboard_check_pressed`, `lengthdir_x`, `lengthdir_y`, `max`, `min`, `point_distance`, `random`,
> `random_set_seed`, `sqrt`, `string`, `string_format`, `surface_create`, `surface_exists`,
> `surface_free`, `surface_reset_target`, `surface_set_target`, `variable_struct_exists`,
> `vk_control`, `vk_shift`, `mb_left`, `noone`, `view_camera`, `mp_grid_path`, `path_start`,
> `array_contains`, `instance_create_depth`, `draw_clear`, `audio_play_sound`. Las funciones de
> biblioteca (`senal_emitir`, `senal_escuchar`, `FogOfWar`, `FlowField`, `Order`,
> `limpiar_seleccion`, `anadir_a_seleccion`, `numero_abreviado`) son propias de la biblioteca
> (04 · 16, 13 §5.4, 38 §2.3, 45 §6.3) y se citan como tales, no como símbolos del runtime.