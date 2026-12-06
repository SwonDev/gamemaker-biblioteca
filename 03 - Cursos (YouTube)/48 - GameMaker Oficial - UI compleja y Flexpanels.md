# 48 · GameMaker oficial — «Making Complex UI in GameMaker» (guía de estudio)

> ⚠️ **ESTE CAPÍTULO NO ES UNA TRANSCRIPCIÓN.** Es una **guía de estudio** sobre el tema del
> stream, construida íntegramente a partir de **fuentes primarias verificables** que existen
> sobre el propio stream: la página oficial del evento, el blog del presentador, el prefab
> oficial de YoYo Games y las notas de versión. **No se puede obtener ninguna transcripción**:
> los subtítulos están limitados por rate-limiting y no hay repositorio companion. El
> contenido minuto a minuto del stream es **DESCONOCIDO**. Aquí no se inventa ni se infiere
> nada de lo que se mostró en él: cada afirmación de este capítulo lleva su fuente.

| | |
|---|---|
| **Canal** | GameMaker (oficial) · *Games in Progress* |
| **Presenta** | **Gurpreet S. Matharoo** (autor del blog que cita este capítulo) |
| **URL** | <https://www.youtube.com/watch?v=FDf10DpBgdU> |
| **Duración** | 1 h 57 min 35 s |
| **Publicado** | 22–24 de julio de 2026 (página oficial del evento) |
| **Nivel** | Intermedio–avanzado (UI compleja; supone conocer GML con soltura) |
| **Motor** | GameMaker LTS 2026.0 (runtime 2026.0.0.23, el indexado por esta biblioteca) |
| **Código GML** | familia `flexpanel_*` (`flexpanel_create_node()`, `flexpanel_node_insert_child()`, `flexpanel_node_style_set_*()`, `flexpanel_calculate_layout()`, `flexpanel_node_layout_get_position()`, `flexpanel_node_get_*()`), más las funciones de capa de [`02 · 04`](../02%20-%20Novedades%202026/04%20-%20UI%20Layers%20y%20Flexpanels.md) |
| **Proyecto descargable** | `flexpanel_runtime_77ebf82f5b.yyz` — <https://assets.gamemaker.io/flexpanel_runtime_77ebf82f5b.yyz> (enlace publicado por el presentador en su blog) |

> **Nota sobre el formato de este capítulo:** el resto de capítulos de la serie documentan lo
> que el vídeo **muestra**. Este no puede hacerlo: el stream no tiene transcripción ni lista de
> capítulos en su página. Lo que sí existe y es verificable es el **tema** — UI Layers y Flex
> Panels en tiempo de ejecución — y las fuentes primarias alrededor de él. Este capítulo te da
> ese tema con evidencia primaria y marca con claridad, sección a sección, de dónde sale cada
> cosa. La referencia del tema en la biblioteca es
> [`02 · 04 — UI Layers y Flexpanels`](../02%20-%20Novedades%202026/04%20-%20UI%20Layers%20y%20Flexpanels.md);
> aquí se **construye encima** de ella (runtime puro, sin editor), no se duplica.

---

## Índice de contenido

1. Qué se sabe del stream (lo verificable)
2. Qué son las UI Layers en LTS 2026 (y de dónde salen)
3. El modelo de layout flex-panel y el flujo de 4 pasos
4. La API `flexpanel_*` con firmas verificadas
5. El patrón de redimensionado en runtime
6. Ejemplo terminado: el prefab oficial `pfb-MiniMap`
7. Lo que sigue siendo desconocido del stream
8. Orden de estudio recomendado
9. Puntos clave
10. Ejercicio propuesto

---

## 1. Qué se sabe del stream (lo verificable)

- **Página oficial del evento** (gamesinprogress.com), descripción literal:
  > «We've heard some folks are a little unsure how to use UI Layers, so Gurpreet is going to
  > host a livestream to walk you through!»

  La página **no tiene lista de capítulos**. La duración (1:57:35) y las fechas de publicación
  vienen de la misma página oficial.
- **El presentador**, Gurpreet S. Matharoo, tiene un blog en el canal oficial de GameMaker
  (gamemaker.io/en/blog/flex-panel-functions) donde documenta exactamente el sistema que se ve
  en el stream: las funciones de Flex Panel en tiempo de ejecución. Ese blog es la fuente más
  rica de este capítulo (sección 3, 4 y 5).
- **El proyecto descargable** que el blog enlaza — `flexpanel_runtime_77ebf82f5b.yyz` — está
  publicado en assets.gamemaker.io.
- **El prefab oficial** `YoYoGames/pfb-MiniMap` (MIT) resuelve un caso real de UI compleja con
  UI Layers y Flex Panels (sección 6).

Todo lo demás sobre el contenido exacto del stream es, hoy, desconocido. Sección 7.

---

## 2. Qué son las UI Layers en LTS 2026 (y de dónde salen)

El detalle completo — editor, canvas, Draw GUI vs Draw, espacio de coordenadas — vive en
[`02 · 04`](../02%20-%20Novedades%202026/04%20-%20UI%20Layers%20y%20Flexpanels.md). Aquí solo lo
que este capítulo necesita y su cadena de fuentes:

- **Origen de la petición**: la issue original
  `github.com/YoYoGames/GameMaker-Bugs/issues/3159` pide capas globales de UI.
- **Introducción**: beta **2024.13** (blog oficial *release-2024-13*).
- **Consolidación**: **LTS 2026.0** — las release notes 2026/0 las listan como
  «UI Layers And Flexpanels #3159»: capas creadas en cualquier room y presentes en todas.
- **Qué es cada capa** (blog oficial *lts-2026-release*): cada UI layer **es un Flex Panel que
  puede contener otros Flex Panels**.

La consecuencia práctica para este stream: **una UI Layer ya es un árbol de Flex Panels**. Todo
lo de las secciones 3 a 5 se aplica igual desde el editor o desde código puro.

---

## 3. El modelo de layout flex-panel y el flujo de 4 pasos

Fuente: blog del presentador (`flex-panel-functions`). Definición y flujo textuales:

- Un **Flex Panel** es un **contenedor rectangular que contiene otros flex panels**.
- Es un *wrapper* de la librería **Yoga** (la implementación de flexbox de GameMaker,
  [`yogalayout.dev`](https://yogalayout.dev)): **calcula layouts, NO renderiza nada**. Las
  funciones de Flex Panel no dibujan sprites, textos ni assets: devuelven rectángulos y tú
  decides qué pintar.
- El presentador califica estas funciones de **«la espina dorsal de un UI editor venidero»**:
  la API que, en su opinión, sostendrá el futuro editor de UI de GameMaker.

**El flujo de 4 pasos** (blog del presentador):

1. **Diseña el layout** — en el editor de Yoga, o en el editor JSON del *Debug Overlay* de
   GameMaker (`show_debug_overlay()`, con el mismo JSON que acepta `flexpanel_create_node()`).
2. **Convierte el layout a GML** — o créalo directamente con `flexpanel_create_node()`, que
   acepta **un struct o un árbol JSON completo en una sola llamada**.
3. **Una instancia de objeto por nodo**, colocada en las posiciones que el layout calcula.
4. **Dibuja imágenes y textos** en esas posiciones (evento Draw de cada instancia).

El paso 1 tiene atajo: el Debug Overlay permite **iterar el layout en tiempo real** con JSON
antes de escribir código (detalle en `02 · 04 §5.6`).

---

## 4. La API `flexpanel_*` con firmas verificadas

Todas las firmas verificadas contra `_indice/simbolos.json` (runtime **2026.0.0.23**,
GmlSpec.xml + fnames, 3 486 símbolos). Ninguna está marcada como obsoleta.

### 4.1 Crear y navegar el árbol

| Función | Firma verificada | Devuelve |
|---|---|---|
| `flexpanel_create_node()` | `flexpanel_create_node([struct_or_json])` | `Pointer.FlexpanelNode` |
| `flexpanel_node_insert_child()` | `flexpanel_node_insert_child(root, node, index)` | `Undefined` |
| `flexpanel_node_get_num_children()` | `flexpanel_node_get_num_children(root)` | `Real` |
| `flexpanel_node_get_child()` | `flexpanel_node_get_child(root, indexOrName)` | `Pointer.FlexpanelNode` |
| `flexpanel_node_get_name()` | `flexpanel_node_get_name(root)` | `String` |
| `flexpanel_node_get_data()` | `flexpanel_node_get_data(root)` | `Struct` |
| `flexpanel_node_set_data()` | `flexpanel_node_set_data(node, dataStruct)` | `Undefined` |
| `flexpanel_node_get_struct()` | `flexpanel_node_get_struct(root)` | `Struct` |
| `flexpanel_node_get_parent()` | `flexpanel_node_get_parent(root)` | `Pointer.FlexpanelNode` |
| `flexpanel_delete_node()` | `flexpanel_delete_node(node, [recursive])` | `Undefined` |

> `flexpanel_node_get_child()` acepta **índice o nombre**: si los nodos llevan nombre, no hace
> falta contar hijos.

### 4.2 Estilo (unidades, padding, dirección, gap, proporción)

| Función | Firma verificada |
|---|---|
| `flexpanel_node_style_set_width()` | `(node, width, unit)` |
| `flexpanel_node_style_set_height()` | `(node, height, unit)` |
| `flexpanel_node_style_set_padding()` | `(node, edge, size, [unit])` |
| `flexpanel_node_style_set_flex_direction()` | `(node, direction)` |
| `flexpanel_node_style_set_gap()` | `(node, gutter, size)` |
| `flexpanel_node_style_set_aspect_ratio()` | `(node, value)` |

Las **unidades** son el enum `flexpanel_unit` del manual oficial de Flex Panels
(`manual-lts-2026-es/.../Flex_Panels/Styling_Functions/section_index.md`):

| Constante | Significado |
|---|---|
| `flexpanel_unit.point` | el valor son píxeles |
| `flexpanel_unit.percent` | el valor es un porcentaje |
| `flexpanel_unit.auto` | dimensionado automático |

> ⚠️ **Verificación parcial:** `flexpanel_unit.point/percent/auto` están **documentados en el
> manual oficial** (y así los usa el propio manual en sus ejemplos), pero **no aparecen como
> entradas individuales en el índice GmlSpec** de esta biblioteca. No son invención —el manual
> las usa— pero si tu runtime no las reconoce, el error será del runtime, no de esta guía.

### 4.3 Calcular y leer posiciones

| Función | Firma verificada | Devuelve |
|---|---|---|
| `flexpanel_calculate_layout()` | `(node, [width], [height], [direction], [dirty])` | `Undefined` |
| `flexpanel_node_layout_get_position()` | `(node, [relative])` | `Struct` |

`flexpanel_node_layout_get_position(node, false)` devuelve **coordenadas absolutas**; con
`true`, relativas al padre. El struct contiene, entre otros, `left`, `top`, `width`, `height`.

### 4.4 Puente con las UI Layers

Desde una UI layer se obtiene su nodo raíz con `layer_get_flexpanel_node(layer_name)`
(firma verificada; devuelve `Pointer.FlexpanelNode` o `undefined` si la capa no es UI). Desde
ahí, toda la API de arriba aplica igual. Detalle en `02 · 04 §4`.

---

## 5. El patrón de redimensionado en runtime

Fuente: blog del presentador. Problema: cuando cambia el tamaño de la ventana, hay que
**recalcular el layout y mover las instancias** sin destruirlas ni recrearlas.

El patrón que documenta el blog:

1. Cada nodo del árbol lleva en su campo **`data`** un struct que guarda la **instancia**
   (`inst`) que lo representa.
2. Al cambiar el tamaño: `flexpanel_calculate_layout()` de nuevo, y por cada instancia se
   **actualizan `x`, `y`, `width`, `height`** con la posición nueva — **no se recrea nada**.
3. La abstracción que propone el blog son dos objetos:
   - **`obj_flexpanel`**: gestiona el **layout** (nodo, cálculo, recolocación).
   - **`obj_ui_element`**: **renderiza** (dibuja imagen/texto en el evento Draw GUI… en una
     UI layer se usa el evento **Draw**, no Draw GUI — ver `02 · 04 §3.3`).

Esqueleto ASCII (identificadores en ASCII puro, `snake_case`, locales con `_`):

```gml
// obj_ui_controller — Create Event: construye el árbol y enlaza cada nodo con su instancia
var _raiz = flexpanel_create_node({
    flexDirection: "row",
    gapRow: 8,
    padding: 12,
    width: "100%",
    nodes: [
        { name: "panel_vidas",  width: 120, height: 32 },
        { name: "panel_puntos", flex: 1,    height: 32 },
        { name: "panel_minimap", width: 160, aspectRatio: 1 }
    ]
});

// Una instancia por nodo, colocada en la posición calculada
flexpanel_calculate_layout(_raiz, display_get_gui_width(), display_get_gui_height());

var _n = 0;
repeat (flexpanel_node_get_num_children(_raiz))
{
    var _hijo = flexpanel_node_get_child(_raiz, _n);
    var _pos  = flexpanel_node_layout_get_position(_hijo, false);   // absolutas

    var _inst = instance_create_layer(_pos.left, _pos.top, "UI_HUD", obj_ui_element);

    // El campo `data` del nodo guarda la instancia: clave del resize sin recrear
    flexpanel_node_set_data(_hijo, { inst: _inst, nombre: flexpanel_node_get_name(_hijo) });
    _n++;
}

ui_raiz = _raiz;   // cachear: no buscar nodos cada frame (02·04, errores comunes nº 4)
```

```gml
// obj_ui_controller — Step Event: la ventana cambió de tamaño → recalcular y recolocar
if (window_get_width() != ui_ancho_prev || window_get_height() != ui_alto_prev)
{
    ui_ancho_prev = window_get_width();
    ui_alto_prev  = window_get_height();

    flexpanel_calculate_layout(ui_raiz, display_get_gui_width(), display_get_gui_height());

    var _n = 0;
    repeat (flexpanel_node_get_num_children(ui_raiz))
    {
        var _hijo = flexpanel_node_get_child(ui_raiz, _n);
        var _pos  = flexpanel_node_layout_get_position(_hijo, false);
        var _dat  = flexpanel_node_get_data(_hijo);

        // Actualizar x/y/w/h de la instancia existente: NUNCA recrearla
        if (_dat != undefined && _dat.inst != undefined)
        {
            _dat.inst.x = _pos.left;
            _dat.inst.y = _pos.top;
            _dat.inst.w = _pos.width;    // w/h los usa obj_ui_element al dibujar
            _dat.inst.h = _pos.height;
        }
        _n++;
    }
}
```

> El `repeat` con `flexpanel_node_get_num_children()` es el patrón de recorrido verificado;
> existe también `flexpanel_node_get_child_hash()` para búsquedas por hash. El proyecto
> descargable del blog (`flexpanel_runtime_77ebf82f5b.yyz`) implementa exactamente este
> patrón con `obj_flexpanel` / `obj_ui_element`.

---

## 6. Ejemplo terminado: el prefab oficial `pfb-MiniMap`

El caso real de UI compleja con UI Layers que la biblioteca puede documentar sin depender del
stream: el **prefab oficial** `YoYoGames/pfb-MiniMap` (GitHub, licencia **MIT**, herencia
© Opera Norway AS). Estructura del paquete:

```
pfb-MiniMap/
├── roomui/RoomUI                     ← la UI Layer del proyecto
├── Packages/io.gamemaker.minimap-1.0.0.yymps
└── MinimapRoom                        ← sala de demostración
```

Qué hace y cómo lo encaja con lo de arriba:

- **Minimapa flexible con zoom en tiempo real**, capas **Tile + Asset** configurables via
  `minimap_layers`, **marcadores de objetos rastreados**, y — clave para este capítulo —
  **usa un FlexPanel para el tamaño y la posición del área del mapa**: el layout del minimapa
  es un nodo Flex Panel, no coordenadas mágicas.
- **Requiere estar dentro de una UI Layer**: si no lo está, **se autodestruye mostrando
  `show_message()`** (comportamiento documentado del prefab; `show_message(str)` verificada en
  el runtime 2026.0.0.23). **Un minimapa por room.**
- **Renderizado**: superficie **cacheada** dibujada como sprite; para rooms de **más de 10 000
  px**, render **tileado**; **culling** de lo que no se ve; **preservación de la proporción**
  (aspect ratio) — el mismo concepto que `flexpanel_node_style_set_aspect_ratio()`.

Es el mejor «ejemplo terminado» de un componente de UI Layer reutilizable: layout (FlexPanel)
+ render (superficie cacheada) + requisitos de capa (UI Layer) + rendimiento (tiling/culling),
todo en código abierto.

---

## 7. Lo que sigue siendo desconocido del stream

Se dice tal cual, sin rodeos:

- **No existe transcripción** del stream: subtítulos limitados por rate-limiting, sin
  repositorio companion, sin lista de capítulos en la página del evento.
- Por tanto **se desconoce**: qué orden de temas siguió Gurpreet, qué código escribió en
  directo, qué errores mostró, cuánto tardó en cada parte, y qué afirmaciones hizo sobre el
  futuro editor de UI.
- Las citas de este capítulo (§3 «espina dorsal…», §5 patrón de resize) salen del **blog del
  presentador**, no del vídeo: son sus palabras documentadas, no necesariamente lo que dijo en
  directo.
- Si alguien consigue una transcripción o capturas verificables, este capítulo debe reescribirse
  al formato de los demás (contenido minuto a minuto).

---

## 8. Orden de estudio recomendado

1. **[`02 · 04 — UI Layers y Flexpanels`](../02%20-%20Novedades%202026/04%20-%20UI%20Layers%20y%20Flexpanels.md)** — la base: editor, capas globales, coordenadas GUI, Draw vs Draw GUI. Sin esto, el runtime puro no se entiende.
2. **Sección 3 de este capítulo** — el modelo mental (Yoga calcula, no renderiza) y el flujo de 4 pasos.
3. **Proyecto descargable del blog**: abre `flexpanel_runtime_77ebf82f5b.yyz` y localiza `obj_flexpanel` y `obj_ui_element` (sección 5).
4. **Manual oficial de Flex Panels** (espejo `manual-lts-2026-es`, rama Flex_Panels) — firma a firma, con la tabla de unidades y los `flexpanel_edge`.
5. **Prefab `pfb-MiniMap`** (sección 6) — cómo se empaqueta todo eso como componente reutilizable.
6. **Ejercicio propuesto** de abajo — poner el patrón en práctica.

---

## Puntos clave

1. **Este capítulo es una guía de estudio, no una transcripción**: el stream no tiene
   transcripción ni capítulos; todo aquí sale de fuentes primarias verificables (§1, §7).
2. **Cada UI Layer es un Flex Panel** que puede contener otros Flex Panels (blog LTS 2026).
3. **Flex Panel = contenedor rectangular de contenedores**: wrapper de **Yoga** que **calcula
   layouts y no renderiza nada**.
4. **Flujo de 4 pasos**: diseñar (editor Yoga o JSON del Debug Overlay) → GML → una instancia
   por nodo en las posiciones calculadas → dibujar.
5. **`flexpanel_create_node()`** acepta un struct **o un árbol JSON completo en una llamada**.
6. **`flexpanel_node_layout_get_position(node, false)`** da coordenadas **absolutas**; con
   `true`, relativas al padre.
7. **Unidades** `flexpanel_unit.point/percent/auto`: documentadas en el manual; no son entradas
   individuales del índice GmlSpec (ver §4.2).
8. **Patrón de resize**: el campo **`data`** del nodo guarda la **instancia**; al cambiar el
   tamaño se recalcula el layout y se **actualizan `x`/`y`/`w`/`h` sin recrear instancias**.
9. **Abstracción del blog**: `obj_flexpanel` (layout) frente a `obj_ui_element` (render).
10. Las funciones Flex Panel son, para el autor del blog, **«la espina dorsal de un UI editor
    venidero»**.
11. **`pfb-MiniMap`** (MIT) es el ejemplo terminado: FlexPanel para el área del mapa, **exige
    UI Layer** (se autodestruye con `show_message()` si no), uno por room, superficie cacheada,
    tiling para rooms >10 000 px, culling y aspect ratio.
12. **Disponibilidad**: UI Layers llegaron en beta **2024.13** (petición issue **#3159**) y
    están consolidadas en **LTS 2026.0**.

---

## Ejercicio propuesto

> **Objetivo:** un HUD responsive con el patrón de redimensionado de la sección 5, sin tocar
> el editor de rooms más allá de crear la capa.

**Parte A — El árbol**

1. Crea una UI Layer `UI_HUD` (Game View = Display) como en `02 · 04 §6`.
2. En el Create Event de un `obj_ui_controller`, construye el árbol de la sección 5 con
   `flexpanel_create_node()` (fila: vidas · puntos · minimapa).
3. Comprueba el layout **antes** de crear instancias: tras
   `flexpanel_calculate_layout(ui_raiz, display_get_gui_width(), display_get_gui_height())`,
   imprime con `show_debug_overlay(true)` o un `draw_text()` las `left/top/width/height` de
   cada hijo con `flexpanel_node_layout_get_position(hijo, false)`.

**Parte B — Las instancias**

4. Crea una instancia por nodo con `instance_create_layer()` y guarda `{ inst: _inst }` en el
   `data` del nodo con `flexpanel_node_set_data()`.
5. En el Draw Event de cada instancia, dibuja algo con sus `w`/`h` (rectángulo, sprite…).
6. Arrastra la ventana (o cambia la resolución con `display_set_gui_size()`) y comprueba que el
   HUD **se recoloca sin recrearse**: las mismas instancias, nuevas posiciones.

**Parte C — Estilo por código**

7. Sustituye un ancho fijo por `flexpanel_node_style_set_width(nodo, 20, flexpanel_unit.percent)`
   y recalcula: el hijo debe crecer con la ventana. Anota qué pasa si olvidas el
   `flexpanel_calculate_layout()` después.
8. Prueba `flexpanel_node_style_set_flex_direction(nodo, ...)` y `flexpanel_node_style_set_gap()`
   sobre el panel de vidas y describe el cambio.

**Parte D — Lectura crítica**

9. Abre `pfb-MiniMap` y localiza **dónde** usa su FlexPanel el tamaño/posición del área del
   mapa, y **dónde** está la autodestrucción con `show_message()` fuera de UI Layer.
10. Pregúntate: ¿qué parte de tu juego futuro necesita un layout que cambie con el tamaño de
    la ventana? Ese es tu próximo `obj_flexpanel`.

---

## Fuentes

- Página oficial del evento *Games in Progress* (descripción del stream, sin lista de capítulos) — gamesinprogress.com; vídeo: <https://www.youtube.com/watch?v=FDf10DpBgdU>
- Blog del presentador: Gurpreet S. Matharoo, *Flex Panel Functions* — <https://gamemaker.io/en/blog/flex-panel-functions> (modelo, flujo de 4 pasos, API, patrón de resize, cita «espina dorsal», enlace al proyecto `flexpanel_runtime_77ebf82f5b.yyz`)
- Prefab oficial `YoYoGames/pfb-MiniMap` — GitHub, licencia MIT (herencia © Opera Norway AS)
- Release notes LTS 2026.0 — <https://releases.gamemaker.io/release-notes/2026/0> («UI Layers And Flexpanels #3159»)
- Blog oficial *release-2024-13* (introducción de UI Layers en beta) y *lts-2026-release* (cada layer es un Flex Panel que puede contener Flex Panels)
- Petición original — <https://github.com/YoYoGames/GameMaker-Bugs/issues/3159>
- Manual oficial de Flex Panels (espejo español, rama LTS) — `09 - Manual oficial/manual-lts-2026-es/.../Flex_Panels/` (unidades `flexpanel_unit`, `flexpanel_edge`)
- Firma de cada función verificada contra `_indice/simbolos.json` (runtime 2026.0.0.23) vía `python3 "_indice/buscar.py" <función>`
- Base de la biblioteca: [`02 · 04 — UI Layers y Flexpanels`](../02%20-%20Novedades%202026/04%20-%20UI%20Layers%20y%20Flexpanels.md) · capítulo hermano del canal oficial: [`03 · 47 — Generación procedural de niveles`](47%20-%20GameMaker%20Oficial%20-%20Generaci%C3%B3n%20procedural%20de%20niveles.md)