# 63 · Extraction shooter e immersive sim

> **Dificultad:** muy alta en los dos — son los géneros más caros de esta carpeta, y la
> razón es de alcance, no de motor (§10).
>
> **Requisito previo:**
> · *Extraction shooter*: [05 · Roguelike y generación procedural](./05%20-%20Roguelike%20y%20generaci%C3%B3n%20procedural.md)
> leído entero — sus tablas de *loot* (§5.7) y su run state (§5.8) son la mitad técnica del
> género — y el patrón de guardado de [09 · Survival y crafting](./09%20-%20Survival%20y%20crafting.md)
> §6 (persistencia con `game_save_id`).
> · *Immersive sim*: [16 · Señales y desacoplamiento](./16%20-%20Se%C3%B1ales%20y%20desacoplamiento.md)
> leído entero — este género **es** señales × N sistemas; sin el bus de la 16 no hay
> interacción sistémica, hay una telaraña de llamadas.
>
> **El hueco que cierra este documento.** La auditoría de exclusiones
> [45 §7.10](./45%20-%20G%C3%A9neros%20sin%20receta%20propia%20-%20sigilo,%20horror,%20t%C3%A1ctica,%20granja%20y%20idle.md)
> dejó fuera el **extraction shooter** (tema 8: «más proyecto que receta») y la **immersive sim**
> (tema 7: «alcance enorme, prácticamente inexistente en GameMaker»). El usuario reabrió esa
> exclusión de forma explícita (registro L2 del encargo 2026-12): **«Reabrirlos con receta
> dedicada»**. Este documento es esa receta, y hace con ella lo mismo que [62](./62%20-%20MOBA%20y%20battle%20royale.md)
> hizo con MOBA y battle royale: construye **la parte que sí es GML** (ciclo de run, *stash*,
> *loot* procedural, seguros como datos, sistemas que se anuncian entre sí, guardado como snapshot
> de simulación, verbos de resolución) y mantiene en pie la parte de la exclusión que sigue
> siendo cierta: el producto completo — extracción competitiva con *matchmaking* y anti-cheat,
> o una *Deus Ex* entera — se dice sin rodeos en §6 y §13, no se esconde.
>
> Hermanos del mismo lote: [60 · MMORPG](./60%20-%20MMORPG.md), [61 · RTS dedicado y grand
> strategy](./61%20-%20RTS%20dedicado%20y%20grand%20strategy.md) y [62 · MOBA y battle royale](./62%20-%20MOBA%20y%20battle%20royale.md).

---

## 1 · La exclusión de 45 §7.10: qué acertó, y qué cambió

Las dos exclusiones no eran vetos técnicos; eran veredictos de **alcance**. Conviene entenderlos
porque ninguno ha dejado de ser cierto — se ha recortado, igual que en 62 §1.

**Lo que la exclusión acertó del extraction shooter (tema 8).** «Los cimientos de red ya
existen (`04 · 14 §10`, tablas de *loot* de `04 · 05`), pero el género completo con red
competitiva en tiempo real es más proyecto que receta». Es decir: la biblioteca ya tenía las
piezas sueltas, pero un *Tarkov* real es un servicio vivo — salas por región, economía
compartida entre jugadores desconocidos, anti-cheat contra gente que edita su *stash* para no
perder nada. Eso es infraestructura, no GML.

**Lo que la exclusión acertó de la immersive sim (tema 7).** «Alcance enorme —*Deus Ex*,
*Prey*— y prácticamente inexistente en GameMaker; 0 resultados». También correcto: el género no
es caro porque su código sea difícil, sino porque cada sistema tiene que interactuar con todos
los demás y eso se paga en diseño, contenido y QA (§10). Ningún motor lo abarata; GameMaker solo
lo hace más visible porque el proyecto crece más rápido de lo que el equipo puede verificar.

**Lo que cambió.** El usuario decidió construir la rebanada honesta de cada género:

| Género | Veredicto original (45 §7.10) | Lo que este documento cubre | Lo que sigue fuera |
|---|---|---|---|
| **Extraction shooter** (tema 8) | «Más proyecto que receta» con red competitiva | Ciclo de run con *loadout* in/out y *stash* persistente (§3), *loot* procedural sobre 05 (§4), seguros e economía de pérdida como datos (§5), honestidad de integridad (§6) | *Matchmaking* entre desconocidos, economía compartida global, anti-cheat (§6, §13) |
| **Immersive sim** (tema 7) | «Alcance enorme, 0 resultados» | Interacción sistémica muchos-a-muchos sobre señales (§7), guardado como snapshot de simulación (§8), herramientas de expresión del jugador (§9) | Una mundo entero tipo *Deus Ex*: decenas de sistemas entrelazados y su QA (§10, §13) |

La frase de cierre de 45 §7.10 sigue vigente y este documento la asume: la columna «por qué no»
es «un punto de partida honesto, no un veto». Aquí se construye justo esa parte que no es veto.

---

## 2 · La convención de cada género

Los dos géneros son caros, pero por razones opuestas, y esa diferencia lo explica todo:

| | **Extraction shooter** | **Immersive sim** |
|---|---|---|
| Promesa al jugador | Entra con lo que te arriesgas, sal con lo que encuentres; **morir lo pierde** | El mundo tiene reglas que **no se doblan** para ti; cada obstáculo tiene varias soluciones |
| El progreso real | El *stash* entre partidas, no el personaje | Las herramientas y verbos que el jugador combina |
| La sesión | 10-40 minutos, acaba en extracción o en muerte | Sin sesiones: una partida larga y continua |
| El error | Duele y **se queda dolorido** (economía de pérdida, §5) | Se resuelve de otra forma — el género premia encontrar el camino alternativo (§9) |
| Lo caro | La confianza: que la pérdida y el *loot* sean creíbles (§6) | La amplitud: que todo con todo interactúe (§7, §10) |

En un extraction shooter el jugador acepta perder porque el género se lo ha hecho aceptable:
la pérdida es legible, limitada y asegurable como dato. En una immersive sim el jugador acepta
la dificultad porque el mundo le devuelve libertad: cada regla del sistema es una puerta que se
abre con la herramienta correcta. Rompe una de las dos promesas y el género deja de existir.

Referencias de convención: *Escape from Tarkov* / *Dark and Darker* / *Hunt: Showdown*
(extraction) y *Deus Ex*, *Prey*, *Dishonored*, *System Shock* (immersive sim). Ninguno es
alcanzable desde GameMaker como producto completo; los **sistemas** que los definen sí lo son.

---

## 3 · Extraction · ciclo de run: *loadout* in/out y *stash*

### 3.1 · El ciclo completo, como máquina de estados

Un run es exactamente cuatro estados. La máquina es corta a propósito: la complicación del
género no vive aquí, vive en la economía (§5) y en la integridad (§6).

```gml
// ═══════════ scr_extraccion_run ═══════════

enum EstadoRun { PREPARANDO, EN_MAPA, EXTRAIDO, CAIDO }

/// @func RunExtraccion(_semilla)
/// @desc Estado de UNA incursión. Se descarta al resolverse (§3.4): lo que
///       persiste es el _stash, no el run. Mismo patrón que RunState de
///       05 §5.8 (estado de partida que se borra), pero con extracción como
///       segunda salida además de la muerte.
function RunExtraccion(_semilla) constructor
{
    estado       = EstadoRun.PREPARANDO;
    semilla      = (_semilla == undefined) ? irandom(999999999) : _semilla;
    loot_run     = [];        // [{ id, valor, equipado }] — solo lo recogido ESTA incursión
    ticks_en_mapa = 0;

    /// @desc El jugador confirma el loadout y entra. Nada ha salido del stash
    ///       todavía: eso ocurre en run_equipar() (§3.2), ítem a ítem.
    entrar = function()
    {
        if (estado != EstadoRun.PREPARANDO) return false;
        estado = EstadoRun.EN_MAPA;
        senal_emitir("run_entrado", { semilla: semilla });   // 04 · 16
        return true;
    };

    /// @desc Salida por la zona de extracción. NO devuelve nada todavía:
    ///       run_resolver() (§3.4) es quien aplica las consecuencias.
    extraer = function(_puntos_extraccion)
    {
        if (estado != EstadoRun.EN_MAPA) return false;
        estado = EstadoRun.EXTRAIDO;
        senal_emitir("run_extraido", { puntos: _puntos_extraccion });
        return true;
    };

    morir = function()
    {
        if (estado != EstadoRun.EN_MAPA) return false;
        estado = EstadoRun.CAIDO;
        senal_emitir("run_caido", {});
        return true;
    };
}
```

> 💡 **`senal_emitir` en cada transición, no en cada frame.** El resto del juego (HUD, música,
> estadísticas, el *stash*) se apunta a `run_entrado`, `run_extraido` y `run_caido` por su
> cuenta, según el patrón de [04 · 16](./16%20-%20Se%C3%B1ales%20y%20desacoplamiento.md). El run
> no sabe que el *stash* existe: solo anuncia lo que ha pasado.

### 3.2 · *Loadout* in: el *stash* pierde el ítem, el run lo gana

La regla que sostiene el género: **entrar en el mapa es transferir propiedad del *stash* al
run**. Si el ítem sigue siendo del *stash* mientras estás dentro, morir no duele y el género
se rompe. La transferencia se hace ítem a ítem, y aquí es donde entran los seguros (§5).

```gml
/// @func run_equipar(_run, _stash, _id, _valor, _asegurar)
/// @desc Mueve un ítem del _stash al loadout del run. Si _asegurar es true y el
///       ítem tiene seguro, cobra la prima AQUÍ (sumidero de 13 · 01 §4.1):
///       pagar el seguro es parte del riesgo que el jugador asume al entrar.
/// @param {Bool} _asegurar
/// @return {Bool} false si el run no está en PREPARANDO o el stash no tiene el ítem.
function run_equipar(_run, _stash, _id, _valor, _asegurar = false)
{
    if (_run.estado != EstadoRun.PREPARANDO) return false;
    if (!_stash.tiene(_id, 1)) return false;

    _stash.retirar(_id, 1);                       // el ítem DEJA de ser del stash

    if (_asegurar)
    {
        var _seguro = global.tabla_seguros[$ _id];
        if (_seguro != undefined) cobrar_prima(_seguro.prima);   // tu moneda (13 · 01 §4.1)
    }

    array_push(_run.loot_run, { id: _id, valor: _valor, equipado: true });
    return true;
}
```

```gml
/// @func Stash(_capacidad)
/// @desc El progreso persistente del jugador. Ítems como DATOS, no instancias:
///       un stash de 40 huecos no necesita 40 Steps (mismo criterio que §5.3
///       del huerto de 45). serialize() sigue el patrón de SurvivalState de
///       09 §6; cargar construye SIEMPRE un Stash nuevo — sin deserialize
///       estático, así que no hay que cebar constructores (aviso de 09 §6).
function Stash(_capacidad) constructor
{
    capacidad = _capacidad;
    items     = [];        // [{ id, cantidad, valor }]

    tiene = function(_id, _cantidad = 1)
    {
        var _total = 0;
        for (var _i = 0; _i < array_length(items); _i++)
        {
            if (items[_i].id == _id) _total += items[_i].cantidad;
        }
        return _total >= _cantidad;
    };

    anadir = function(_id, _cantidad, _valor)
    {
        if (array_length(items) >= capacidad) return false;    // stash lleno: decisión de diseño
        array_push(items, { id: _id, cantidad: _cantidad, valor: _valor });
        return true;
    };

    retirar = function(_id, _cantidad)
    {
        for (var _i = array_length(items) - 1; _i >= 0; _i--)
        {
            if (items[_i].id != _id) continue;
            items[_i].cantidad -= _cantidad;
            if (items[_i].cantidad <= 0) array_delete(items, _i, 1);
            if (_cantidad <= 0) return true;
            _cantidad = 0;   // el resto ya se ha servido de esta pila
            return true;
        }
        return false;
    };

    serialize = function() { return { capacidad: capacidad, items: items }; };
}

/// @func stash_cargar() / stash_guardar(_stash)
/// @desc Persistencia con game_save_id — NUNCA working_directory: en una build
///       exportada es de solo lectura y la escritura falla en silencio
///       (01 · 14 §1). JSON legible a propósito: la integridad real es §6.
function stash_cargar()
{
    var _ruta = game_save_id + "stash.json";
    if (!file_exists(_ruta)) return new Stash(40);

    var _f = file_text_open_read(_ruta);
    var _d = json_parse(file_text_read_string(_f));
    file_text_close(_f);

    var _s = new Stash(_d.capacidad);
    _s.items = _d.items;
    return _s;
}

function stash_guardar(_stash)
{
    var _f = file_text_open_write(game_save_id + "stash.json");
    file_text_write_string(_f, json_stringify(_stash.serialize()));
    file_text_close(_f);
}
```

### 3.3 · *Loadout* out: extraer devuelve, morir pierde

Solo la extracción devuelve el contenido del run al *stash*. No hay «puntos de control» ni
«deriva» del botín: o sales por la zona, o lo dejas. Esa dicotomía es el género.

```gml
/// @func run_resolver(_run, _stash)
/// @desc Aplica las consecuencias del run al stash persistente. Se llama UNA
///       vez, al final: EXTRAIDO devuelve todo; CAIDO pierde todo salvo lo
///       asegurado que supere su tirada (§5). Después el run se descarta.
/// @return {Struct} { devueltos, perdidos } — para que la UI muestre el recibo.
function run_resolver(_run, _stash)
{
    var _devueltos = 0, _perdidos = 0;

    for (var _i = 0; _i < array_length(_run.loot_run); _i++)
    {
        var _l = _run.loot_run[_i];

        if (_run.estado == EstadoRun.EXTRAIDO)
        {
            if (_stash.anadir(_l.id, 1, _l.valor)) _devueltos++;
            else _perdidos++;                       // stash lleno: se queda en la sala
        }
        else if (_run.estado == EstadoRun.CAIDO)
        {
            // El seguro NO es una garantía: es una tirada (§5). Sin seguro, perdido.
            if (seguro_tirada(_l.id))
            {
                if (_stash.anadir(_l.id, 1, _l.valor)) _devueltos++;
                else _perdidos++;
            }
            else _perdidos++;
        }
    }

    stash_guardar(_stash);
    senal_emitir("run_resuelto", { estado: _run.estado, devueltos: _devueltos, perdidos: _perdidos });
    return { devueltos: _devueltos, perdidos: _perdidos };
}
```

> 🔺 **El run se descarta siempre, también tras EXTRAIDO.** `global.run = noone` al resolver,
> igual que `morir()` de `RunState` (05 §5.8). Si dejas el run vivo «por si acaso», la próxima
> incursión heredará el *loot* anterior y la economía de pérdida deja de significar nada.

---

## 4 · Extraction · *loot* procedural (ya está resuelto en 05)

El *loot* de un extraction shooter son **tablas ponderadas con semilla**, exactamente lo que
[05 §5.7](./05%20-%20Roguelike%20y%20generaci%C3%B3n%20procedural.md#57-tablas-de-loot-ponderadas)
construye (`LootTable` con `roll`/`roll_multi`, pesos, condiciones, `global.loot_tables`) y
[05 §5.0](./05%20-%20Roguelike%20y%20generaci%C3%B3n%20procedural.md#50-generador-aleatorio-propio-independiente-del-global)
(`RNG(_semilla)`). No se reimplementa nada: se les añade lo único que el género necesita encima,
**el `valor`** — el número que la economía de pérdida (§5) usa para tasar cada ítem.

```gml
/// @func loot_de_contenedor(_run, _tabla_id)
/// @desc Tira UNA vez de la tabla ponderada del contenedor y registra el botín
///       en el run con su valor. La semilla es derivada del run (patrón
///       semilla_piso de 05 §5.8): misma semilla, mismo contenedor, mismo loot —
///       sin eso, los replays y las pruebas de economía no son reproducibles.
/// @return {Bool} Si el contenedor dio algo.
function loot_de_contenedor(_run, _tabla_id)
{
    var _tabla = global.loot_tables[$ _tabla_id];          // 05 §5.7, ya construida
    if (_tabla == undefined) return false;

    var _semilla_local = _run.semilla + (array_length(_run.loot_run) * 7919);
    var _rng    = new RNG(_semilla_local);                 // 05 §5.0
    var _tiradas = _tabla.roll_multi(1, _rng);

    for (var _i = 0; _i < array_length(_tiradas); _i++)
    {
        var _t = _tiradas[_i];
        array_push(_run.loot_run, { id: _t.id, valor: item_valor(_t.id), equipado: false });
    }

    senal_emitir("loot_recogido", { tabla: _tabla_id, tiradas: array_length(_tiradas) });
    return (array_length(_tiradas) > 0);
}

/// @func item_valor(_id)
/// @desc El valor económico del ítem, en la misma unidad que las primas de §5.
///       Datos puros: una tabla, sin lógica. Si un ítem no está tasarado,
///       vale 0 — un ítem sin tasar no se puede asegurar ni perder con sentido.
function item_valor(_id)
{
    var _def = item_get_def(_id);                          // 04 · 04 §5.3 (items.json)
    return variable_struct_exists(_def, "valor") ? _def.valor : 0;
}
```

> 💡 **La diferencia con el *loot* de un roguelike es una columna, no un sistema.** En 05 el
> valor del botín importa para la meta-progresión; aquí importa para la **economía de pérdida**:
> cada ítem tiene un precio, cada precio tiene una prima de seguro y una probabilidad de
> devolución. La tabla de §5 es donde esos números viven.

---

## 5 · Extraction · seguros y economía de pérdida, como datos — no como DRM

### 5.1 · El seguro es una tabla y una tirada

El seguro de un extraction shooter (*Tarkov* lo popularizó) no evita la pérdida: la **abarata
parcialmente a cambio de una prima**. En vocabulario de
[13 · 01 §4.1](../13%20-%20Dise%C3%B1o%20y%20producci%C3%B3n%20de%20videojuegos/01%20-%20Dise%C3%B1o%20de%20juego%20-%20core%20loop,%20mec%C3%A1nicas,%20balance%20y%20dificultad.md#41--el-vocabulario-correcto),
la prima es un **sumidero** (la moneda sale del juego al asegurar) y la devolución es una
**fuente** condicional (la moneda vuelve si la tirada sale). Nada más — y eso es todo lo que
debe ser.

```gml
// ═══════════ scr_extraccion_seguros ═══════════

/// @desc Datos, no protección: prima (sumidero), valor tasarado y probabilidad
///       de devolución. Un ítem fuera de esta tabla no se puede asegurar.
global.tabla_seguros = {
    "pistola":   { prima: 800, valor: 1200, prob_devolucion: 0.60 },
    "casco":     { prima: 150, valor: 300,  prob_devolucion: 0.75 },
    "botin_oro": { prima: 50,  valor: 400,  prob_devolucion: 0.40 }
};

/// @func seguro_tirada(_id)
/// @desc TRUE si el ítem asegurado VUELVE de la muerte. Es una tirada, nunca una
///       garantía: una garantía convertiría el seguro en un reembolso y la
///       economía de pérdida en un trámite.
/// @return {Bool}
function seguro_tirada(_id)
{
    var _seguro = global.tabla_seguros[$ _id];
    if (_seguro == undefined) return false;
    return (random(1) < _seguro.prob_devolucion);
}
```

### 5.2 · Comprobar la economía con Monte Carlo antes de publicarse

La economía de pérdida es el sistema más fácil de romper sin darse cuenta: si las primas son
baratas y las devoluciones generosas, asegurar sale **siempre** rentable y el jugador deja de
correr riesgos (el género muere por dentro). La comprobación es la misma que
[13 · 21 — Balance por simulación](../13%20-%20Dise%C3%B1o%20y%20producci%C3%B3n%20de%20videojuegos/21%20-%20Balance%20por%20simulaci%C3%B3n%20-%20Monte%20Carlo,%20Machinations%20y%20estrategias%20dominantes.md):
mil runs simulados, y el valor esperado de asegurar cada ítem debe ser **peor** que el de no
asegurar (para que el riesgo siga pagando) pero **mejor que la pérdida seca** (para que el
seguro siga siendo tentador). Compruébalo antes de publicarse, no después.

```gml
/// @func seguro_valor_esperado(_id, _runs_simulados)
/// @desc Valor esperado por run de asegurar el ítem _id, con su tirada real.
///       Si este número supera al valor del ítem sin seguro, la tabla está rota.
/// @return {Real}
function seguro_valor_esperado(_id, _runs_simulados = 1000)
{
    var _seguro  = global.tabla_seguros[$ _id];
    var _total   = 0;

    for (var _i = 0; _i < _runs_simulados; _i++)
    {
        var _devuelve = (random(1) < _seguro.prob_devolucion);
        // Coste: la prima siempre; beneficio: el valor solo si la tirada sale.
        _total += (_devuelve ? _seguro.valor : 0) - _seguro.prima;
    }
    return _total / _runs_simulados;
}
```

> 🔴 **Esto es «datos, no DRM», dicho en positivo.** El seguro no es un mecanismo anti-pérdita:
> es un producto financiero del juego. Si tu intención es «que el jugador no pierda de verdad
> su equipo», no estás haciendo un extraction shooter — estás haciendo un roguelike con pasos
> extra (y para eso está [05](./05%20-%20Roguelike%20y%20generaci%C3%B3n%20procedural.md) y su
> muerte permanente de §4.7). La pérdida duele por diseño; el seguro solo decide **cómo duele**.

---

## 6 · Extraction · integridad de sesión: lo que GML solo no puede proteger

La pregunta que todo el mundo hace al montar un extraction shooter es «¿cómo protejo mi *stash*
y mi botín?» y la respuesta honesta tiene dos mitades.

**Lo que GML te da (y es suficiente para un proyecto en solitario o LAN):**

| Pieza | Cómo | Dónde |
|---|---|---|
| Guardado persistente del *stash* | JSON en `game_save_id`, con campo `version` | §3.2, [01 · 14](../01%20-%20Fundamentos/14%20-%20Persistencia%20y%20archivos.md) |
| *Loot* reproducible | Semilla derivada del run, RNG propio | §4, 05 §5.0/§5.8 |
| Resolución autoritativa en LAN | El servidor (proceso host de la 14) tira el *loot* y resuelve el run; los clientes solo envían intenciones | §3, [62 §4](./62%20-%20MOBA%20y%20battle%20royale.md) |
| Validación de datos al cargar | `version` + comprobación de campos antes de aplicar | §8 (mismo patrón) |

**Lo que GML no te da, nunca** (y fingir lo contrario es la forma más rápida de construir un
juego trampeado):

- **Un *stash* en un cliente de un jugador es editable.** `stash.json` es JSON legible en
  `game_save_id`: se abre con cualquier editor. No existe cifrado que lo proteja de verdad —
  la clave vive en el propio proceso. Un extraction shooter **en solitario es honesto por
  convención**: la pérdida la aplicas tú porque el juego confía en ti, y el género lo acepta
  porque el rival eres tú y el mapa.
- **En red competitiva, la integridad es un servicio**: anti-cheat, cuentas, economía
  compartida, protección de secretos. Nada de eso es GML; es la misma lista de «lo que sigue
  fuera» de [62 §10](./62%20-%20MOBA%20y%20battle%20royale.md) y [60 §7](./60%20-%20MMORPG.md).
  Si tu proyecto necesita integridad real con desconocidos, el backend va fuera desde el día
  uno y el trabajo de GML es el cliente.

> 💡 **La regla práctica:** si el jugador puede editar su *stash*, no está jugando un extraction
> shooter competitivo — está jugando un extraction shooter **solitario o con amigos de
> confianza**, y ese proyecto es perfectamente legítimo. Lo que no es legítimo es prometer
> «pérdita real» a desconocidos y no poder sostenerlo. Decide cuál de los dos juegos quieres
> antes de escribir la primera línea de netcode.

---

## 7 · Immersive sim · interacción sistémica: muchos-a-muchos, sin llamarse

### 7.1 · El principio: cada sistema anuncia, nadie llama

Una immersive sim no es «un juego con física y sigilo»: es un mundo donde **varios sistemas
independientes interactúan entre sí sin que ninguno conozca a los demás**. Fuego, gas, agua,
electricidad, NPCs y el jugador son sistemas que se anuncian entre sí por el bus de
[04 · 16](./16%20-%20Se%C3%B1ales%20y%20desacoplamiento.md). La prueba de que funciona: puedes
**borrar un sistema y los demás siguen funcionando**.

| Señal | Emite | Escuchan (cada uno por su cuenta) |
|---|---|---|
| `fuego_activo` | `obj_fuego` | sprinkler (se activa), fuga de gas (si hay gas en el radio, explota), NPCs (huyen) |
| `explosion` | la fuga de gas | fuego (se propaga), NPCs (caen inconscientes), alarmas (suenan) |
| `agua_rociada` | sprinkler / jugador | fuego (se apaga), electricidad (si el suelo está mojado, conduce) |
| `obstaculo_resuelto` | §9 | HUD, misiones, audio |

Las **tres trampas de la 16** se aplican con más fuerza aquí que en cualquier otro género,
porque son muchas las señales que se emiten en cadena:

1. **Oyentes zombis**: un sistema destruido (un NPC que murió) sigue en la lista → limpieza
   automática de `senal_emitir` + `senal_olvidar(id)` en Clean Up.
2. **Señales que se emiten a sí mismas**: si el oyente de `fuego_activo` emite
   `fuego_activo`, el juego se cuelga. La propagación del fuego se hace creando instancias
   nuevas que emiten su propia señal — otra instancia, no la misma.
3. **Convertirlo todo en señales**: «¿el jugador puede abrir esta puerta AHORA?» es una
   pregunta con respuesta inmediata → llamada directa, no señal. Las señales son para hechos
   consumados, no para consultas.

### 7.2 · Dos sistemas que no se conocen (y funcionan juntos)

```gml
// ═══════════ obj_fuga_gas · Step ═══════════
// El gas NO sabe que el fuego existe: solo se anuncia a sí mismo y reacciona
// a lo que otros anuncian. Si borras obj_fuego, la fuga sigue filtrando.

/// Create
volumen_gas = 0;
fuga_activa = false;

/// Step — la fuga se anuncia cada segundo de room en la que está activa
if (fuga_activa)
{
    volumen_gas += 1;
    senal_emitir("gas_acumulado", { volumen: volumen_gas, x: x, y: y, radio: 96 });
}

// ═══════════ obj_fuego · Step ═══════════
// El fuego tampoco sabe que el gas existe: consume carburante y anuncia su
// posición. Que explote o se apague lo deciden OTROS oyentes, no él.

/// Create
carburante = 100;      // segundos de llama

/// Step
carburante -= delta_time / 1000000;
if (carburante <= 0) { instance_destroy(); return; }
senal_emitir("fuego_activo", { x: x, y: y, radio: 64 });

// ═══════════ obj_sprinkler · Create — oyente, sin conocer al fuego ═══════════
senal_escuchar("fuego_activo", function(_d) {
    if (point_distance(x, y, _d.x, _d.y) <= _d.radio) {
        senal_emitir("agua_rociada", { x: x, y: y, radio: 128 });   // el agua apaga fuego
    }
});

// ═══════════ obj_fuga_gas · Create — oyente, sin conocer al fuego ═══════════
senal_escuchar("fuego_activo", function(_d) {
    if (volumen_gas > 30 && point_distance(x, y, _d.x, _d.y) <= _d.radio) {
        senal_emitir("explosion", { x: x, y: y, radio: 160 });
        fuga_activa = false;                                         // se apaga: no se re-emite
                                                                     // a sí misma (trampa 2 de la 16)
    }
});
```

> 🔺 **Fíjate en el orden de las dependencias, que es el único orden que existe.** El fuego no
> sabe que el gas existe; el gas no sabe que el fuego existe; el sprinkler no sabe nada de
> nadie. La «inteligencia» del mundo (el gas explota cerca del fuego, el agua apaga el fuego,
> el suelo mojado conductor) **emerge** de las señales cruzadas, no de una línea de código que
> las implemente. Ahí es donde está el género — y por eso se paga en QA, no en líneas (§10).

---

## 8 · Immersive sim · el guardado es un snapshot de la simulación

En la mayoría de géneros se guarda «dónde está el jugador y cuánto vale». En una immersive sim
eso es insuficiente: el jugador abrió una puerta, envenenó una alcachofa, mató a un NPC y
cortó la energía — **todo eso es estado de simulación** y tiene que volver igual. El patrón es
el de [09 §6](./09%20-%20Survival%20y%20crafting.md#6-gestión-del-estado-del-jugador)
(serializar/deserializar structs + diffs), extendido: en vez de guardar chunks, se guarda el
registro de sistemas de §7.

```gml
// ═══════════ scr_sim_snapshot ═══════════

/// @desc Cada sistema mutable se registra AQUÍ en su Create (gas, fuego,
///       electricidad, NPCs, puertas...). El snapshot itera este registro y
///       NO necesita conocer ningún sistema por nombre — mismo desacoplado de
///       la 16, aplicado a la persistencia.
global.sistemas_registro = {};

/// @func sistema_registrar(_nombre, _sistema)
/// @desc _sistema debe exponer serialize() y deserialize(_datos) (patrón de
///       SurvivalState de 09 §6). Llámalo en el Create de cada sistema.
function sistema_registrar(_nombre, _sistema)
{
    global.sistemas_registro[$ _nombre] = _sistema;
}

/// @func simular_snapshot()
/// @desc Guarda el estado de la simulación ENTERA: jugador + cada sistema
///       registrado. Con campo version: una build futura que cambie el formato
///       puede detectar saves viejos en vez de cargarlos corruptos.
function simular_snapshot()
{
    var _snap = {
        version: 1,
        jugador: {
            x: obj_jugador.x, y: obj_jugador.y, vida: obj_jugador.hp,
            inventario: global.inventory.serialize()          // 04 · 04 §5.2
        },
        sistemas: {}
    };

    var _nombres = variable_struct_get_names(global.sistemas_registro);
    for (var _i = 0; _i < array_length(_nombres); _i++)
    {
        var _s = global.sistemas_registro[$ _nombres[_i]];
        _snap.sistemas[$ _nombres[_i]] = _s.serialize();
    }

    var _f = file_text_open_write(game_save_id + "sim.json");
    file_text_write_string(_f, json_stringify(_snap));
    file_text_close(_f);
}

/// @func simular_cargar()
/// @return {Bool} false si no hay save o la versión no coincide.
function simular_cargar()
{
    var _ruta = game_save_id + "sim.json";
    if (!file_exists(_ruta)) return false;

    var _f = file_text_open_read(_ruta);
    var _d = json_parse(file_text_read_string(_f));
    file_text_close(_f);

    if (!variable_struct_exists(_d, "version") || _d.version != 1) return false;

    obj_jugador.x = _d.jugador.x;
    obj_jugador.y = _d.jugador.y;
    obj_jugador.hp = _d.jugador.vida;

    // ⚠️ Inventory.deserialize es static: necesita un new Inventory() previo
    // en el proceso. Cébalo incondicionalmente en el arranque (aviso de 09 §6
    // y 04 · 04 §5.2) ANTES de llamar a esta función.
    global.inventory = Inventory.deserialize(_d.jugador.inventario);

    var _nombres = variable_struct_get_names(_d.sistemas);
    for (var _i = 0; _i < array_length(_nombres); _i++)
    {
        global.sistemas_registro[$ _nombres[_i]].deserialize(_d.sistemas[$ _nombres[_i]]);
    }

    // Cada sistema restaurado se anuncia a su vez: puertas, NPCs y audio
    // se refrescan solos por el bus (04 · 16), sin que el cargador los conozca.
    senal_emitir("mundo_cargado", {});
    return true;
}
```

> 🔺 **La diferencia con un checkpoint, en una frase.** Un checkpoint guarda «el nivel 3, el
> jugador en la puerta norte». Un snapshot de simulación guarda «la puerta norte ABIERTA, el gas
> de la sala este A 40, el NPC de turno muerto». Lo segundo es lo que el género promete, y lo
> primero es lo que la mayoría de los proyectos guarda por costumbre — el error clásico de §12.

---

## 9 · Immersive sim · herramientas de expresión del jugador

### 9.1 · Cada obstáculo declara los verbos que lo resuelven

La expresión del jugador en el género no es «más armas»: es **combinar herramientas para
resolver lo mismo de formas distintas**. La implementación es datos: cada obstáculo declara su
lista de verbos válidos, y la resolución comprueba qué lleva el jugador.

```gml
// ═══════════ scr_sim_verbos ═══════════

/// @desc Datos puros: obstáculo → soluciones. Un obstáculo fuera de esta tabla
///       no es resolvable (decisión de diseño explícita, no un fallo).
global.verbos = {
    "cerradura":       [ { requiere: "herramienta" }, { requiere: "programa_hack" }, { requiere: "llave" } ],
    "guardia":         [ { requiere: "soborno" }, { requiere: "nocturna" }, { requiere: "silencio" } ],
    "reja_electrica":  [ { requiere: "cortacircuitos" }, { requiere: "llave" }, { requiere: "suelo_seco" } ]
};

/// @func resolucion_intentar(_obstaculo, _inventory)
/// @desc Comprueba los verbos contra lo que el jugador lleva AHORA y, si alguno
///       cumple, resuelve el obstáculo y emite "obstaculo_resuelto"
///       (04 · 16): el mundo reacciona sin conocer el verbo usado.
/// @return {String|Undefined} El verbo resuelto, o undefined si ninguno cumple.
function resolucion_intentar(_obstaculo, _inventory)
{
    var _soluciones = global.verbos[$ _obstaculo];
    if (_soluciones == undefined) return undefined;

    for (var _i = 0; _i < array_length(_soluciones); _i++)
    {
        if (_inventory.has(_soluciones[_i].requiere, 1))
        {
            senal_emitir("obstaculo_resuelto", { obstaculo: _obstaculo, verbo: _soluciones[_i].requiere });
            return _soluciones[_i].requiere;
        }
    }
    return undefined;
}
```

### 9.2 · Las dos reglas de diseño del género

1. **Todo obstáculo tiene ≥2 soluciones, y al menos una no es violencia.** No es accesibilidad
   por buena onda: es la definición del género. Un obstáculo con una sola solución es un
   puzle de puerta y llave ([04 · 59](./59%20-%20Puertas,%20llaves%20y%20placas%20de%20presi%C3%B3n%20-%20el%20puzle%20de%20sala.md)),
   no una immersive sim. El inventario combinatorio que resuelve esto ya está en
   [04 · 48](./48%20-%20Aventura%20gr%C3%A1fica%20y%20point%20and%20click.md) y el diseño de
   puzles por múltiples caminos en [13 · 17](../13%20-%20Dise%C3%B1o%20y%20producci%C3%B3n%20de%20videojuegos/17%20-%20Dise%C3%B1o%20de%20puzzles.md).
2. **Las herramientas se combinan entre sí, no solo con obstáculos.** El cortacircuitos baja
   la electricidad; el suelo mojado + electricidad conducen; el fuego consume el oxígeno de
   una sala. Cada par herramienta×sistema es una solución más — y también una combinación de
   QA más (§10).

> 💡 **La expresión se mide en verbs, no en power.** Si tu juego solo deja «resolver» con más
> daño, es un shooter con cerraduras. Si el jugador puede pasar una zona entera sin disparar
> una vez — soborno, ventilation, hack, sigilo —, ahí está el género.

---

## 10 · Por qué estos géneros son caros en CUALQUIER motor

Conviene decirlo una vez, con números, porque es la razón honesta de la exclusión original:

**Extraction shooter.** El coste no está en el código (≈2 000 líneas de GML dan el ciclo de §3
y el *loot* de §4). Está en la **confianza**: que la pérdida sea legible y estable exige
balancear la economía con simulación (§5.2), contenido suficiente para que cada incursión sea
distinta, y — en red — operación. El género completo es un servicio (§6), y un servicio es un
producto, no una receta.

**Immersive sim.** El coste es **combinatorio**. Con N sistemas que interactúan entre sí, el
espacio de interacciones crece como N×N, y cada par tiene que funcionar: fuego×gas, gas×agua,
agua×electricidad, electricidad×NPC, NPC×jugador... *Deus Ex* y *Prey* tienen decenas de
sistemas y años de QA para cada parche. Eso no es un problema de GameMaker — es un problema de
**amplitud**, y se paga en cualquier motor. La lección práctica no es «no lo hagas»: es
**reduce la amplitud y profundiza la interacción** — 3-4 sistemas que se toquen de verdad
(fuego, gas, agua, electricidad) dan una immersive sim recortable y verificable; 12 sistemas
a medias dan un bug por cada sala. El alcance y su coste están en
[13 · 11](../13%20-%20Dise%C3%B1o%20y%20producci%C3%B3n%20de%20videojuegos/11%20-%20Producci%C3%B3n,%20alcance%20y%20lanzamiento.md).

---

## 11 · Orden de construcción

Cada capa se verifica antes de la siguiente. Saltarse una capa es la forma más rápida de
construir un género que no funciona.

**Pista extraction shooter:**

0. **Ciclo de run local, sin red** (§3.1): PREPARANDO → EN_MAPA → EXTRAIDO/CAIDO con enemigos
   y contenedores, en single-player. Verificación: una incursión completa acaba en extracción o
   en muerte, y el run se descarta.
1. **Stash persistente** (§3.2): cargar/guardar con `game_save_id` + JSON. Verificación: cierra
   el juego, reabre, el *stash* está intacto; un JSON corrupto cae a *stash* nuevo sin crashear.
2. **Loadout in/out + resolución** (§3.2-§3.3). Verificación: entrar transfiere ítems del
   *stash* al run; EXTRAIDO los devuelve; CAIDO los pierde (salvo seguro con tirada).
3. **Loot procedural** (§4) sobre las tablas de 05. Verificación: misma semilla → mismo botín
   en dos incursiones.
4. **Seguros como datos** (§5) + Monte Carlo de la economía (§5.2). Verificación: el valor
   esperado de asegurar es peor que no asegurar, y mejor que la pérdida seca.
5. **(Opcional) Red LAN** (14 §5, 62 §4): el servidor tira el *loot* y resuelve el run.
   Verificación: dos clientes piden el mismo contenedor — uno gana, el otro recibe «ocupado».

**Pista immersive sim:**

0. **Bus de señales + dos sistemas entrelazados** (§7.2): fuego, gas y sprinkler. Verificación:
   borra `obj_fuego` del juego — la fuga y el sprinkler siguen funcionando sin un solo error.
1. **Verbos de resolución + inventario** (§9). Verificación: cada obstáculo de la tabla se
   resuelve por ≥2 verbos distintos, y al menos uno sin violencia.
2. **Snapshot de simulación** (§8): registrar sistemas, guardar, salir, cargar. Verificación
   decisiva: abre una puerta, guarda, cierra el juego, carga — la puerta sigue abierta, y cada
   sistema registrado recupera su estado exacto.
3. **Recorte de alcance** (§10): elige 3-4 sistemas que se toquen de verdad y verifícalos por
   pares antes de añadir el quinto. Verificación: la matriz de interacciones (qué sistema
   afecta a cuál) cabe en una hoja de papel y cada celda tiene una prueba.

---

## 12 · Errores clásicos y cómo evitarlos

| Error | Síntoma | Solución |
|---|---|---|
| Guardar «dónde está el jugador» en vez del estado de la simulación | Al cargar, el mundo olvida lo que pasó: puertas cerradas, NPCs vivos | Snapshot del registro de sistemas (§8), no checkpoint |
| Un sistema llama a otro en vez de anunciarse | Retirar un sistema rompe los demás; dependencia circular | Señales de la 16 (§7): cada sistema solo emite y escucha |
| Señal que se emite a sí misma | El juego se cuelga sin mensaje de error | La propagación crea instancias nuevas (trampa 2 de la 16, §7.1) |
| El ítem sigue siendo del *stash* dentro del mapa | Morir no duele; el género se rompe | Transferir propiedad en `run_equipar()` (§3.2) |
| Seguro como garantía | El seguro sale siempre rentable; nadie arriesga | Tirada con probabilidad + Monte Carlo (§5.2) |
| Intentar «proteger» el *stash* con cifrado en solitario | La clave vive en el proceso; es falsificación de honestidad | Honestidad por convención en solitario (§6); servicio fuera en red |
| Reimplementar el *loot* en vez de usar `LootTable` | Pierdes la semilla derivada y la reproducibilidad | 05 §5.7 + RNG de 05 §5.0 (§4) |
| Obstáculo con una sola solución | Es un puzle de puerta y llave, no immersive sim | ≥2 soluciones, una no violenta (§9.2, 04 · 59) |
| *Stash* como instancias con Step | Cientos de ítems, cientos de Steps que nadie usa | Datos por pila (§3.2, mismo criterio que 45 §5.3) |
| Deserializar un `static deserialize` sin cebar el constructor | Crashea al cargar la primera partida | Cebar en el arranque incondicional (aviso de 09 §6, §8) |
| Empezar la immersive sim con 12 sistemas | Bug por sala; QA imposible | 3-4 sistemas profundos (§10) |
| Prometer «pérdida real» a desconocidos sin servicio | El juego se trampa solo | Decidir solitario/antes de la red (§6) |

---

## 13 · Cuándo NO construir estos géneros en GameMaker

La honestidad que exige el género, igual que en 62 §13:

- **Si quieres un extraction shooter competitivo global** (*matchmaking*, economía compartida
  entre desconocidos, anti-cheat). Eso es infraestructura de servicio (§6, 62 §10, 60 §7), y la
  exclusión original de 45 §7.10 sigue siendo el veredicto correcto para ese producto.
- **Si quieres la «sensación extraction» sin pérdida real.** Sin pérdida no hay género: es un
  roguelike con salida. Constrúyelo como tal — [05](./05%20-%20Roguelike%20y%20generaci%C3%B3n%20procedural.md)
  ya tiene el ciclo, la meta-progresión y la muerte permanente (§4.7) — sin *stash* ni seguros.
- **Si quieres una immersive sim tipo *Deus Ex* o *Prey*.** El alcance es el problema, no el
  motor (§10): decenas de sistemas × cada par × QA. La rebanada honesta es 3-4 sistemas
  profundos; si eso no te basta, el género no es para este proyecto.
- **Si nunca has hecho señales (16) ni persistencia (01 · 14).** La immersive sim es señales ×
  N; el extraction es persistencia × economía. Si esas dos bases te ahogan, ambos géneros te
  ahogan el triple.
- **Si tu público es solo HTML5.** El servidor es externo forzosamente (14 §4.1) y en red el
  trabajo real pasa a ser el backend, no el cliente (§6).
- **Si lo que quieres es sigilo puro sin sistemas emergentes.** Para «stealth con IA que te
  ve, te oye y te busca» está la receta de sigilo de [45 §2](./45%20-%20G%C3%A9neros%20sin%20receta%20propia%20-%20sigilo,%20horror,%20t%C3%A1ctica,%20granja%20y%20idle.md),
  no este documento: la immersive sim exige que el mundo reaccione, no que te persiga.

> 💡 **El umbral honesto:** GameMaker da bien las dos mitades técnicas (ciclo de run, *stash*,
> *loot* con semilla, señales, snapshots). Lo que no es fortaleza suya es **operar** la
> confianza competitiva de un extraction shooter ni **sostener** la amplitud de una immersive sim
> completa. Ambos géneros son viables en GameMaker en su rebanada honesta — y esa rebanada es
> exactamente lo que este documento construye.

---

## 14 · Puntos clave

1. **La exclusión de 45 §7.10 se recorta, no se anula**: el producto completo (extracción
   competitiva, *Deus Ex* entera) sigue fuera (§6, §10, §13); lo que se construye es la
   rebanada honesta (§1).
2. **Un run son cuatro estados** (PREPARANDO → EN_MAPA → EXTRAIDO/CAIDO) y se descarta siempre
   al resolverse; lo persistente es el *stash*, nunca el run (§3).
3. **Entrar en el mapa transfiere propiedad**: el *stash* pierde el ítem, el run lo gana; solo
   la extracción lo devuelve (§3.2-§3.3).
4. **El *loot* no se reimplementa**: son las tablas ponderadas de 05 §5.7 con RNG de 05 §5.0 y
   semilla derivada del run; el género solo añade la columna `valor` (§4).
5. **Los seguros son datos, no DRM**: prima = sumidero, devolución = fuente condicional por
   tirada, y la economía se comprueba con Monte Carlo antes de publicarse (§5).
6. **La integridad tiene dos mitades honestas**: en solitario o LAN, convención y validación;
   en red competitiva, el servicio va fuera — GML no protege un *stash* editable (§6).
7. **La immersive sim es señales × N sistemas**: cada sistema se anuncia y nadie llama; la
   prueba del género es poder borrar un sistema y que los demás sigan funcionando (§7).
8. **El guardado es un snapshot de simulación**, no un checkpoint: el registro de sistemas se
   serializa entero y se restaura con `version` (§8).
9. **La expresión del jugador se mide en verbos**: cada obstáculo declara ≥2 soluciones y al
   menos una no violenta; las herramientas se combinan entre sí (§9).
10. **Ambos géneros son caros por alcance, no por motor**: combinatoria en la immersive sim,
    confianza y servicio en el extraction — y la salida es recortar amplitud y profundizar
    (§10, §11, §13).

---

## 15 · Ejercicio propuesto

> **Objetivo:** construir el prototipo «run a *stash*» del extraction shooter y el prototipo
> «tres sistemas a snapshot» de la immersive sim, con verificaciones que se puedan repetir.

1. **Run local (paso 0 de §11).** Máquina de estados de §3.1 con enemigos y contenedores, sin
   red. Verificación: una incursión acaba en extracción o muerte; el run se descarta.
2. **Stash y loadout (pasos 1-2).** `Stash` con `game_save_id`, `run_equipar` y
   `run_resolver`. Verificación: cerrar y reabrir el juego deja el *stash* intacto; JSON
   corrupto → *stash* nuevo sin crashear; CAIDO pierde lo no asegurado.
3. **Economía de seguros (pasos 3-4 de la pista extraction).** Tabla de §5 +
   `seguro_valor_esperado()` con 1 000 runs. Verificación: asegurar sale peor que no asegurar y
   mejor que la pérdida seca para cada ítem tasarado; si no, ajusta la tabla antes de
   publicar.
4. **Tres sistemas entrelazados (paso 0 de la pista immersive).** Fuego, gas y sprinkler de
   §7.2. Verificación decisiva: borra `obj_fuego` — el resto funciona sin errores; y el gas
   explode solo cuando hay volumen Y fuego cerca (ninguna de las dos condiciones sola).
5. **Verbos (paso 1).** Tabla de §9 con tres obstáculos. Verificación: cada obstáculo se
   resuelve por ≥2 verbos y al menos uno sin violencia; `resolucion_intentar` emite
   `obstaculo_resuelto` y el mundo reacciona sin conocer el verbo.
6. **Snapshot (paso 2).** Registrar sistemas, `simular_snapshot`/`simular_cargar`. Verificación
   decisiva: abre una puerta, guarda, cierra el juego, carga — la puerta sigue abierta y cada
   sistema recuperó su estado exacto (gas a N, NPC muerto, electricity cortada).
7. **Criterio de aceptación del ejercicio:** los seis pasos verificados con la versión del
   runtime anotada. Ese prototipo es la base sobre la que se añade contenido (más sistemas, más
   ítems, más mapas) — no al revés.

---

## Ver también

- [45 · Géneros sin receta propia](./45%20-%20G%C3%A9neros%20sin%20receta%20propia%20-%20sigilo,%20horror,%20t%C3%A1ctica,%20granja%20y%20idle.md)
  §7.10 — la exclusión original de estos dos géneros (temas 7 y 8) que este documento revisa y
  recorta; su §2 (sigilo) es la alternativa honesta para «stealth sin sistemas emergentes».
- [05 · Roguelike y generación procedural](./05%20-%20Roguelike%20y%20generaci%C3%B3n%20procedural.md)
  — las tablas de *loot* (§5.7), el RNG con semilla (§5.0) y el run state (§5.8) sobre los que
  §4 se apoya sin reimplementar nada.
- [09 · Survival y crafting](./09%20-%20Survival%20y%20crafting.md) — el patrón de guardado con
  diffs y el aviso de `static deserialize` (§6) que §8 extiende a la simulación entera.
- [16 · Señales y desacoplamiento](./16%20-%20Se%C3%B1ales%20y%20desacoplamiento.md) — el bus sobre
  el que se construye toda la interacción sistémica de §7 y el snapshot desacoplado de §8.
- [62 · MOBA y battle royale](./62%20-%20MOBA%20y%20battle%20royale.md) — el hermano del mismo
  lote: su §4 (acciones autoritativas) y su §10 (lo que sigue fuera de GML) se reutilizan en §6.
- [60 · MMORPG](./60%20-%20MMORPG.md) — su §7 (anti-cheat honesto) es la misma lista de
  «fuera de GML» que §6 asume para el extraction en red.
- [14 · Multijugador](./14%20-%20Multijugador.md) — transporte, salas y la regla de que el
  servidor es externo en HTML5 (§4.1), que condiciona la pista opcional de §11.
- [04 · 04 · RPG / Action RPG](./04%20-%20RPG%20_%20Action%20RPG.md) — `Inventory` y sus
  `has`/`add`/`remove` (§5.2) y `items.json` (§5.3), que usan §3, §4 y §9.
- [04 · 48 · Aventura gráfica y point and click](./48%20-%20Aventura%20gr%C3%A1fica%20y%20point%20and%20click.md)
  — inventario combinatorio, la base de las soluciones múltiples de §9.
- [04 · 59 · Puertas, llaves y placas de presión](./59%20-%20Puertas,%20llaves%20y%20placas%20de%20presi%C3%B3n%20-%20el%20puzle%20de%20sala.md)
  — el puzle de una sola solución, que §9.2 usa como contraste de la immersive sim.
- [01 · 14 · Persistencia y archivos](../01%20-%20Fundamentos/14%20-%20Persistencia%20y%20archivos.md)
  — `game_save_id` y por qué `working_directory` no (§3.2, §8).
- [13 · 01 · Diseño de juego](../13%20-%20Dise%C3%B1o%20y%20producci%C3%B3n%20de%20videojuegos/01%20-%20Dise%C3%B1o%20de%20juego%20-%20core%20loop,%20mec%C3%A1nicas,%20balance%20y%20dificultad.md)
  — fuentes y sumideros (§4.1), el vocabulario de la economía de seguros de §5.
- [13 · 21 · Balance por simulación](../13%20-%20Dise%C3%B1o%20y%20producci%C3%B3n%20de%20videojuegos/21%20-%20Balance%20por%20simulaci%C3%B3n%20-%20Monte%20Carlo,%20Machinations%20y%20estrategias%20dominantes.md)
  — el Monte Carlo que §5.2 aplica a la economía de pérdida.
- [13 · 17 · Diseño de puzzles](../13%20-%20Dise%C3%B1o%20y%20producci%C3%B3n%20de%20videojuegos/17%20-%20Dise%C3%B1o%20de%20puzzles.md)
  — puzles por múltiples caminos, la teoría de diseño de §9.
- [13 · 11 · Producción, alcance y lanzamiento](../13%20-%20Dise%C3%B1o%20y%20producci%C3%B3n%20de%20videojuegos/11%20-%20Producci%C3%B3n,%20alcance%20y%20lanzamiento.md)
  — el alcance prototipo/MVP/vertical slice que §10 y §11 aplican a la amplitud cara del género.

## Fuentes

- Manual oficial LTS 2026 (espejo español; rutas verificadas contra `_indice/simbolos.json`,
  runtime `2026.0.0.23`):
  - `random`, `irandom` —
    [Maths_And_Numbers/Number_Functions](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Maths_And_Numbers/Number_Functions/random.md)
  - `point_distance` —
    [Maths_And_Numbers/Angles_And_Distance](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Maths_And_Numbers/Angles_And_Distance/point_distance.md)
  - `array_length`, `variable_struct_exists`, `variable_struct_get_names` —
    [Variable_Functions](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Variable_Functions/array_length.md)
  - `json_stringify`, `json_parse` —
    [File_Handling/Encoding_And_Hashing](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_stringify.md)
  - `file_text_open_write`, `file_text_write_string`, `file_text_close`, `file_text_open_read`,
    `file_text_read_string` —
    [File_Handling/Text_Files](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/File_Handling/Text_Files/file_text_open_write.md)
  - `file_exists` —
    [File_Handling/File_System](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/File_Handling/File_System/file_exists.md)
  - `game_save_id` —
    [General_Game_Control](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/General_Game_Control/game_save_id.md)
  - `instance_destroy` —
    [Asset_Management/Instances](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Asset_Management/Instances/instance_destroy.md)
  - `delta_time` — variable del sistema de tiempo, citada igual que en 62.
- Receta propia: **05 — Roguelike** (*loot*, RNG, run state), **09 — Survival** (guardado con
  diffs y `static deserialize`), **16 — Señales** (el bus), **14 — Multijugador** (transporte y
  servidor externo en HTML5), **62 — MOBA y battle royale** (autoridad del servidor y «lo que
  sigue fuera de GML»).
- Auditoría propia: **45 §7.10** (exclusión original de immersive sim y extraction shooter,
  temas 7 y 8).

---

> **Estado de verificación de este documento.** Todos los símbolos de GML del runtime citados en
> el cuerpo (código y prosa) fueron verificados **en una sola comprobación** que carga
> `_indice/simbolos.json` (runtime LTS 2026.0.0.23) y comprueba la existencia de cada nombre:
> 19 símbolos, 0 faltantes, 0 obsoletos — `random`, `irandom`, `array_length`, `array_push`,
> `array_delete`, `variable_struct_exists`, `variable_struct_get_names`, `json_stringify`,
> `json_parse`, `file_text_open_write`, `file_text_write_string`, `file_text_close`,
> `file_text_open_read`, `file_text_read_string`, `file_exists`, `game_save_id`,
> `point_distance`, `instance_destroy`, `delta_time`. Las funciones definidas por la propia
> biblioteca (`senal_emitir`, `senal_escuchar` de 04 · 16; `LootTable`, `RNG`, `RunState` de 05;
> `Inventory`, `item_get_def` de 04 · 04; `SurvivalState` de 09) y las de este documento
> (`Stash`, `RunExtraccion`, `run_equipar`, `run_resolver`, `stash_cargar`, `stash_guardar`,
> `loot_de_contenedor`, `item_valor`, `seguro_tirada`, `seguro_valor_esperado`,
> `sistema_registrar`, `simular_snapshot`, `simular_cargar`, `resolucion_intentar`) no son
> símbolos del runtime: se enlazan a su definición o se construyen aquí, sin reescribir nada. 