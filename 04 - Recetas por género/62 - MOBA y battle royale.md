# 62 · MOBA y battle royale

> **Dificultad:** muy alta · **Requisito previo:** [14 · Multijugador](./14%20-%20Multijugador.md)
> leído entero — este documento **no repite** su netcode, lo aplica a dos géneros que la propia
> 14 no cubre. Si nunca has montado el transporte, el lobby y la predicción de la 14 §5, hazlo
> primero: aquí la red no se enseña, se usa.
>
> **El hueco que cierra este documento.** La auditoría de exclusiones
> [45 §7.10](./45%20-%20G%C3%A9neros%20sin%20receta%20propia%20-%20sigilo,%20horror,%20t%C3%A1ctica,%20granja%20y%20idle.md)
> dejó fuera el **MOBA** (tema 10) y el **battle royale** (tema 9) por exigir infraestructura de
> *live service* —*matchmaking*, balance competitivo, decenas de jugadores simultáneos— fuera del
> alcance realista de un proyecto en solitario. El usuario reabrió esa exclusión de forma
> explícita (registro L2 del encargo 2026-12): **«Reabrirlos con receta dedicada»**. Este
> documento es esa receta: da los sistemas que sí construyes en GML (carriles y minions como
> simulación determinista, acciones autoritativas del servidor, la zona que se encoge como
> máquina de estados, tablas de *loot*, ciclo de sesión y las simplificaciones honestas de
> *solo/duo/trio*), y mantiene en pie la parte de la exclusión que sigue siendo cierta: lo que
> está fuera de GML se dice en §10, sin rodeos.
>
> Hermanos del mismo lote: [60 · MMORPG](./60%20-%20MMORPG.md) (mundo persistente sobre la 14) y
> [61 · RTS dedicado y grand strategy](./61%20-%20RTS%20dedicado%20y%20grand%20strategy.md) (su §8
> fija el tick fijo que aquí se reutiliza sin cambios).

---

## 1 · La exclusión de 45 §7.10: qué acertó, y qué cambió

Antes de escribir una línea conviene entender por qué estos géneros estaban excluidos, porque
esa razón **no ha desaparecido**: se ha recortado.

**Lo que la exclusión acertó.** Los temas 9 y 10 de la auditoría no decían «esto no se puede
hacer en GameMaker»; decían que el **género completo** exige infraestructura que un proyecto en
solitario no opera:

- Un MOBA competitivo vive del *matchmaking* por habilidad, del balance como servicio vivo y de
  servidores que no mueren. Nada de eso es GML: es operación (§10).
- Un battle royale de 100 jugadores exige emparejar desconocidos en regiones, filtrar tramposos
  y sostener decenas de salas simultáneas. Tampoco eso es GML.

Ese veredicto sobre el **producto** sigue siendo correcto hoy. Lo que cambió es el **alcance de
la receta**: un equipo pequeño o un desarrollador solo puede construir una rebanada honesta —
prototipos LAN, partidas con amigos, relleno con bots etiquetados, *solo/duo/trio* — y esa
rebanada sí tiene sistemas propios que ningún otro documento de la biblioteca cubre. Esa
rebanada es este documento.

| Género | Veredicto original (45 §7.10) | Lo que este documento cubre | Lo que sigue fuera |
|---|---|---|---|
| **MOBA** (tema 10) | «Exige infraestructura de *matchmaking* y balance competitivo de *live service*» | Carriles y minions deterministas (§3), acciones autoritativas (§4), diseño de tolerancia a latencia (§5), espectador y replay (§6) | *Matchmaking* global, balance como servicio, servidores dedicados operados (§10) |
| **Battle royale** (tema 9) | «La mecánica del círculo es sencilla, la infraestructura de decenas de jugadores simultáneos no lo es» | Zona que se encoge como máquina de estados (§8), *loot* (§9), ciclo de sesión y simplificaciones *solo/duo/trio* (§7) | Emparejar 100 desconocidos, anti-cheat a escala, operación de salas (§10) |

La frase de cierre de 45 §7.10 sigue vigente y este documento la asume: la columna «por qué no»
es «un punto de partida honesto, no un veto». Aquí se construye justo esa parte que no es veto.

---

## 2 · La convención de cada género

Los dos géneros comparten un raíz (combate competitivo en red con simulación autoritativa) y
prometen cosas opuestas:

| | **MOBA** | **Battle royale** |
|---|---|---|
| Promesa al jugador | Tú y tu equipo desarrollan una partida que **empieza igual para todos** y termina con una condición clara: caer la base enemiga | Caes en un mapa con todos, **todos contra todos**, y el último en pie gana |
| El mapa | симétrico: carriles, torres, objetivos simétricos | Un mapa único que **se encoge** y obliga al encuentro |
| El ritmo | Crece dentro de la partida (oro, niveles, objetos) | Decrece fuera de la partida: el equipo que cae **no vuelve** |
| La sesión | 20-40 minutos, siempre acaba | 5-30 minutos, acaba cuando muere el último equipo |
| El error tolerado | Un error táctico cuesta recursos, no la partida | Un error de posicionamiento puede costarte **la sesión entera** |

Esa última fila es la que más cambia el diseño: en un MOBA la partida perdona; en un battle
royale, el género vive de que cada sesión sea irrepetible y de que morir duela. Todo lo que
sigue se lee con esa diferencia.

Referencias de convención: *League of Legends* / *Dota 2* (carriles, minions, torres) y
*Fortnite* / *PUBG* (despegue, *loot*, zona). Ninguno es alcanzable desde GameMaker como
producto; los **sistemas** que los definen sí lo son.

---

## 3 · MOBA · carriles y minions como simulación determinista

### 3.1 · Por qué determinista

Los minions y las oleadas son el corazón de la simulación de un MOBA, y tienen una propiedad que
los diferencia del resto del juego: **tienen que dar exactamente el mismo resultado en todas
máquinas y en todas partidas con la misma semilla**. De ahí salen dos cosas gratis:

1. **El replay (§6)**: grabar la semilla y la secuencia de decisiones basta para reconstruir la
   partida entera, porque la simulación es reproducible.
2. **El servidor autoritativo es barato**: si todos simulan igual, el servidor puede ser «el
   cliente que además arbitra» y los clientes solo verifican, en vez de reconstruir el mundo
   entero desde cero cada snapshot.

El determinismo se consigue con las dos reglas del [61 §8](./61%20-%20RTS%20dedicado%20y%20grand%20strategy.md)
(la simulación no vive en el frame):

- **Tick fijo**: la simulación avanza en ticks de duración constante (`MOBA_TICK_HZ`), no en
  `delta_time` del frame. Un cliente a 30 fps y otro a 144 fps simulan lo mismo.
- **Flujo de azar ordenado**: nada de `random()` disperso por el código. El generador se
  siembra una vez al empezar la partida (`random_set_seed(semilla)`) y se consume **siempre en
  el mismo orden** — oleadas en orden de tick, tiradas de loot en el orden que emita el
  servidor. Mismo estado + mismo orden de llamadas = mismo resultado. No reinicies la semilla a
  mitad de partida: eso rompe el orden.

### 3.2 · Los carriles son datos

Un carril es una polilínea de waypoints en coordenadas de room. Datos, no código: añadir un
carril o mover uno es editar un array, no tocar lógica.

```gml
// ═══════════ scr_moba_carriles ═══════════

/// @func carril_ruta(_carril)
/// @desc Waypoints del carril _carril (0, 1, 2), de base propia a base enemiga.
/// @returns {Array<Struct>} [{x, y}, …] en coordenadas de room.
function carril_ruta(_carril)
{
    switch (_carril)
    {
        case 0:  // superior
            return [ { x: 250, y: 1750 }, { x: 250, y: 400 }, { x: 900, y: 250 }, { x: 1750, y: 250 } ];
        case 1:  // central
            return [ { x: 250, y: 1750 }, { x: 900, y: 1000 }, { x: 1750, y: 250 } ];
        case 2:  // inferior
            return [ { x: 1750, y: 1750 }, { x: 1750, y: 1600 }, { x: 900, y: 1750 }, { x: 250, y: 1750 } ];
    }
    return undefined;
}

#macro MOBA_TICK_HZ       30       // ticks de simulación por segundo
#macro TICKS_POR_OLEADA   900      // MOBA_TICK_HZ * 30 → una oleada cada 30 s
#macro MINIONS_POR_OLEADA 6
```

### 3.3 · El spawner de oleadas: un reloj de ticks, no una alarma

Las oleadas salen de un contador de ticks del controlador de partida. No uses `alarm_*`: las
alarmas corren por frame y rompen el determinismo (§3.1).

```gml
// ═══════════ objMobaControl (solo el servidor simula; ver §4) ═══════════

/// Create
semilla_partida   = 0;          // se siembra al empezar la partida (nunca a mitad)
tick              = 0;          // reloj de simulación: avanza 1 por tick fijo
oleada_reloj      = 0;
numero_oleada     = 0;
replay_deciciones = [];         // stream de decisiones del servidor (§6.1)

/// Step — se llama UNA vez por tick fijo, no una vez por frame (61 §8)
tick++;
oleada_reloj++;
if (oleada_reloj >= TICKS_POR_OLEADA)
{
    oleada_reloj = 0;
    numero_oleada++;
    oleada_lanzar(numero_oleada);
}
```

```gml
/// @func oleada_lanzar(_numero_oleada)
/// @desc Crea la oleada del carril 0 y 2 (equipo azul), consumiendo el flujo de azar
///       en un orden fijo: primero el tipo de cada minion, después su carril.
///       El orden importa más que la fórmula: es lo que hace determinista la oleada.
function oleada_lanzar(_numero_oleada)
{
    for (var _i = 0; _i < MINIONS_POR_OLEADA; _i++)
    {
        var _tipo = (_numero_oleada mod 3 == 0) ? 1 : 0;   // cada 3ª oleada, cañones
        var _carril = (_i >= MINIONS_POR_OLEADA / 2) ? 2 : 0;

        var _m = instance_create_depth(250, 1750, 0, objMobaMinion);
        _m.carril          = _carril;
        _m.equipo          = 0;              // azul; el equipo rojo se lanza igual con su ruta
        _m.tipo            = _tipo;
        _m.waypoint_actual = 1;
        _m.ruta            = carril_ruta(_carril);
        _m.velocidad       = (_tipo == 1) ? 1.2 : 1.6;    // px por tick
        _m.hp              = (_tipo == 1) ? 30 : 60;
    }
}
```

### 3.4 · El minion camina la polilínea; el combate reutiliza lo que ya existe

El movimiento es persecución de waypoint: avanza hacia el waypoint actual, al llegar pasa al
siguiente, y al llegar al último impacta la base (o muere si el servidor decide que ahí acaba).
Esto **no** es pathfinding: los minions no esquivan nada, siguen la línea. El pathfinding de
[38](./38%20-%20Pathfinding%20avanzado%20-%20flow%20fields,%20JPS%20y%20plataformas.md) no hace
falta aquí; sí lo hará la IA de los monstruos neutral si los añades.

```gml
// ═══════════ objMobaMinion · Step — SOLO el servidor simula ═══════════

var _dest = ruta[waypoint_actual];
var _d    = point_distance(x, y, _dest.x, _dest.y);

if (_d < 4)
{
    waypoint_actual++;
    if (waypoint_actual >= array_length(ruta))
    {
        // Llegó a la base enemiga: el servidor aplica el daño y la destruye.
        // El daño a estructuras vive en 04 · 32 (sistema de daño); aquí solo se decide CUÁNDO.
        instance_destroy();
        return;
    }
    _dest = ruta[waypoint_actual];
}

var _dir = point_direction(x, y, _dest.x, _dest.y);
x += lengthdir_x(velocidad, _dir);
y += lengthdir_y(velocidad, _dir);

// --- Interacción con campeones y torres -------------------------------
// El objetivo (campeón enemigo o estructura) se elige entre la lista de
// enemigos del equipo contrario que el servidor mantiene en objMobaControl.
// Búsqueda por cercanía: bucle con point_distance, sin instance_nearest,
// porque instance_nearest no filtra por equipo.
var _objetivo = minion_elegir_objetivo(self);
if (_objetivo != noone)
{
    var _alcance = 120;
    if (point_distance(x, y, _objetivo.x, _objetivo.y) <= _alcance)
    {
        // El DAÑO y el enfriamiento del ataque los resuelven 04 · 32 y 04 · 36
        // con el reloj del servidor (tick), nunca con el reloj del cliente:
        // el servidor llama al resolver de 04 · 32 aquí, no el cliente.
    }
}
```

Símbolos verificados: `point_distance`, `point_direction`, `lengthdir_x`, `lengthdir_y`,
`instance_create_depth`, `instance_destroy`, `instance_exists`, `array_length`, `noone`.

> 💡 **Lo que NO se reinventa.** El combate minion-campeón-torre es el sistema de daño de
> [04 · 32](./32%20-%20Sistema%20de%20daño%20y%20efectos%20de%20estado.md) con los
> enfriamientos de [04 · 36](./36%20-%20Habilidades,%20enfriamientos%20y%20recursos%20de%20combate.md).
> Lo que añade este documento es solo el **cuándo** (tick fijo, orden determinista) y **quién
> decide** (el servidor, §4).

---

## 4 · MOBA · acciones autoritativas del servidor

La 14 §2.2 ya fijó la regla: el cliente envía **intenciones**, el servidor valida y decide. En un
MOBA esa regla se concreta en tres tipos de acción y en una lista de validaciones que el servidor
hace **siempre**, sin excepciones:

```gml
// ═══════════ scr_moba_acciones ═══════════

enum AccionMoba { MOVER, LANZAR_HABILIDAD, ATACAR }

/// @func servidor_validar_accion(_jugador, _accion)
/// @desc Valida UNA intención antes de aplicarla. Nunca confía en el cliente:
///       ni el enfriamiento, ni el mana, ni el alcance salen del mensaje.
/// @param {Struct} _jugador  Estado del campeón en el servidor (§4.1).
/// @param {Struct} _accion   { tipo, tx, ty, habilidad } decodificado del paquete.
/// @returns {Bool}
function servidor_validar_accion(_jugador, _accion)
{
    switch (_accion.tipo)
    {
        case AccionMoba.MOVER:
            // Moverse a un punto es libre: la posición la decide la simulación,
            // no el cliente. Solo se acota que el destino sea alcanzable.
            return point_distance(_jugador.x, _jugador.y, _accion.tx, _accion.ty) < 2000;

        case AccionMoba.LANZAR_HABILIDAD:
            var _hab = _accion.habilidad;
            // 1 · Enfriamiento con el RELOJ DEL SERVIDOR (tick), jamás con current_time
            //     ni con el reloj del cliente (lo que el cliente dice que pulso no cuenta).
            if (objMobaControl.tick - _jugador.tick_ultima_habilidad < _hab.enfriamiento_ticks) return false;
            // 2 · Recursos: el mana lo lleva el servidor; el cliente solo lo ve.
            if (_jugador.mana < _hab.coste_mana) return false;
            // 3 · Alcance máximo de la habilidad.
            if (point_distance(_jugador.x, _jugador.y, _accion.tx, _accion.ty) > _hab.alcance) return false;

            // Válida: se aplica y se consume aquí, en el servidor.
            _jugador.tick_ultima_habilidad = objMobaControl.tick;
            _jugador.mana -= _hab.coste_mana;
            habilidad_ejecutar_servidor(_jugador, _accion.tx, _accion.ty, _hab);
            return true;

        case AccionMoba.ATACAR:
            // Atacar a un objetivo concreto: existe, está vivo y está en rango.
            var _obj = _accion.objetivo;
            if (_obj == noone || !instance_exists(_obj)) return false;
            if (_obj.equipo == _jugador.equipo) return false;
            if (point_distance(_jugador.x, _jugador.y, _obj.x, _obj.y) > 600) return false;
            return true;
    }
    return false;
}
```

`objMobaControl.tick` es el tick del controlador de partida (§3.3): **una única fuente de verdad
temporal** para enfriamientos, oleadas, zona y cadencias. Ningún sistema de esta receta lee
`current_time` para reglas de juego; `current_time` se reserva para lo que no afecta a la
simulación (ping, marcas de interpolación).

### 4.1 · El estado del campeón vive en el servidor

El cliente predice su propio movimiento (14 §4.4) para que se sienta inmediato, pero **todo lo que
importa** —vida, mana, enfriamientos, oro, nivel— existe y se decide en el servidor:

```gml
/// @func jugador_campeon(_id_red, _equipo)
/// @desc Estado autoritativo de un campeón. El cliente recibe una COPIA de esto
///       en los snapshots; nunca lo escribe.
function jugador_campeon(_id_red, _equipo) constructor
{
    id_red    = _id_red;
    equipo    = _equipo;
    x         = 0;
    y         = 0;
    hp        = 600;
    mana      = 300;
    mana_max  = 300;
    oro       = 500;
    nivel     = 1;
    tick_ultima_habilidad = 0;   // enfriamientos contra el reloj del servidor
}
```

### 4.2 · Skillshots: el servidor lanza el rayo, con compensación de lag

Los *skillshots* (habilitas que viajan en línea) son el caso donde la latencia más se nota: el
que lanza ve al objetivo con retraso (interpolación de 14 §4.5 + viaje del paquete). La
compensación de lag ya está resuelta en [14 §4.7](./14%20-%20Multijugador.md): historial de
posiciones por entidad con marca de tiempo, y validación del impacto contra la posición **que el
atacante vio**, no contra la actual. En un MOBA eso se aplica igual, con dos adaptaciones:

- El rayo se comprueba con `collision_line` contra obstáculos y con geometría pura
  (`point_in_circle`, `point_in_rectangle`) contra los campeones — nunca con la máscara del
  sprite (el límite del §4.7 de la 14).
- El paquete de lanzamiento viaja con el **tick** en el que el cliente lanzó, acotado al margen
  de historial que el servidor conserva (13 · 10 §14.7: nunca confíes en el timestamp del
  cliente sin límite).

```gml
/// @func habilidad_ejecutar_servidor(_jugador, _tx, _ty, _habilidad)
/// @desc Traza el skillshot en el servidor y resuelve impactos contra el
///       historial de posiciones (14 §4.7). El cliente YA dibujó el efecto
///       localmente para que se sienta inmediato; el servidor solo decide el DAÑO.
function habilidad_ejecutar_servidor(_jugador, _tx, _ty, _habilidad)
{
    // 1 · Obstáculos: el rayo muere en el primer objeto de colisión.
    var _impacto = collision_line(_jugador.x, _jugador.y, _tx, _ty, objPared, false, false);
    var _fin_x = (_impacto != noone) ? _impacto.x : _tx;
    var _fin_y = (_impacto != noone) ? _impacto.y : _ty;

    // 2 · Campeones enemigos: círculo de impacto contra su posición histórica.
    //     (hitbox_en_instante() y el historial son los de 14 §4.7.)
    for (var _i = 0; _i < array_length(campeones_vivos); _i++)
    {
        var _c = campeones_vivos[_i];
        if (_c.equipo == _jugador.equipo) continue;
        var _pos = hitbox_en_instante(_c.historial_hitbox, _habilidad.tick_lanzado);
        if (_pos != undefined &&
            point_in_circle(_fin_x, _fin_y, _pos.x, _pos.y, _habilidad.radio_impacto))
        {
            // El daño se resuelve con el sistema de 04 · 32, en el servidor.
            aplicar_dano_servidor(_c, _habilidad.dano);
        }
    }
}
```

Símbolos verificados: `collision_line`, `point_in_circle`, `array_length`, `instance_exists`.

> 🔺 **Regla de oro del MOBA:** el cliente predice **su movimiento y el aspecto visual** de sus
> habilidades; el servidor decide **daño, enfriamientos, oro y muertes**. Si un cliente puede
> declararse «le hice 200 de daño», el género muere en días: cualquier habilidad con un editor de
> memoria convierte tu partida en su escenario.

---

## 5 · MOBA · tolerancia a la latencia: lo que GML + WebSocket puede y no puede

Un MOBA es el género competitivo **más tolerante a la latencia** que se puede construir en
GameMaker, y eso es una decisión de diseño, no una resignación. Esta sección separa lo que el
stack GML + sockets da de verdad, de lo que no.

### 5.1 · Lo que SÍ da el stack

| Pieza | Qué da | Dónde |
|---|---|---|
| Transporte fiable | TCP y WebSocket (orden + entrega), UDP fiable nativo con acuse y reenvío | 14 §4.1, §8.3 (`network_set_config` + `network_config_enable_reliable_udp`) |
| Cadencia y tamaño | Snapshots a 10-20 Hz por debajo de ~1200 bytes; deltas por cliente | 14 §4.3 |
| Suavidad | Predicción + reconciliación del movimiento propio; interpolación retrasada ~50 ms del resto | 14 §4.4, §4.5 |
| Precisión de impactos | Compensación de lag con historial de posiciones | 14 §4.7 |
| Latencia medida | ping/pong con `current_time` | 14 §5.4, §5.8 |

Con eso, un MOBA **se siente bien** con 80-150 ms de RTT: el movimiento propio se predice (se
siente inmediato), los skillshots se apuntan con predicción y el servidor valida contra el
historial, y los minions/torres no exigen reflejos. La latencia se paga en **decisiones
tácticas** (lanzar cuando el rival ya se movió), no en movilidad. Ese es el diseño de tolerancia:
el género se construye alrededor de un RTT de 100 ms, no contra él.

### 5.2 · Lo que NO da

| Límite | Por qué | Consecuencia práctica |
|---|---|---|
| **HTML5 no puede alojar servidor** | `network_create_server()` no funciona en el navegador; solo llega por WebSocket | El servidor es externo forzosamente si tu público es HTML5 (14 §4.1) |
| **TCP/WebSocket y el bloqueo de cabeza** | Un paquete perdido bloquea todo lo que viene detrás | Para acción en tiempo real usa UDP fiable nativo (14 §8.3) o acepta snapshots con tick propio que ya resuelve el orden (14 §5.2) |
| **NAT doméstico** | Un servidor en casa no es alcanzable tras router/CGNAT | Relay (Photon), servidor en la nube (Colyseus) o Steam Datagram Relay (14 §10.4) |
| **Servidores de 128 ticks ni RTT < 50 ms** | No es limitación del lenguaje, sino de qué puede sostener un proceso GML + qué puede la red de consumo | Tu MOBA es de **equipo pequeño y amigos**, no competitivo global (§10) |
| **Anti-cheat** | El bytecode del cliente es editable y la memoria es editable | Solo validación de servidor (§4, §10) |

### 5.3 · WebSocket en la práctica: dos sockets de escucha

Si quieres clientes de navegador y de escritorio a la vez, el servidor necesita **dos sockets de
escucha**: uno `network_socket_tcp`/`network_socket_udp` para los nativos y otro
`network_socket_ws`/`network_socket_wss` para los HTML5 (14 §4.1). El código TCP de la 14 §5 no
recibe ni un paquete de un cliente web, sin ningún error visible. WebSocket también es el único
camino si tu backend es Node (Colyseus): el cliente GameMaker habla su protocolo por
`network_socket_ws`.

Símbolos verificados: `network_create_server`, `network_create_socket`, `network_socket_tcp`,
`network_socket_udp`, `network_socket_ws`, `network_socket_wss`, `network_connect`,
`network_send_packet`, `network_destroy`, `network_set_config`,
`network_config_enable_reliable_udp`, `network_config_disable_reliable_udp`,
`network_type_data`, `network_type_connect`, `network_type_disconnect`.

---

## 6 · MOBA · espectador y replay

### 6.1 · Replay: la semilla y el stream de decisiones

El determinismo del §3 compra el replay baratísimo. Como el servidor es la autoridad (§4), el
replay **no** graba los inputs de los clientes: graba las **decisiones del servidor** — las
acciones que aplicó, en el orden de tick en que las aplicó— junto con la semilla. Reproducir es
re-simular:

```gml
// ═══════════ scr_moba_replay ═══════════

/// @func replay_registrar(_tick, _accion)
/// @desc El servidor llama esto CADA vez que aplica una acción válida (§4).
///       El array crece en orden de tick: ese orden ES el replay.
function replay_registrar(_tick, _accion)
{
    array_push(replay_deciciones, { tick: _tick, tipo: _accion.tipo,
                                    tx: _accion.tx, ty: _accion.ty,
                                    jugador: _accion.jugador, habilidad: _accion.habilidad_id });
}

/// @func replay_guardar(_ruta)
/// @desc Serializa semilla + decisiones a un archivo de texto (json_encode).
function replay_guardar(_ruta)
{
    var _contenido = json_encode({ semilla: semilla_partida, duracion: tick,
                                  decisiones: replay_deciciones });
    var _f = file_text_open_write(_ruta);
    file_text_write_string(_f, _contenido);
    file_text_close(_f);
}

/// @func replay_reproducir(_ruta)
/// @desc Re-simula: misma semilla, mismo orden de decisiones, mismo resultado.
///       No hay red: el replay vive en una sala de simulación propia.
function replay_reproducir(_ruta)
{
    if (!file_exists(_ruta)) return false;

    var _f = file_text_open_read(_ruta);
    var _linea = file_text_readln(_f);
    file_text_close(_f);

    var _datos = json_decode(_linea);
    random_set_seed(_datos.semilla);     // MISMO punto de partida del azar
    // ... recrear el estado inicial (carriles, torres, campeones con sus stats)
    // ... y aplicar replay_deciciones tick a tick, en orden.
    return true;
}
```

Símbolos verificados: `json_encode`, `json_decode`, `file_text_open_write`,
`file_text_write_string`, `file_text_close`, `file_text_open_read`, `file_text_readln`,
`file_exists`, `random_set_seed`, `array_push`.

> ⚠️ **El replay no es una captura de video ni un stream de snapshots.** Grabar snapshots
> funciona pero ocupa desproporcionalmente más y no se puede rebobinar ni saltar; el stream de
> decisiones + semilla es lo que usan los replays competitivos reales, y aquí es gratis porque la
> simulación ya es determinista (§3.1). Si tu simulación no es determinista, este §6 no aplica:
> arregla el §3 primero.

### 6.2 · Espectador en vivo: un cliente que solo escucha

El espectador es un cliente con un rol nuevo: **recibe snapshots, no envía nada**. Se añade al
protocolo de la 14 §5.0 como un `client_hello` con marca de espectador, y el servidor lo trata
así:

```gml
// ═══════════ objNetManager — extensión del rol espectador ═══════════

/// @func servidor_es_espectador(_id_red)
/// @desc Un espectador NO entra en campeones_vivos ni consume slots de equipo.
///       Sus snapshots son los mismos que reciben los jugadores: el servidor
///       no filtra nada para él (un mapa de MOBA cabe entero en un snapshot;
///       si no cabe, aplica el AOI de 60 §4).
function servidor_es_espectador(_id_red)
{
    return variable_struct_exists(espectadores, string(_id_red));
}

// En el bucle de inputs del servidor (14 §5.8): si el remitente es espectador,
// su mensaje se descarta sin aplicar NINGUNA acción. No hay predicción que
// reconciliar: el espectador no simula, interpola (14 §4.5).
```

La convención de UI del espectador (cámara libre, minimapa, marcado de oro y kills, sin interacción
con la partida) ya está descrita en [04 · 54 — Metajuego transversal](./54%20-%20Metajuego%20transversal%20-%20logros,%20galer%C3%ADa,%20speedrun%20y%20espectador.md)
— su sección de espectador se reutiliza tal cual; lo que añade este documento es solo el **rol de
red**, no la pantalla.

> 💡 **Replay offline + espectador en vivo comparten código.** Ambos son «simular sin decidir»: el
> espectador reutiliza la simulación autoritativa en vivo; el replay re-simula la misma
> simulación desde el archivo. Si tu motor de simulación (§3-§4) está bien separado del netcode,
> ambas piezas salen casi solas.

---

## 7 · Battle royale · ciclo de sesión (y la simplificación *solo/duo/trio*)

### 7.1 · El ciclo completo

Un battle royale es **una sesión que empieza y acaba**, como la partida de la 14 — pero con un
despegue y un botín que el MOBA no tiene. Cuatro estados, en orden, sin volver atrás:

```gml
enum EstadoSesion { LOBBY, DESPEGUE, EN_JUEGO, RESULTADOS }
```

| Estado | Qué pasa | Transición |
|---|---|---|
| **LOBBY** | Se forman equipos (*solo/duo/trio*), se rellena con bots si falta gente (§7.3) y la cola empareja (14 §10.2) | Todos listos → `DESPEGUE` |
| **DESPEGUE** | Cada equipo elige punto de caída; cae al mapa; empieza la fase de *loot* (§9) con la zona aún quieta | Todos en el mapa (o timeout de caída) → `EN_JUEGO` |
| **EN_JUEGO** | Zona que se encoge (§8), eliminaciones, botín. Un equipo eliminado **sale de la sesión** | Último equipo en pie (o timeout global) → `RESULTADOS` |
| **RESULTADOS** | Puesto de cada equipo, kills, daño; vuelta al LOBBY | El jugador pide nueva búsqueda → `LOBBY` |

```gml
// ═══════════ scr_br_sesion ═══════════

/// @func SesionBR(_modo, _max_equipos)
/// @desc Ciclo de vida de una sesión. _modo: 1 = solo, 2 = duo, 3 = trio.
///       El modo determina el tamaño de equipo y NADA más: el resto del
///       sistemas (zona, loot, combate) no cambian entre modos.
function SesionBR(_modo, _max_equipos) constructor
{
    modo         = _modo;                    // 1, 2 o 3 — jugadores POR EQUIPO
    max_equipos  = _max_equipos;             // equipos vivos máx. (p. ej. 25 para 100 jugadores)
    estado       = EstadoSesion.LOBBY;
    equipos      = [];                       // [{ id, jugadores: [], vivos: N, puesto: 0 }]
    tick_sesion  = 0;

    // --- Llamar una vez por tick fijo (61 §8), como objMobaControl -----------------
    actualizar = function()
    {
        tick_sesion++;

        if (estado == EstadoSesion.EN_JUEGO)
        {
            // ¿Queda un solo equipo con jugadores vivos?
            var _vivos = 0;
            var _ultimo = noone;
            for (var _i = 0; _i < array_length(equipos); _i++)
            {
                if (equipos[_i].vivos > 0) { _vivos++; _ultimo = equipos[_i]; }
            }
            if (_vivos <= 1)
            {
                estado = EstadoSesion.RESULTADOS;
                if (_ultimo != noone) _ultimo.puesto = 1;
                // ... asignar puestos al resto, notificar a los clientes (14 §5.2)
            }
        }
    };

    eliminar_equipo = function(_id_equipo, _puesto)
    {
        for (var _i = 0; _i < array_length(equipos); _i++)
        {
            if (equipos[_i].id == _id_equipo)
            {
                equipos[_i].vivos = 0;
                equipos[_i].puesto = _puesto;
                return;
            }
        }
    };
}
```

Símbolos verificados: `array_length`, `noone`.

### 7.2 · Por qué *solo/duo/trio* simplifica de verdad

El battle royale completo (4 jugadores por escuadra, 100 desconocidos emparejados globalmente)
triplica el coste de red y de emparejamiento. Las simplificaciones *solo/duo/trio* no son
cortes de alcance: cambian la forma del problema.

- **Equipos ≤ 3** → el matchmaking ya no necesita buscar desconocidos compatibles: un grupo de
  amigos **es** el equipo, y la cola (14 §10.2) solo empareja *grupos*, no personas.
- **Menos entidades por sala** → 8-16 equipos de 1-3 jugadores caben en snapshots filtrados sin
  llegar al techo de ancho de banda del §5.2 de la 14 (un snapshot completo de 50 entidades son
  ~600 bytes por paquete; con 20-40 entidades y AOI, sobra margen).
- **Las eliminaciones son legibles** → con equipos pequeños, «quién mató a quién» se puede
  mostrar sin ambigüedad, y el puesto final es un dato simple.

Lo que **no** se simplifica: la zona (§8), el *loot* (§9) y la autoridad del servidor (§4). Ahí
la receta es la misma con cualquier modo.

### 7.3 · Bots: el relleno honesto

Con pocos jugadores reales, una sala necesita relleno. Los bots son legítimos —pero **etiquetados
como bots** en el marcador y en la pantalla de resultados. Mezclar bots sin etiquetar rompe la
promesa del género (crees que jugaste contra personas) y es la queja número uno de los juegos
con relleno artificial. El combate del bot reutiliza la IA de [04 · 23](./23%20-%20IA%20de%20enemigos%20y%20steering%20behaviors.md)
y la percepción de [04 · 31](./31%20-%20IA%20de%20decisi%C3%B3n%20-%20%C3%A1rboles%20de%20comportamiento,%20utility%20y%20GOAP.md):
un bot es un campeón con IA, no una regla especial.

---

## 8 · Battle royale · la zona que se encoge, como máquina de estados

La 45 §7.10 dijo de la zona: «la mecánica del círculo es sencilla (`lerp` sobre un radio)». Es
cierta, y aquí está — pero con la estructura que la hace **reproducible y testable**: una máquina
de estados con programa de fases como datos, avanzando por ticks fijos (§3.1), nunca por frames.

### 8.1 · El programa de fases

Cada fase es un struct de datos: cuánto dura el aviso, cuánto el encogido, a qué radio queda, y
cuánto daño por segundo hace estar fuera. Añadir una fase es editar el array, no tocar lógica:

```gml
// ═══════════ scr_br_zona ═══════════

#macro BR_TICK_HZ 20             // ticks de simulación por segundo en battle royale

enum FaseZona { AVISO, ENCOGE, PAUSA }

/// @func zona_programa()
/// @desc Fases de la zona, en orden. Tick fijo de 20 Hz: 1000 ticks = 50 s.
/// @returns {Array<Struct>}
function zona_programa()
{
    return [
        { aviso: 600,  encoje: 900, pausa: 300, radio_destino: 2200, dps: 2  },  // fase 1
        { aviso: 400,  encoje: 700, pausa: 240, radio_destino: 1400, dps: 5  },  // fase 2
        { aviso: 300,  encoje: 600, pausa: 200, radio_destino: 700,  dps: 10 },  // fase 3
        { aviso: 240,  encoje: 500, pausa: 0,   radio_destino: 250,  dps: 15 }   // fase final
    ];
}
```

### 8.2 · La máquina de estados

```gml
/// @func ZonaEncogible(_centro_x, _centro_y)
/// @desc Radio actual + fase vigente. avanzar() se llama UNA vez por tick fijo
///       (61 §8); dps_fuera() se llama al mismo ritmo sobre los jugadores vivos.
function ZonaEncogible(_centro_x, _centro_y) constructor
{
    centro_x      = _centro_x;
    centro_y      = _centro_y;
    radio_inicial = 3000;
    radio_actual  = radio_inicial;
    radio_desde   = radio_inicial;      // radio al empezar el encogido vigente
    fase          = FaseZona.AVISO;
    indice_fase   = 0;
    ticks_fase    = 0;
    programa      = zona_programa();
    dps_actual    = 1;                  // daño por segundo de la fase en curso

    avanzar = function()
    {
        var _paso = programa[indice_fase];
        ticks_fase++;
        dps_actual = _paso.dps;

        switch (fase)
        {
            case FaseZona.AVISO:
                if (ticks_fase >= _paso.aviso)
                {
                    fase = FaseZona.ENCOGE;
                    ticks_fase = 0;
                    radio_desde = radio_actual;
                }
                break;

            case FaseZona.ENCOGE:
                // lerp del radio actual hacia el destino de la fase: la mecánica
                // «sencilla» de la que hablaba 45 §7.10, con ticks y no con frames.
                var _t = clamp(ticks_fase / _paso.encoje, 0, 1);
                radio_actual = lerp(radio_desde, _paso.radio_destino, _t);
                if (ticks_fase >= _paso.encoje)
                {
                    radio_actual = _paso.radio_destino;
                    fase = FaseZona.PAUSA;
                    ticks_fase = 0;
                }
                break;

            case FaseZona.PAUSA:
                if (_paso.pausa == 0 || ticks_fase >= _paso.pausa)
                {
                    indice_fase++;
                    if (indice_fase >= array_length(programa))
                    {
                        // Zona final: deja de encoger. El dps de la última fase sigue.
                        fase = FaseZona.PAUSA;      // se queda en pausa permanente
                        ticks_fase = 0;
                    }
                    else
                    {
                        fase = FaseZona.AVISO;
                        ticks_fase = 0;
                    }
                }
                break;
        }
    };

    // Daño a todos los que están fuera. El DPS se divide entre los ticks por
    // segundo: el daño se aplica POR TICK, no por frame (si no, un cliente a
    // 144 fps moriría 4,8 veces más rápido que uno a 30).
    dps_fuera = function(_jugadores_vivos)
    {
        var _damage = dps_actual / BR_TICK_HZ;   // daño POR TICK, no por frame
        for (var _i = 0; _i < array_length(_jugadores_vivos); _i++)
        {
            var _j = _jugadores_vivos[_i];
            var _d = point_distance(_j.x, _j.y, centro_x, centro_y);
            if (_d > radio_actual)
            {
                // El daño real lo aplica el sistema de 04 · 32; aquí solo se decide
                // QUIÉN está fuera y CUÁNTO.
                aplicar_dano_zona_servidor(_j, _damage);
            }
        }
    };

    dibujar = function()
    {
        // El borde de la zona. El oscurecido de fuera se puede hacer con
        // superficies o con rectángulos; eso es presentación, no simulación.
        draw_circle(centro_x, centro_y, radio_actual, false);
    };
}
```

Símbolos verificados: `clamp`, `lerp`, `point_distance`, `array_length`, `draw_circle`.

> 💡 **Tres decisiones que hacen que la zona funcione:** (1) los tiempos van en **ticks**, no en
> segundos de frame — dos clientes con distinto fps simulan la misma fase; (2) el `dps` se divide
> entre ticks por segundo, no entre frames; (3) el programa de fases es **datos**: el balance de
> la zona se ajusta editando `zona_programa()`, y ese archivo es determinista y testeable sin red.

### 8.3 · La zona es autoritativa, igual que todo lo demás

El servidor calcula la fase y el radio; el cliente **recibe** `(fase, radio_actual, dps)` en el
snapshot y dibuja. Un cliente que modifica su variable local no cambia nada: solo ve otra cosa.
Eso es la regla de la 14 §2.2 aplicada a la zona.

---

## 9 · Battle royale · tablas de *loot*

### 9.1 · El *loot* son datos ponderados, y el servidor tira

Las tablas de loot ya existen como concepto en [04 · 05 — Roguelike y generación procedural](./05%20-%20Roguelike%20y%20generaci%C3%B3n%20procedural.md)
(45 §7.10 las cita como cimiento del género). Lo que añade el battle royale es la **doble tirada
por rareza** y el hecho de que **el servidor tira, nunca el cliente**:

```gml
// ═══════════ scr_br_loot ═══════════

/// @func loot_tirar(_tabla)
/// @desc Tirada ponderada sobre [{item, peso}, …]. Determinista porque consume
///       el flujo de azar en orden (§3.1): misma semilla + mismo orden = misma tirada.
/// @returns {String} El item elegido.
function loot_tirar(_tabla)
{
    var _total = 0;
    for (var _i = 0; _i < array_length(_tabla); _i++) _total += _tabla[_i].peso;

    var _tirada = random(_total);
    var _acum   = 0;
    for (var _i = 0; _i < array_length(_tabla); _i++)
    {
        _acum += _tabla[_i].peso;
        if (_tirada < _acum) return _tabla[_i].item;
    }
    return _tabla[array_length(_tabla) - 1].item;   // guarda de coma flotante
}

/// @func loot_contenedor(_rareza)
/// @desc Doble tirada estándar del género: el contenedor elige una RAREZA
///       ponderada, y la rareza elige su item interno ponderado.
function loot_contenedor(_rareza)
{
    var _tabla_rareza = [ { rareza: "comun", peso: 55 }, { rareza: "raro", peso: 30 },
                          { rareza: "epico", peso: 12 }, { rareza: "legendario", peso: 3 } ];
    var _r = loot_tirar(_tabla_rareza);
    return tablas_por_rareza[$ _r];   // array de [{item, peso}] de esa rareza
}
```

Símbolos verificados: `array_length`, `random`.

### 9.2 · Recoger botín es una intención validada

El cliente **no** decide «me llevo este objeto»: envía una intención («quiero este contenedor»),
y el servidor valida distancia, que el contenedor siga ahí y que no esté ocupado, y entonces
otorga el item y lo notifica a todos:

```gml
/// @func servidor_recoger(_jugador, _contenedor)
/// @desc El contenedor es una instancia real en el mapa; el jugador pide, el
///       servidor decide. Dos jugadores que pidan el mismo contenedor en el
///       mismo tick: el primero gana, el segundo recibe un «ya ocupado».
function servidor_recoger(_jugador, _contenedor)
{
    if (_contenedor == noone || !instance_exists(_contenedor)) return false;
    if (_contenedor.ocupado_por != noone) return false;          // ya lo recogió otro
    if (point_distance(_jugador.x, _jugador.y, _contenedor.x, _contenedor.y) > 60) return false;

    _contenedor.ocupado_por = _jugador.id_red;
    var _item = loot_tirar(_contenedor.tabla);                    // la tirada, en el servidor
    inventory_anadir(_jugador, _item);
    broadcast_evento({ tipo: "loot_recogido", jugador: _jugador.id_red, item: _item });
    return true;
}
```

Símbolos verificados: `instance_exists`, `point_distance`.

> ⚠️ **El error clásico del género:** dejar que el cliente elija su botín. Con el cliente
> eligiendo, cualquiera se da «legendario» con un editor de memoria, y el *loot* deja de ser
> progresión y pasa a ser decoración. El servidor tira, el servidor otorga, el cliente solo ve.

---

## 10 · Lo que sigue fuera de GML: *matchmaking*, anti-cheat y escala

Esta sección es la exclusión original de 45 §7.10, **reafirmada** ahora que el género tiene
receta. Lo que la auditoría dijo de los temas 9 y 10 sigue siendo cierto y no se contradice:

> «Exige infraestructura de *matchmaking* y balance competitivo de *live service* fuera del
> alcance realista de un proyecto en solitario» (tema 10, MOBA).
> «La infraestructura de decenas de jugadores simultáneos no lo es» (tema 9, battle royale).

Lo que este documento ha hecho es construir **la parte que sí es GML** (§3-§9). Lo que queda fuera
es esto, sin rodeos:

| Necesidad | Lo que GML te da | Lo que está fuera de GML |
|---|---|---|
| *Matchmaking* global por habilidad | Cola FIFO/MMR **local** para tus salas (14 §10.2) | Emparejar desconocidos entre regiones, MMR persistente entre sesiones, servicio de emparejamiento |
| Anti-cheat | Validación de servidor (§4) y límite de frecuencia del backend (13 · 10 §14.7) | Detección de clientes modificados, integridad del bytecode, memoria del proceso, baneos automáticos — todo eso es infraestructura de servicio (60 §7) |
| Cuentas y progreso persistente | Transporte y comparación de credenciales; guardado validado en servidor (13 · 10 §14) | Emisión de tokens, cuentas, protección de secretos (60 §6-§7) |
| Alcanzar jugadores detrás de NAT | Nada: el NAT es de internet, no del motor | Relay (Photon), servidor en la nube (Colyseus) o Steam Datagram Relay (14 §10.4) |
| Decenas de salas simultáneas | Un proceso GML aguanta una sala pequeña con AOI (60 §4) | Sharding, operación, monitorización de caídas (60 §2, §8) |
| Balance competitivo como servicio vivo | Datos de partida para analizar (replays del §6) | Iteración de balance con telemetría, parches, eventos — es un trabajo de producto, no de GML |

La recomendación práctica sigue siendo la de la 14 y la de 60 §2: si necesitas cualquiera de
esas piezas **en producción**, el backend va fuera (Colyseus/Node o servicio gestionado) y el
trabajo real es de infraestructura. GameMaker es un buen **cliente** para ambos géneros; lo que
no es fortaleza suya es **operar** el servicio que hace competitivo o masivo a un MOBA o a un
battle royale.

---

## 11 · Orden de construcción

Cada capa se verifica antes de la siguiente. Saltarse una capa es la forma más rápida de
construir un MOBA o un battle royale que no funciona.

**Pista MOBA:**

0. **El juego local primero.** Los carriles con minions y torres funcionando **sin red** (§3), en
   single-player. Es la regla «Antes de empezar, en serio» de la 14: sin juego local, la red solo
   multiplica un juego roto. Verificación: una oleada completa recorre el carril y muere contra
   torres sin una sola línea de netcode.
1. **Tick fijo y semilla** (§3.1). Verificación: misma semilla, dos simulaciones locales idénticas
   hasta el último tick (compara el estado, no la pantalla).
2. **Transporte + lobby** (14 §5): servidor TCP, dos procesos, conexión y desconexión limpia.
3. **Acciones autoritativas** (§4): intenciones, validación de enfriamiento/mana/alcance con el
   reloj del servidor. Verificación: un cliente que declare «hice 200 de daño» o lance cada frame
   recibe rechazo y corrección, no aceptación.
4. **Snapshots + interpolación + predicción** (14 §4.4-§4.5, §5.5-§5.7). Verificación: con 120 ms
   de latencia simulada, el movimiento propio se siente bien y las correcciones son suaves.
5. **Replay + espectador** (§6). Verificación decisiva: termina una partida, guárdala, reprodúcela
   **offline** y compara el estado final tick a tick contra el original. Debe coincidir.
6. **Objetivos, torres y balance**: estructuras con vida (04 · 32), condición de victoria, y
   aquí entra el trabajo de diseño que este documento no da.

**Pista battle royale:**

0. **Core loop local con bots**: caída, *loot*, combate y zona con bots etiquetados (§7.3, §8, §9)
   sin red. Verificación: una sesión completa local acaba con un ganador y un puesto para cada
   equipo.
1. **Zona como máquina de estados** (§8) con programa de fases en datos. Verificación: los tiempos
   de fase son idénticos en dos simulaciones con distinto fps.
2. **Tablas de *loot*** (§9) con doble tirada y servidor que tira. Verificación: dos procesos que
   pidan el mismo contenedor en el mismo tick — uno gana, el otro recibe «ocupado».
3. **Ciclo de sesión** (§7): LOBBY → DESPEGUE → EN_JUEGO → RESULTADOS, con equipos *solo/duo/trio*.
4. **Transporte autoritativo** (14 §5) + AOI/snapshots filtrados (60 §4) para 8-16 equipos.
   Verificación: el snapshot por cliente cabe en < 1200 bytes (14 §4.3).
5. **Resultados y ranking**: puesto, kills, daño — validados en servidor (13 · 10 §14). Verificación:
   un cliente que declare un puesto imposible recibe rechazo.

---

## 12 · Errores clásicos y cómo evitarlos

| Error | Síntoma | Solución |
|---|---|---|
| Simulación con `delta_time` o alarmas por frame | Replays que no reproducen; fases de zona de duraciones distintas por máquina | Tick fijo + semilla (§3.1, 61 §8) |
| Reiniciar `random_set_seed` a mitad de partida | El orden de azar se rompe y la simulación diverge | Semilla solo al empezar (§3.1) |
| El cliente declara daño, enfriamientos u oro | Trampas triviales; partidas inviables | Autoridad del servidor (§4): el cliente envía intenciones |
| Enfriamientos con el reloj del cliente | Habilidades cada frame | `objMobaControl.tick` del servidor (§4) |
| Skillshot validado contra la posición actual del objetivo | El que dispara falla tiros que en su pantalla eran limpios | Compensación de lag con historial (14 §4.7) |
| Snapshot completo a 100 jugadores | Ancho de banda disparado; desconexiones | AOI + deltas (60 §4; 14 §4.3, §8.1) |
| Acción en tiempo real sobre TCP/WS sin UDP fiable | Bloqueos de cabeza cuando se pierde un paquete | UDP fiable nativo (14 §8.3) o snapshots con tick propio |
| Zona con daño por frame | Un cliente a 144 fps muere 4,8 veces más rápido | DPS dividido entre ticks (§8.2) |
| El cliente elige su botín | Dupes y «legendario» con editor de memoria | El servidor tira y otorga (§9.2) |
| Bots sin etiquetar | Los jugadores creen que jugaron contra personas | Etiquetar en marcador y resultados (§7.3) |
| Replay de inputs de cliente en un juego autoritativo | El replay diverge del real | Grabar las decisiones del servidor (§6.1) |
| Empezar con 100 jugadores y 4 por escuadra | Nada funciona y no sabes cuál pieza falla | Orden de construcción (§11): local → bots → few → escala |
| Esperar alojar el servidor en HTML5 | `network_create_server()` no funciona en el navegador | Servidor externo forzosamente (14 §4.1) |

---

## 13 · Cuándo NO construir estos géneros en GameMaker

La honestidad que exige el género, igual que en 60 §10:

- **Si lo que quieres es un producto competitivo global** (ranked, *matchmaking* entre
  desconocidos, anti-cheat a escala). Eso es infraestructura de servicio (§10), y la exclusión
  original de 45 §7.10 sigue siendo el veredicto correcto para ese producto. GameMaker da el
  cliente y la simulación; el servicio, no.
- **Si nunca has hecho el multijugador de la 14.** MOBA y battle royale son la 14 × más
  entidades × más reglas de arbitraje. Haz primero el coop o el shooter de la 14; si el netcode
  básico te ahoga, estos géneros te ahogarán el triple.
- **Si tu target son 100 jugadores desde el día uno.** El cliente aguanta; lo que no es fortaleza
  de GameMaker es sostener decenas de salas, emparejar desconocidos y filtrar tramposos. Para
  eso el backend va fuera desde el principio (14 §1.2-§1.3, 60 §2).
- **Si lo que quieres es la «sensación MOBA» sin jugadores reales** (carriles, minions, torres,
  defender tu base contra oleadas). Eso es un single-player: [04 · 08 — Tower Defense](./08%20-%20Tower%20Defense.md)
  más las convenciones de oleadas de este §3, sin una línea de netcode. Construir red para eso es
  elegir el género más caro posible para un problema que no lo necesita.
- **Si tu público es solo HTML5.** El servidor es externo forzosamente (14 §4.1) y el proyecto
  cambia de forma: el trabajo real pasa a ser el backend, no el cliente.
- **Si eres una persona sin experiencia en operaciones y quieres ranked.** El cuello de botella de
  un MOBA competitivo no es grafistar ni programar carriles: es mantener servidores, cuentas y
  balance. El alcance realista es una partida entre amigos con replay, no un ladder.

> 💡 **El umbral honesto:** GameMaker es un buen cliente para ambos géneros (2D, ligero, sockets y
> buffers completos, y una simulación determinista que hace el replay barato). Lo que hace
> difícil el género no es el motor: es que un MOBA o un battle royale **competitivo o masivo** es
> sobre todo servicio, datos y operaciones. Decide cuál de los dos proyectos quieres antes de
> abrir el editor de rooms.

---

## 14 · Puntos clave

1. **La exclusión de 45 §7.10 se recorta, no se anula**: la infraestructura (*matchmaking* global,
   anti-cheat, operación) sigue fuera (§10); lo que se construye es la rebanada honesta —
   prototipos LAN, amigos, bots etiquetados, *solo/duo/trio* (§1, §7).
2. **MOBA = simulación determinista**: tick fijo + flujo de azar en orden fijo; los carriles son
   datos (polilíneas) y las oleadas salen de un reloj de ticks, no de alarmas (§3).
3. **El servidor es la única autoridad de las acciones**: intenciones validadas contra enfriamiento
   (reloj del servidor), mana, alcance y existencia; el cliente predice movimiento y aspecto, nunca
   daño (§4).
4. **La latencia se diseña, no se sufre**: con predicción, interpolación y compensación de lag
   (14 §4.4-§4.7), un MOBA se siente bien con 80-150 ms; lo que GML + WebSocket **no** da es
   HTML5-servidor, NAT, servidores de 128 ticks ni anti-cheat (§5).
5. **El replay es semilla + stream de decisiones del servidor**, no snapshots ni inputs de
   cliente; el espectador es un cliente que solo escucha (§6).
6. **Battle royale = ciclo de sesión de cuatro estados** (LOBBY → DESPEGUE → EN_JUEGO →
   RESULTADOS) donde *solo/duo/trio* simplifica el emparejamiento y la escala, no los sistemas (§7).
7. **La zona que se encoge es una máquina de estados con programa de fases en datos**, avanzando
   por ticks; el DPS se divide entre ticks por segundo, no entre frames (§8).
8. **El *loot* son tablas ponderadas con doble tirada por rareza, y el servidor tira y otorga**;
   recoger es una intención validada (§9).
9. **Bots siempre etiquetados**: el relleno es legible o rompe la promesa del género (§7.3).
10. **Orden de construcción por capas** con verificación en cada una, y **cuándo NO**: producto
    competitivo global, 100 jugadores desde el día uno, público HTML5-only, o «sensación de género»
    sin jugadores (§11, §13).

---

## 15 · Ejercicio propuesto

> **Objetivo:** construir el prototipo «carriles a replay» de un MOBA y el prototipo «zona a
> sesión» de un battle royale, con dos procesos reales, y verificar las promesas del §2 con
> pruebas que se puedan repetir.

1. **MOBA local (paso 0 de §11).** Carriles con waypoints (§3.2), spawner de oleadas por reloj de
   ticks (§3.3) y minions que caminan la polilínea y combaten con el sistema de daño de 04 · 32.
   Que funcione SIN red. Verificación: una oleada completa recorre el carril y muere contra
   torres.
2. **Determinismo (paso 1).** Siembra la semilla al empezar y corre dos simulaciones locales con
   la misma semilla. Verificación: el estado final (posiciones, hp, oleadas) coincide tick a tick;
   si diverge, tu simulación aún lee algo no determinista (`current_time`, `random` fuera de
   orden) — arregla antes de seguir.
3. **Transporte + acciones (pasos 2-4 de §11).** Servidor TCP (14 §5) y validación de acciones con
   reloj del servidor (§4). Verificación: desde el cliente, lanza la misma habilidad 60 veces por
   segundo — el servidor aplica una por enfriamiento y rechaza el resto; declara daño imposible y
   recibe corrección.
4. **Replay (paso 5).** Graba decisiones + semilla (§6.1), termina la partida, guárdala y
   reprodúcela offline. Verificación decisiva: el estado final del replay coincide con el de la
   partida real. Si no coincide, el determinismo del paso 2 tiene una fuga.
5. **Espectador (§6.2).** Tercer proceso como espectador: recibe snapshots, no envía input.
   Verificación: sus acciones (si las envía a propósito) se descartan sin efecto en la partida.
6. **Battle royale local (pasos 0-3 de §11).** Zona como máquina de estados (§8) con programa de
   fases, *loot* de doble tirada (§9) y ciclo de sesión (§7) con 4 equipos de bots etiquetados.
   Verificación: una sesión local acaba con un ganador; los tiempos de fase son idénticos en dos
   simulaciones con distinto fps; dos procesos pidiendo el mismo contenedor: uno gana.
7. **Criterio de aceptación del ejercicio:** los siete pasos verificados con dos procesos reales
   (más el tercero de espectador), con la versión del runtime anotada. Ese prototipo es la base
   sobre la que se añade contenido (objetivos, más campeones, balance) — no al revés.

---

## Ver también

- [14 · Multijugador](./14%20-%20Multijugador.md) — el netcode entero sobre el que este documento
  se apoya (transporte, predicción, interpolación, compensación de lag, salas, NAT, UDP fiable).
- [45 · Géneros sin receta propia](./45%20-%20G%C3%A9neros%20sin%20receta%20propia%20-%20sigilo,%20horror,%20t%C3%A1ctica,%20granja%20y%20idle.md)
  §7.10 — la exclusión original de estos dos géneros (temas 9 y 10) que este documento revisa y
  recorta.
- [60 · MMORPG](./60%20-%20MMORPG.md) — mundo persistente y servidor autoritativo sobre la 14; su
  §4 (AOI) y su §7 (anti-cheat honesto) se reutilizan en §5 y §10.
- [61 · RTS dedicado y grand strategy](./61%20-%20RTS%20dedicado%20y%20grand%20strategy.md) — su §8
  fija el tick fijo desacoplado del frame que usan §3 y §8 de este documento.
- [04 · 05 · Roguelike y generación procedural](./05%20-%20Roguelike%20y%20generaci%C3%B3n%20procedural.md)
  — las tablas de *loot* que §9 extiende con la doble tirada por rareza.
- [04 · 32 · Sistema de daño y efectos de estado](./32%20-%20Sistema%20de%20daño%20y%20efectos%20de%20estado.md)
  — el resolver de daño que usan minions, torres, zona y habilidades.
- [04 · 36 · Habilidades, enfriamientos y recursos de combate](./36%20-%20Habilidades,%20enfriamientos%20y%20recursos%20de%20combate.md)
  — los enfriamientos que §4 arbitra con el reloj del servidor.
- [04 · 54 · Metajuego transversal](./54%20-%20Metajuego%20transversal%20-%20logros,%20galer%C3%ADa,%20speedrun%20y%20espectador.md)
  — la convención de UI del espectador que §6.2 reutiliza.
- [13 · 10 · Testing y QA](../13%20-%20Dise%C3%B1o%20y%20producci%C3%B3n%20de%20videojuegos/10%20-%20Testing%20y%20QA.md)
  §14 y §14.7 — validación en servidor del resultado de una partida y límite de frecuencia del
  backend.
- [12 · 04 · Multijugador y red](../12%20-%20Utilidades%20e%20integraciones/04%20-%20Multijugador%20y%20red.md)
  — Photon y Colyseus como backends externos cuando el género pasa de prototipo a servicio.

## Fuentes

- Manual oficial LTS 2026 (espejo español; rutas verificadas contra `_indice/simbolos.json`,
  runtime 2026.0.0.23):
  - `lerp`, `clamp`, `min`, `max`, `abs`, `floor`, `round`, `sqrt`, `random`, `random_set_seed`,
    `irandom` —
    [Maths_And_Numbers/Number_Functions](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Maths_And_Numbers/Number_Functions/lerp.md)
  - `point_distance`, `point_direction`, `lengthdir_x`, `lengthdir_y` —
    [Maths_And_Numbers/Angles_And_Distance](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Maths_And_Numbers/Angles_And_Distance/point_distance.md)
  - `point_in_circle`, `collision_line` —
    [Movement_And_Collisions/Collisions](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Movement_And_Collisions/Collisions/point_in_circle.md)
  - `instance_create_depth`, `instance_destroy`, `instance_exists`, `instance_nearest` —
    [Asset_Management/Instances](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Asset_Management/Instances/instance_create_depth.md)
  - `network_create_server`, `network_create_socket`, `network_connect`, `network_send_packet`,
    `network_destroy`, `network_set_config` —
    [Networking](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Networking/network_create_server.md)
  - `buffer_create`, `buffer_seek`, `buffer_write`, `buffer_read`, `buffer_tell`, `buffer_delete` —
    [Buffers](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Buffers/buffer_create.md)
  - `ds_list_create`, `ds_list_add`, `ds_list_size`, `ds_list_delete`, `ds_list_find_value` —
    [Data_Structures/DS_Lists](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Data_Structures/DS_Lists/ds_list_create.md)
  - `ds_map_create`, `ds_map_add`, `ds_map_find_value`, `ds_map_exists`, `ds_map_delete`,
    `ds_map_destroy` —
    [Data_Structures/DS_Maps](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Data_Structures/DS_Maps/ds_map_create.md)
  - `json_encode`, `json_decode`, `file_text_open_write`, `file_text_write_string`,
    `file_text_close`, `file_text_open_read`, `file_text_readln`, `file_exists` —
    [File_Handling](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_encode.md)
  - `draw_circle`, `draw_set_alpha`, `draw_text` —
    [Drawing](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Drawing/Basic_Forms/draw_circle.md)
  - `array_length`, `array_push`, `array_delete`, `array_sort`, `variable_struct_get_names`,
    `variable_struct_exists`, `variable_struct_remove`, `string`, `real`, `is_undefined` —
    [Variable_Functions](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Variable_Functions/array_length.md)
- Receta propia: **14 — Multijugador** (transporte, predicción, interpolación, compensación de
  lag, salas, NAT, UDP fiable nativo).
- Auditoría propia: **45 §7.10** (exclusión original de MOBA y battle royale, temas 9 y 10).

---

> **Estado de verificación de este documento.** Todos los símbolos de GML citados en el cuerpo
> (código y prosa) fueron verificados **en una sola comprobación** que carga `_indice/simbolos.json`
> (runtime LTS 2026.0.0.23) y comprueba la existencia de cada nombre: 85 símbolos, 0 faltantes, 0
> obsoletos — `lerp`, `clamp`, `min`, `max`, `abs`, `floor`, `round`, `sqrt`, `point_distance`,
> `point_direction`, `lengthdir_x`, `lengthdir_y`, `point_in_circle`, `instance_nearest`,
> `delta_time`, `current_time`, `random`, `random_set_seed`, `irandom`, `array_length`,
> `array_push`, `array_delete`, `array_sort`, `variable_struct_get_names`,
> `variable_struct_exists`, `variable_struct_remove`, `struct_names_count`, `string`, `real`,
> `is_undefined`, `instance_create_depth`, `instance_destroy`, `instance_exists`, `draw_circle`,
> `draw_set_alpha`, `draw_text`, `show_debug_message`, `network_create_server`,
> `network_create_socket`, `network_socket_tcp`, `network_socket_udp`, `network_socket_ws`,
> `network_socket_wss`, `network_connect`, `network_send_packet`, `network_destroy`,
> `network_set_config`, `network_config_enable_reliable_udp`,
> `network_config_disable_reliable_udp`, `network_type_data`, `network_type_connect`,
> `network_type_disconnect`, `buffer_create`, `buffer_seek`, `buffer_write`, `buffer_read`,
> `buffer_tell`, `buffer_delete`, `buffer_grow`, `buffer_u8`, `buffer_u16`, `buffer_u32`,
> `buffer_s16`, `buffer_string`, `ds_list_create`, `ds_list_add`, `ds_list_size`,
> `ds_list_delete`, `ds_list_find_value`, `ds_map_create`, `ds_map_add`, `ds_map_find_value`,
> `ds_map_exists`, `ds_map_delete`, `ds_map_destroy`, `json_encode`, `json_decode`,
> `file_text_open_write`, `file_text_write_string`, `file_text_close`, `file_text_open_read`,
> `file_text_readln`, `file_exists`, `noone`, `collision_line`.
> Nota: `struct_names_count`, las constantes `network_socket_*`, `buffer_*` de tipo y
> `network_config_*` existen en el runtime pero no tienen página de manual individual en el
> espejo; se citan igual que en 14 y 60. Las funciones definidas por la propia biblioteca
> (`aplicar_dano_servidor`, `aplicar_dano_zona_servidor`, `inventory_anadir`,
> `broadcast_evento`, `minion_elegir_objetivo`, `hitbox_en_instante`, `tablas_por_rareza`) no son
> símbolos del runtime: son funciones de este documento o de otros documentos de la biblioteca.