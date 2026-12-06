# 60 · MMORPG — mundo persistente, zonas y servidor autoritativo

> **Dificultad:** muy alta · **Requisito previo:** [14 · Multijugador](./14%20-%20Multijugador.md)
> leído entero — este documento **no repite** su netcode, lo aplica. Si nunca has hecho el
> multijugador de la 14, haz primero su apartado «Antes de empezar, en serio»: un MMORPG es
> esa receta multiplicada por mundo persistente, por muchos jugadores por sala y por cuentas
> que sobreviven a la sesión.

> **El hueco que cierra este documento.** La 14 resuelve «dos o cuatro jugadores en una sala
> con snapshots». Un MMORPG añade tres cosas que ahí no existen: **zonas** que el jugador
> atraviesa sin perder el mundo, **persistencia** (el personaje sigue existiendo cuando el
> servidor se reinicia) y **sesión** (una cuenta que se identifica antes de entrar al mundo).
> Este documento da los sistemas de esas tres piezas sobre los primitivos de la 14, y dice con
> toda honestidad **qué NO puede dar GML** (anti-cheat, emisión de credenciales, escala).

---

## 1 · La convención: qué promete un MMORPG

Un MMORPG no es «un multijugador grande». Es un contrato de tres promesas, y romper cualquiera
de ellas redefine el género:

1. **El mundo sigue sin ti.** El estado del personaje (nivel, inventario, posición, dinero)
   vive **fuera** de tu máquina y sobrevive a cerrar el juego, a reiniciar el servidor y a
   cualquier caída. La sesión es una visita, no el mundo.
2. **Compartes el espacio con otros jugadores de verdad.** No salas privadas de 4: zonas con
   decenas o cientos de personas a la vez, y por eso hace falta **gestión de interés** (§4) —
   nadie puede recibir el estado de todo el mundo.
3. **La progresión es acumulativa y verificable.** Tu nivel de hoy depende de lo que hiciste
   ayer. Eso significa que **el servidor guarda y el servidor decide**; el cliente nunca tiene
   autoridad sobre nada que importe (§2, §5, §7).

La diferencia práctica con la 14: allí una partida **empieza y termina** (lobby → partida →
resultado); aquí no hay «resultado» — hay **sesión**: entras, juegas, y al salir el mundo te
guarda como te dejó. Todo lo que sigue se lee con esa inversión.

| Pieza | La 14 te da | El MMORPG añade |
|---|---|---|
| Transporte | Sockets, buffers, snapshots (§4-§5) | Lo mismo, pero con **varias salas/zonas** simultáneas |
| Autoridad | Servidor valida intenciones (§2.2) | Igual, más **cadencia de guardado** y **clock del servidor** |
| Identidad | `net_id` por partida (§2.4) | **Cuenta** persistente + `net_id` de zona + sesión única |
| Estado | muere al terminar la partida | **Persiste entre sesiones** (§5) |
| Anti-cheat | «nunca confíes en el cliente» | Lo mismo, elevado a sistema completo (§7) |

---

## 2 · La decisión de arquitectura: autoridad del servidor, siempre

La 14 §2.1 ya eligió el modelo para shooters y top-down: **autoridad del servidor +
interpolación**, con predicción del cliente (§4.4) para que se sienta inmediato. En un MMORPG
esa elección **no es negociable**: cualquier otro modelo (P2P, lockstep entre jugadores)
concede a algún cliente autoridad sobre el estado del mundo, y §7 explica por qué un MMO
muere en días.

**Quién aloja el servidor.** Tres opciones reales, de más prototipo a más producción:

| Opción | Qué es | Cuándo usarla |
|---|---|---|
| **Servidor dedicado GameMaker** | Un build sin ventana del mismo proyecto (`network_create_server`, target de escritorio con opciones de servidor — 14 §8.7) | Prototipos, juegos pequeños, aprender el netcode entero |
| **Backend externo (Colyseus/Node)** | El servidor de salas y estado vive fuera de GameMaker; el cliente GameMaker solo habla su protocolo | Cuando necesitas escala, lobbies persistentes y operaciones reales |
| **Photon / Steamworks (extensiones)** | Servicio gestionado de rooms, chat y presencia (14 §1.2-§1.3) | Cuando no quieres operar servidores; ojo: Fusion Core 3 llega a **GMRT**, no al runtime GMS2 de esta biblioteca |

**Sharding por zonas.** Un MMO real no corre «un servidor para todo el mundo»: el mundo se
parte en **zonas** (regiónes con su propio límite de jugadores), y cada zona la atiende un
proceso. Eso no es solo escalabilidad: es lo que hace posible la gestión de interés (§4) y lo
que este documento usa como unidad de todo lo demás.

```
┌────────── cliente (GameMaker) ──────────┐   ┌────── servidor (dedicado o externo) ──────┐
│ input → intención (nunca posición)      │   │ auth → sesión → zona                     │
│ predicción local + reconciliación (14)  │◄─►│ simulación autoritativa por tick         │
│ room_goto por zona (§3)                 │   │ AOI + snapshot filtrado (§4)             │
│ interpolación de lo recibido (§4.5/14)  │   │ persistencia + autoguardado (§5)         │
└─────────────────────────────────────────┘   └──────────────────────────────────────────┘
```

> 🔺 **Regla de oro de este documento: el servidor es la única autoridad del mundo.** El
> cliente envía **intenciones** (me muevo, ataco, quiero ir a la zona X) y **nunca** estados
> (mi posición, mi daño, mi oro, mi nivel). Es la 14 §2.2 aplicada a un mundo persistente:
> si el cliente puede *declarar* su estado, cualquiera puede reescribirlo (§7).

---

## 3 · Zonas: rooms como segmentos del mundo

### 3.1 El modelo: una room por zona (recomendado)

GameMaker organiza el contenido en **rooms**. Para un MMORPG la decisión es:

| Modelo | Cómo | Por qué |
|---|---|---|
| **Una room por zona** ✅ | `room_goto()` al cambiar de zona; cada zona es una room propia | Límites de tamaño por room controlados, AOI por zona (§4), memoria solo de lo que se pisa, transiciones con pantalla de carga naturales |
| Una room gigante | Un único mundo enorme con cámara que sigue al jugador | Room enorme = límites de assets y de memoria; AOI contra toda la room; sin carga por zonas. Solo para mundos pequeños |

Con **una room por zona**, «zonas» y «salas del servidor» son la misma idea vista desde los dos
lados: el servidor sabe en qué zona está cada jugador (dato autoritativo), y el cliente dibuja
la room de esa zona.

### 3.2 El directorio de zonas

```gml
// ---------------------------------------------------------------------------
// scr_zonas — directorio de zonas del mundo
// ---------------------------------------------------------------------------

global.zonas           = {};      // id_zona (string) → struct
global.siguiente_zona  = 1;

/// @func zona_registrar(_nombre, _room, _spawn_x, _spawn_y)
/// @desc Registra una zona. La room es un asset de GameMaker; el spawn es donde
///       el servidor coloca al jugador al entrar. Las zonas adyacentes se
///       declaran aparte (una tabla propia de cada mundo).
/// @return {String} el id asignado a la zona.
function zona_registrar(_nombre, _room, _spawn_x, _spawn_y)
{
    var _id = string(global.siguiente_zona++);
    global.zonas[$ _id] = {
        id: _id, nombre: _nombre, room: _room,
        spawn_x: _spawn_x, spawn_y: _spawn_y
    };
    return _id;
}

/// @func zona_obtener(_id)
/// @desc Undefined si la zona no existe — quien pregunta del lado del servidor
///       debe comprobarlo antes de mover a nadie.
function zona_obtener(_id)
{
    if (!variable_struct_exists(global.zonas, _id)) { return undefined; }
    return global.zonas[$ _id];
}
```

### 3.3 El viaje entre zonas: el servidor decide, el cliente obedece

El cliente **pide** («quiero ir a la zona X»); el servidor comprueba que existe, que es
alcanzable desde la zona actual, y entonces mueve al jugador **y avisa al cliente**. El cliente
jamás declara en qué zona está: eso lo sabe el servidor, y el cliente lo aprende por el
mensaje `zona_change`.

```gml
// ---------------------------------------------------------------------------
// scr_zonas_viaje — lado del servidor
// ---------------------------------------------------------------------------

/// @func zona_viajar(_id_cliente, _id_zona_destino, _adyacencias)
/// @desc _adyacencias es una tabla propia del mundo: { id_zona: [ids_alcanzables] }.
///       Sin esa tabla, «ir a la zona X» sería un teletransporte a voluntad.
/// @return {Bool}
function zona_viajar(_id_cliente, _id_zona_destino, _adyacencias)
{
    var _destino = zona_obtener(_id_zona_destino);
    if (_destino == undefined) { return false; }

    // El registro de clientes es el de 14 §5.1 (objNetManager.clientes),
    // ampliado con zona/x/y — ver §5.2.
    var _cliente = objNetManager.clientes[$ string(_id_cliente)];
    if (_cliente == undefined) { return false; }

    if (!array_contains(_adyacencias[$ _cliente.zona], _id_zona_destino)) { return false; }

    _cliente.zona = _id_zona_destino;
    _cliente.x    = _destino.spawn_x;
    _cliente.y    = _destino.spawn_y;

    // Avisa al cliente para que cambie de room y pida snapshot nuevo (§3.4).
    var _b = net_buffer_nuevo(NetMsg.zona_change);
    buffer_write(_b, buffer_u32, real(_id_zona_destino));
    net_enviar(_cliente.socket, _b);
    return true;
}
```

> ⚠️ **Los mensajes nuevos se AÑADEN al `enum NetMsg` de la 14 §5.0/§10.1, no se
> redeclara.** La 14 §10.1 ya explica el motivo (GameMaker no permite declarar el mismo enum
> dos veces) y llega hasta el valor 65. Los de este documento son:

```gml
// Valores a añadir al enum NetMsg existente (continúan la numeración de la 14):
//   auth_login   = 70   // cliente → servidor: token de sesión (§6)
//   auth_ok      = 71   // servidor → cliente: tu id de cuenta + personaje
//   auth_fail    = 72   // servidor → cliente: token inválido o sesión duplicada
//   zona_request = 73   // cliente → servidor: «quiero ir a la zona X»
//   zona_change  = 74   // servidor → cliente: «estás en la zona X» (§3.3)
//   zona_denied  = 75   // servidor → cliente: no existe, no es alcanzable o no es adyacente
```

### 3.4 El cambio de zona en el cliente: limpiar, cambiar de room, pedir snapshot

```gml
// ---------------------------------------------------------------------------
// scr_zonas_cliente — lado del cliente, al recibir NetMsg.zona_change
// ---------------------------------------------------------------------------

/// @func cliente_cambiar_zona(_id_zona)
/// @desc Misma limpieza que la desconexión de 14 §5.10: las entidades de la zona
///       anterior mueren, los snapshots de interpolación se descartan, y se pide
///       un snapshot fresco de la zona nueva (el AOI del §4 lo rellenará).
function cliente_cambiar_zona(_id_zona)
{
    var _zona = zona_obtener(_id_zona);
    if (_zona == undefined) { return; }

    var _nm = objNetManager;

    // 1. Destruir las entidades de la zona anterior (14 §5.10).
    var _ids = variable_struct_get_names(_nm.entidades);
    for (var _i = 0; _i < array_length(_ids); _i++)
    {
        var _e = _nm.entidades[$ _ids[_i]];
        if (instance_exists(_e)) { instance_destroy(_e); }
    }
    _nm.entidades         = {};
    _nm.snapshot_anterior = noone;
    _nm.snapshot_reciente = noone;

    // 2. Cambiar de room y pedir el primer snapshot de la zona nueva.
    room_goto(_zona.room);
    net_solicitar_snapshot();
}
```

`net_solicitar_snapshot()` es un mensaje de un solo tipo (`zona_request` reutilizable o un
`snapshot_request` propio) con `net_buffer_nuevo()` + `net_enviar()`, el mismo patrón de la 14
§5.3. La **pantalla de carga** entre «pido zona» y «llega `zona_change`» es trabajo de UI con
los patrones de [41 · Transiciones, carga y pausa](./41%20-%20Transiciones%2C%20carga%20y%20pausa.md):
el viaje entre zonas es una carga, y el jugador debe verlo como tal.

### 3.5 Objetos persistentes: qué sobrevive a `room_goto`

`room_goto()` destruye las instancias de la room anterior salvo las marcadas **persistent**
(flag `Persistent` del recurso, no una función). En un MMORPG:

- **Persistente:** `objNetManager` (la conexión), el economy manager, el registro de clientes.
- **NO persistente:** jugadores, NPCs, drops, proyectiles — todo lo que es **estado de zona**.
  Si un jugador fuera persistente, al cambiar de room seguiría «existiendo» en la anterior con su
  posición vieja: el servidor es quien debe moverlo (§3.3), no la room.

> 💡 **La trampa clásica:** marcar el objeto del jugador como persistente «para no perderlo al
> cambiar de room». El jugador no se pierde: se **duplica de estado** (una instancia en la room
> vieja con posición vieja, otra en la nueva). El jugador es estado de zona: muere con la room
> y el servidor lo resucita en el spawn de la zona destino con los datos guardados (§5).

---

## 4 · Gestión de interés y AOI (área de interés)

### 4.1 Por qué es obligatorio

La 14 §8.2 lo dice para mundos grandes: «no envíes entidades lejanas». En un MMORPG no es una
optimización, es la diferencia entre jugar y no jugar: una zona con 200 jugadores y 2 000
entidades no cabe en un snapshot (14 §4.3: paquetes < ~1200 bytes). El servidor debe enviar a
cada cliente **solo lo que hay cerca de su personaje** — su **área de interés (AOI)**.

El mecanismo estándar: una **rejilla espacial** en el servidor. Cada entidad vive en la celda
que le toca; para construir el snapshot de un jugador, se recorren solo las celdas que caen
dentro de su radio de interés.

### 4.2 La rejilla espacial (lado del servidor)

```gml
// ---------------------------------------------------------------------------
// scr_aoi — rejilla espacial del servidor
// ---------------------------------------------------------------------------

#macro AOI_CELDA 512      // píxeles por celda de la rejilla
#macro AOI_RADIO  900     // radio de interés en píxeles (ajústalo a tu zoom)

global.aoi = ds_map_create();   // clave "cx*100000+cy" → array de net_ids

/// @func aoi_clave(_x, _y)
/// @desc Clave de la celda que contiene (_x, _y). Las coordenadas de una zona
///       nunca son negativas, así que div entera basta (floor solo haría falta
///       con coordenadas negativas).
function aoi_clave(_x, _y)
{
    return string((_x div AOI_CELDA) * 100000 + (_y div AOI_CELDA));
}

/// @func aoi_insertar(_net_id, _x, _y)
function aoi_insertar(_net_id, _x, _y)
{
    var _clave = aoi_clave(_x, _y);
    if (!ds_map_exists(global.aoi, _clave))
    {
        ds_map_add(global.aoi, _clave, []);
    }
    array_push(ds_map_find_value(global.aoi, _clave), _net_id);
}

/// @func aoi_quitar(_net_id, _x, _y)
function aoi_quitar(_net_id, _x, _y)
{
    var _clave = aoi_clave(_x, _y);
    if (!ds_map_exists(global.aoi, _clave)) { return; }

    var _lista = ds_map_find_value(global.aoi, _clave);
    for (var _i = 0; _i < array_length(_lista); _i++)
    {
        if (_lista[_i] == _net_id)
        {
            array_delete(_lista, _i, 1);
            return;
        }
    }
}

/// @func aoi_levantar(_x, _y, _radio)
/// @desc Todos los net_ids dentro de _radio de (_x, _y). Solo mira las celdas
///       que solapan el círculo, NO la zona entera: ese es todo el ahorro.
/// @return {Array<Real>}
function aoi_levantar(_x, _y, _radio)
{
    var _resultado = [];
    var _cx0 = (_x - _radio) div AOI_CELDA;
    var _cx1 = (_x + _radio) div AOI_CELDA;
    var _cy0 = (_y - _radio) div AOI_CELDA;
    var _cy1 = (_y + _radio) div AOI_CELDA;

    for (var _cx = _cx0; _cx <= _cx1; _cx++)
    {
        for (var _cy = _cy0; _cy <= _cy1; _cy++)
        {
            var _clave = string(_cx * 100000 + _cy);
            if (!ds_map_exists(global.aoi, _clave)) { continue; }

            var _lista = ds_map_find_value(global.aoi, _clave);
            for (var _i = 0; _i < array_length(_lista); _i++)
            {
                var _id    = _lista[_i];
                var _clave_ent = string(_id);
                // Id viejo en la rejilla: la entidad puede ya no existir. Se comprueba
                // la clave ANTES de indexar (indexar una clave ausente devuelve
                // undefined, y instance_exists(undefined) no es una comprobación válida).
                if (!variable_struct_exists(objNetManager.entidades, _clave_ent)) { continue; }
                var _e = objNetManager.entidades[$ _clave_ent];
                if (!instance_exists(_e)) { continue; }

                if (point_distance(_x, _y, _e.x, _e.y) <= _radio)
                {
                    array_push(_resultado, _id);
                }
            }
        }
    }
    return _resultado;
}
```

**Mover en la rejilla: barato si solo actúas al cruzar de celda.** Se comprueba la celda en
cada tick (comparar dos claves es O(1)); solo cuando la celda **cambia** se reescribe:

```gml
/// @func aoi_mover(_net_id, _x_ant, _y_ant, _x_nue, _y_nue)
/// @desc Llámalo cada tick con la posición anterior y la nueva de la entidad.
function aoi_mover(_net_id, _x_ant, _y_ant, _x_nue, _y_nue)
{
    var _clave_ant = aoi_clave(_x_ant, _y_ant);
    var _clave_nue = aoi_clave(_x_nue, _y_nue);
    if (_clave_ant == _clave_nue) { return; }   // sigue en la misma celda: gratis

    aoi_quitar(_net_id, _x_ant, _y_ant);
    aoi_insertar(_net_id, _x_nue, _y_nue);
}
```

### 4.3 El snapshot filtrado por AOI

El formato del registro es el de la 14 §5.0 (19 bytes por entidad). La única diferencia con
`servidor_enviar_snapshot()` de la 14 §5.2 es **qué entidades se escriben**: las del AOI del
destinatario, no todas.

```gml
/// @desc Servidor — variante del snapshot de 14 §5.2 para un MMORPG:
///       filtra por el AOI del cliente destinatario antes de escribir el contador.
/// @param {Struct} _destino  El cliente destinatario (con x, y de §5.2).
function servidor_snapshot_aoi(_destino)
{
    var _b = net_buffer_nuevo(NetMsg.server_snapshot);
    buffer_write(_b, buffer_u32, objNetManager.tick_local);

    var _interesados = aoi_levantar(_destino.x, _destino.y, AOI_RADIO);
    buffer_write(_b, buffer_u16, array_length(_interesados));

    for (var _i = 0; _i < array_length(_interesados); _i++)
    {
        var _ent = objNetManager.entidades[$ string(_interesados[_i])];
        // Mismos 19 bytes que 14 §5.0: net_id, propietario, tipo, x, y, vel_x,
        // vel_y, hp, equipo (buffer_write con buffer_u32/buffer_s16/buffer_u8).
        buffer_write(_b, buffer_u32, real(_interesados[_i]));
        buffer_write(_b, buffer_u32, _ent.propietario);
        buffer_write(_b, buffer_u8,  _ent.tipo_entidad);
        buffer_write(_b, buffer_s16, round(_ent.x));
        buffer_write(_b, buffer_s16, round(_ent.y));
        buffer_write(_b, buffer_s16, round(_ent.vel_x * 100));
        buffer_write(_b, buffer_s16, round(_ent.vel_y * 100));
        buffer_write(_b, buffer_u8,  _ent.hp);
        buffer_write(_b, buffer_u8,  _ent.equipo);
    }

    net_enviar(_destino.socket, _b);
}
```

Presupuesto de ancho de banda (14 §4.3): con AOI de 900 px en una zona densa, un cliente
recibe tipicamente 20-40 entidades → ~400-800 bytes por snapshot; a 10-20 Hz son 4-16 KB/s por
cliente. Un snapshot de zona completa con 200 jugadores serían ~4 KB por paquete **por
cliente**, fuera del MTU y por encima de lo que un cliente doméstico sostiene: por eso el AOI
no es opcional.

### 4.4 El lado del cliente: solo interpolas lo que recibes

El cliente de la 14 ya hace esto (§4.5, §5.6): crea las entidades que llegan en el snapshot,
interpola las remotas y predice la propia. Con AOI hay una regla añadida: **una entidad que
desaparece del snapshot no es un bug, es que saliste de su AOI** — destrúyela sin esperar un
`kill_entity`. Y al entrar en una zona nueva (§3.4), el primer snapshot la rellena.

> 💡 **El radio de AOI se elige por juego, no por engine.** En un MMO top-down denso
> (20-40 jugadores visibles) 900 px sirve; en uno de explores solitarios basta la mitad. Mide:
> con `AOI_RADIO` demasiado grande el ancho de banda se dispara; demasiado pequeño, los
> jugadores «aparecen de la nada» al acercarse. El valor se calibra con la misma densidad de
> entidades que esperas por zona.

---

## 5 · Persistencia y fronteras de guardado

### 5.1 El personaje es dato del servidor

La regla de la 14 §2.2, llevada al extremo: **todo lo que define al personaje vive y se decide
en el servidor**. Nivel, XP, oro, inventario, zona y posición son campos del registro de
cliente del servidor (la 14 §5.1, ampliado), nunca variables que el cliente pueda reescribir
para ganarse ventajas.

```gml
// ---------------------------------------------------------------------------
// scr_servidor_cliente — el registro de clientes de 14 §5.1, ampliado
// ---------------------------------------------------------------------------

// En network_type_connect (14 §5.4), el registro nuevo lleva además:
//   socket: _sock,                 // el socket mismo: hace falta para enviar a este cliente
//   zona: "", x: 0, y: 0,          // estado de mundo (lo fija §3.3)
//   personaje: undefined,          // el struct del personaje (§5.2) o undefined
//   cuenta: undefined              // id de cuenta tras auth (§6)

// Al desconectar (network_type_disconnect), ANTES de borrar el registro:
//   personaje_guardar(_cliente.personaje);   // §5.3 — el mundo te guarda al salir
```

### 5.2 El personaje como struct serializable

```gml
// ---------------------------------------------------------------------------
// scr_personaje — el personaje como dato del servidor
// ---------------------------------------------------------------------------

/// @func personaje_serializar(_p)
/// @desc Un struct plano, listo para JSON. El inventario reutiliza el formato de
///       pilas de 04 · 04 §5.2 (array de { id, cantidad }), no una clase nueva.
/// @return {Struct}
function personaje_serializar(_p)
{
    return {
        version:     1,
        nombre:      _p.nombre,
        nivel:       _p.nivel,
        xp:          _p.xp,
        oro:         _p.oro,
        inventario:  _p.inventario,          // [{ id, cantidad }, ...]
        zona:        _p.zona,
        x:           _p.x,
        y:           _p.y,
        guardado_en: date_current_datetime() // sello para auditar la antigüedad del dato
    };
}

/// @func personaje_deserializar(_datos)
/// @desc Reconstruye el struct al cargar. La versión permite migrar formatos
///       viejos: si _datos.version es anterior a la actual, aplica la migración
///       antes de devolver (nunca asumas que el JSON guardado es del formato de hoy).
/// @return {Struct|Undefined}
function personaje_deserializar(_datos)
{
    if (_datos == undefined || !variable_struct_exists(_datos, "version")) { return undefined; }
    if (_datos.version > 1) { return undefined; }   // formato futuro: rechazar

    return {
        nombre: _datos.nombre, nivel: _datos.nivel, xp: _datos.xp,
        oro: _datos.oro, inventario: _datos.inventario,
        zona: _datos.zona, x: _datos.x, y: _datos.y
    };
}
```

### 5.3 Las fronteras de guardado: cuándo se escribe

Guardar **en cada evento** es una pesadilla de I/O; guardar **solo al salir** pierde todo en
una caída. La respuesta estándar son cuatro fronteras:

| Frontera | Cuándo | Por qué |
|---|---|---|
| **Cambio de zona** (§3.3) | Al confirmar `zona_viajar` | Es una transición natural: el estado cambia de room y conviene fijarlo |
| **Desconexión** (§5.1) | En `network_type_disconnect` | La salida limpia del mundo |
| **Autoguardado** | Cada N minutos (3-10), con `current_time` | Acota la pérdida ante una caída: «perderás como mucho N minutos» |
| **Compra/loot/persistente** | En cada acción que altera dinero o ítems | Son las acciones que el jugador audita; si falla el guardado, se ve |

```gml
// ---------------------------------------------------------------------------
// obj_servidor — Step: el autoguardado
// ---------------------------------------------------------------------------

#macro AUTOGUARDADO_MS 300000    // 5 minutos: la ventana máxima de pérdida

// Create (persistente):
ultimo_autoguardado = current_time;

// Step:
if (current_time - ultimo_autoguardado > AUTOGUARDADO_MS)
{
    var _claves = variable_struct_get_names(objNetManager.clientes);
    for (var _i = 0; _i < array_length(_claves); _i++)
    {
        var _cliente = objNetManager.clientes[$ _claves[_i]];
        if (_cliente.personaje != undefined) { personaje_guardar(_cliente.personaje); }
    }
    ultimo_autoguardado = current_time;
}
```

### 5.4 Escribir el guardado: prototipo y producción

El **prototipo** escribe un JSON por personaje en disco (funciones de [01 · 14 §9](../01%20-%20Fundamentos/14%20-%20Persistencia%20y%20archivos.md)
y las de texto verificadas abajo):

```gml
// ---------------------------------------------------------------------------
// scr_guardado — el guardado del prototipo (servidor dedicado)
// ---------------------------------------------------------------------------

/// @func personaje_guardar(_p)
/// @desc Escribe el JSON del personaje. Un archivo por cuenta.
/// @return {Bool}
function personaje_guardar(_p)
{
    var _json = json_encode(personaje_serializar(_p));
    var _ruta = "datos/" + _p.cuenta + ".json";

    var _archivo = file_text_open_write(_ruta);
    if (_archivo < 0) { return false; }

    file_text_write_string(_archivo, _json);
    file_text_close(_archivo);
    return true;
}

/// @func personaje_cargar(_cuenta)
/// @desc Undefined si no hay archivo o el JSON no es de una versión conocida.
/// @return {Struct|Undefined}
function personaje_cargar(_cuenta)
{
    var _ruta = "datos/" + _cuenta + ".json";
    if (!file_exists(_ruta)) { return undefined; }

    var _archivo = file_text_open_read(_ruta);
    var _linea   = file_text_readln(_archivo);
    file_text_close(_archivo);

    return personaje_deserializar(json_decode(_linea));
}
```

> ⚠️ **Esto es prototipo, no producción.** Un MMO real persiste en una base de datos detrás de
> un backend (la opción «Backend externo» de §2): el servidor dedicado GameMaker envía el
> mismo struct serializado al backend y este escribe en la DB. Los archivos de arriba sirven
> para aprender el ciclo completo (guardar → matar el servidor → reabrir → el personaje sigue
> ahí) sin operar nada. [01 · 14](../01%20-%20Fundamentos/14%20-%20Persistencia%20y%20archivos.md)
> cubre el guardado **local** (perfiles, ajustes): eso sigue existiendo en un MMO, pero es lo
> de más menor importancia — el estado que importa nunca vive en el disco del cliente.

---

## 6 · Sesión y autenticación: la frontera antes del mundo

### 6.1 El handshake: identificarse ANTES de entrar

Un MMORPG no acepta conexiones anónimas al mundo: primero **sesión**. El flujo, sobre los
primitivos de la 14:

1. El cliente conecta (TCP, 14 §5.3) — todavía sin derecho a nada.
2. El cliente manda `auth_login` con un **token** (§6.2).
3. El servidor valida el token contra el **servicio de autenticación** (§6.3) y responde
   `auth_ok` (con su `id` de cuenta y su personaje) o `auth_fail`.
4. Solo tras `auth_ok` el servidor empieza a mandar snapshots y a aceptar intenciones.

Hasta el paso 4, el socket existe pero el cliente **no es nadie**: no recibe mundo, no puede
enviar inputs. Esto es la 14 §10.1 (salas) llevada a cuentas: la sala de espera de la 14 es
aquí la **pantalla de login**.

```gml
// ---------------------------------------------------------------------------
// scr_auth — handshake de sesión (lado del cliente)
// ---------------------------------------------------------------------------

/// @func cliente_login(_token)
/// @desc Primer mensaje tras conectar, antes de cualquier input. El token lo
///       consiguió el cliente antes (login con usuario/contraseña contra el
///       servicio de autenticación — §6.3); GameMaker solo lo TRANSPARTA.
function cliente_login(_token)
{
    var _b = net_buffer_nuevo(NetMsg.auth_login);
    buffer_write(_b, buffer_string, _token);
    net_enviar(objNetManager.socket, _b);
}
```

### 6.2 Qué puede y qué no puede hacer GML con las credenciales

**GML puede:** transportar el token, compararlo contra una copia que el servidor tenga,
rechazar sesiones duplicadas (una cuenta, una conexión viva — la segunda conexión recibe
`auth_fail`), y caducar la sesión por inactividad.

**GML NO puede:** emitir credenciales, verificar contraseñas de forma segura (el hash y la
comparación constant-time viven en el backend), ni proteger el token del cliente. La
autenticación con tokens sobre HTTP que ya está escrita en
[04 · 17 §6](./17%20-%20Interoperabilidad%20con%20la%20web%20%28HTML5%29.md) es el flujo
correcto: el cliente se autentica contra el servicio (que emite el token), y el servidor de
juego solo **confirma** que el token es válido. Regla de credenciales de esta biblioteca:
ninguna contraseña ni token se escribe en código, config o documento (§7 de las reglas del
usuario; el token se lee de la respuesta del servicio en el momento de usarlo).

### 6.3 Caducidad, latido y sesión duplicada

Tres reglas de sesión que el servidor aplica solo:

- **Latido y plazo.** Si un cliente no manda nada en X segundos, se desconecta — y al
  desconectar se **guarda** (§5.1). El manual advierte que perder el servidor no dispara
  `network_type_disconnect` en el cliente (14 §4.2 bis): el plazo lo pone el juego, con
  mensajes de latido, no el transporte.
- **Sesión única.** Una cuenta con dos conexiones: la segunda recibe `auth_fail` y se cierra.
  Sin esto, dos clientes con la misma cuenta se pisan el estado del personaje.
- **Caducidad por inactividad.** La sesión muere tras N minutos sin inputs; al revivirla, el
  cliente vuelve a pasar por `auth_login` (el token sigue siendo válido; la sesión no).

El **rate limiting** de las peticiones al backend (cuántas veces puede un cliente llamar al
servicio de auth o al de guardado) está resuelto en
[13 · 10 §14.7](../13%20-%20Dise%C3%B1o%20y%20producci%C3%B3n%20de%20videojuegos/10%20-%20Testing%20y%20QA.md)
y se aplica en el backend, no en GML.

---

## 7 · Anti-cheat: la honestidad que este género exige

### 7.1 Lo que GML solo NO puede darte

Esta es la parte que ningún documento de netcode dice alto y claro, y en un MMORPG se paga
cara. **El cliente GameMaker no es un entorno de confianza:**

- **El bytecode es extraíble.** La lógica del cliente se puede desmontar; ofuscar retarda, no
  protege. Nada de «esconder la fórmula del daño en el cliente» funciona.
- **La memoria es editable.** Un cliente puede reescribir sus propias variables (vida, oro,
  posición) con herramientas externas. Ningún GML puede impedirlo.
- **El reloj del cliente es suyo.** `current_time` es solo lectura, pero es el reloj DE ESA
  máquina: un cliente puede manipular su entorno para engañarlo. Los cooldowns se miden en el
  **reloj del servidor** (`current_time` del proceso servidor), nunca en el del cliente.
- **Los paquetes los puede fabricar cualquiera.** Cualquiera que hable el protocolo puede
  conectarse: la autenticación (§6) es la única barrera, y solo si el backend la emite bien.

> 🔺 **Conclusión sin rodeos: el anti-cheat de un MMORPG es un problema de SERVIDOR y de
> OPERACIONES, no de GML.** Todo lo que sí puedes construir está en la tabla de abajo, y todo
> es validación del lado del servidor. Lo que no puedes construir —intangibilidad del cliente—
> no existe en GameMaker ni en ningún motor: se compensa con autoridad, no con esconderijas.

### 7.2 Lo que SÍ puedes construir (todo en el servidor)

| Vector de trampa | Dónde se corta | Pieza de esta biblioteca |
|---|---|---|
| Daño/XP falsos | El servidor calcula TODO el daño y la XP; el cliente solo declara intenciones | 14 §2.2 + §5.8 (`aplicar_intencion`) |
| Speed hack / teleport | El servidor valida velocidad contra `delta_time` y dist máx por tick (§7.3) | 14 §5.8 |
| Duplicar loot | El RNG y la entrega del loot son del servidor; las acciones son idempotentes por número de secuencia | 14 §5.3 (secuencia) + §5.8 |
| Manipular el tiempo | Cooldowns medidos con el reloj del servidor | §7.1 |
| Spam de paquetes | Rate limit por socket en el servidor | [13 · 10 §14.7](../13%20-%20Dise%C3%B1o%20y%20producci%C3%B3n%20de%20videojuegos/10%20-%20Testing%20y%20QA.md) |
| Cliente falso | Token de sesión emitido y validado por el backend (§6) | [04 · 17 §6](./17%20-%20Interoperabilidad%20con%20la%20web%20%28HTML5%29.md) |
| Cuentas robadas | Caducidad de sesión + sesión única (§6.3) | §6.3 |

### 7.3 Validación de velocidad: el ejemplo mínimo

```gml
// ---------------------------------------------------------------------------
// scr_anticheat — validación de movimiento (lado del servidor)
// ---------------------------------------------------------------------------

#macro VELOCIDAD_MAXIMA 220     // px/seg: la velocidad máxima legítima del juego

/// @func servidor_validar_movimiento(_x_ant, _y_ant, _x_nue, _y_nue)
/// @desc Se llama desde el callback aplicar_intencion de 14 §5.8 con la posición
///       anterior y la que el servidor acaba de simular. delta_time está en
///       microsegundos; la distancia permitida es velocidad × tiempo transcurrido.
/// @return {Bool} false = el movimiento es imposible: rechazar y corregir.
function servidor_validar_movimiento(_x_ant, _y_ant, _x_nue, _y_nue)
{
    var _dt_seg = delta_time / 1000000;
    var _dist   = point_distance(_x_ant, _y_ant, _x_nue, _y_nue);
    return (_dist <= VELOCIDAD_MAXIMA * _dt_seg);
}
```

Lo mismo se aplica a todo lo que el cliente *pide*: enfriamientos de habilidad (medidos con el
reloj del servidor), alcance de ataque, cadencia de disparo, y el botín (tirada y reparto en
el servidor con `random()`, nunca en el cliente). Un truco que la 14 ya da y que aquí se
eleva a norma: **el servidor nunca aplica una intención dos veces** — la secuencia de input
(14 §5.3) hace que un paquete repetido sea inerte.

> 💡 **Detección de anomalías, no prohibición.** Con validación estricta, el trampeador no
> gana: simplemente sus acciones se rechazan. Los registros de rechazos (velocity excesiva,
> paquetes fuera de rango, patrones imposibles) alimentan una lista de ban **del lado del
> servidor** — esa lista es dato de operación, no de GML: vive en el backend o en el proceso
> servidor, y se consulta al hacer `auth_login`.

---

## 8 · Orden de construcción

El género se construye por capas, y cada capa se verifica antes de la siguiente. Saltarse una
capa es la forma más rápida de construir un MMO que no funciona:

0. **El juego local primero.** La versión single-player del core loop (combate, progresión,
   inventario — [04 · 04](./04%20-%20RPG%20_%20Action%20RPG.md)) funcionando SIN red. Es la
   regla «Antes de empezar, en serio» de la 14: sin juego local, la red solo multiplica un
   juego roto.
1. **Transporte + sala** (14 §5): TCP, lobby, conexión/desconexión limpia. Verificación: dos
   procesos se ven y se desconectan sin fugas (buffers, `network_destroy`).
2. **Una zona, dos jugadores, autoridad del servidor**: intenciones, predicción y
   reconciliación (14 §4.4, §5.7). Verificación: con 120 ms de latencia simulada
   (`rollback_define_extra_network_latency` solo si vas por Opera GX — 14 §4.6 bis; si no,
   retarda el envío a mano), el movimiento se siente bien y las correcciones son suaves.
3. **AOI + snapshot filtrado** (§4). Verificación: con 200 entidades de relleno, el snapshot
   por cliente cabe en < 1200 bytes y las entidades lejanas NO llegan.
4. **Persistencia** (§5): personaje como struct del servidor, autoguardado, guardado en
   cambio de zona y desconexión. Verificación decisiva: **mata el proceso servidor y
   reábrelo** — el personaje vuelve con el mismo oro y nivel (la comprobación que
   [13 · 10 §8.6](../13%20-%20Dise%C3%B1o%20y%20producci%C3%B3n%20de%20videojuegos/10%20-%20Testing%20y%20QA.md)
   exige para cualquier guardado).
5. **Sesión/auth** (§6): token, sesión única, latido. Verificación: dos clientes con la misma
   cuenta — el segundo recibe `auth_fail`.
6. **Varias zonas y transición** (§3): `zona_request`/`zona_change`, limpieza de entidades,
   pantalla de carga. Verificación: el cliente NO puede declararse en otra zona (el servidor
   rechaza `zona_request` a zona no adyacente).
7. **Capas de producto**: chat por zona (14 §5.9), grupos, economía, misiones
   ([13 · 12 §6.5](../13%20-%20Dise%C3%B1o%20y%20producci%C3%B3n%20de%20videojuegos/12%20-%20Dise%C3%B1o%20narrativo%20y%20di%C3%A1logos.md)).
8. **Operaciones**: servidor dedicado, monitorización de caídas, backups del guardado (§5.4), lista de
   ban (§7.2). Esto no es GML, pero sin esto no hay MMO.

---

## 9 · Errores clásicos y cómo evitarlos

| Error | Síntoma | Solución |
|---|---|---|
| El cliente declara su zona/posición | Teleports, jugadores en zonas donde no están | El servidor decide (§3.3); el cliente solo pide |
| Snapshot de la zona entera | Paquetes > 1200 bytes, lag y desconexiones | AOI (§4): solo lo que hay cerca del jugador |
| Recalcular el AOI reescribiendo todas las celdas cada tick | CPU del servidor se dispara con muchos jugadores | `aoi_mover` solo al cruzar de celda (§4.2) |
| Guardar el personaje en el cliente | Dupes, estados imposibles, trivales trampeos | El personaje es dato del servidor (§5.1) |
| Guardar solo al desconectar | Una caída del servidor borra horas de juego | Autoguardado con ventana acotada (§5.3) |
| Marcar al jugador como persistente | Duplicado de estado entre rooms | El jugador es estado de zona (§3.5) |
| Confiar en el reloj del cliente para cooldowns | Habilidades cada frame | Cooldowns con el reloj del servidor (§7.1) |
| Sin sesión única | Dos clientes con la misma cuenta se pisan el estado | `auth_fail` en la segunda conexión (§6.3) |
| Esperar `network_type_disconnect` al perder el servidor | Clientes fantasma que nunca se limpian | Latido + plazo del juego (§6.3; 14 §4.2 bis) |
| Anti-cheat «en el cliente» (ofuscar, esconder fórmulas) | Trampas que siguen funcionando | Autoridad del servidor (§7): validar, no esconder |
| Empezar por tres zonas y 50 jugadores | Nada funciona y no sabes cuál pieza falla | Orden de construcción (§8): una zona, dos jugadores, y capas |
| Guardado con I/O en cada evento | El servidor se traba al escribir | Fronteras de guardado (§5.3), no evento por evento |

---

## 10 · Cuándo NO construir un MMORPG en GameMaker

La honestidad que este género exige, igual que §7:

- **Si nunca has hecho el multijugador de la 14.** Un MMORPG es esa receta × mundo persistente
  × cuentas × muchos jugadores. Haz primero el coop de la 14 (su lista «Antes de empezar»);
  si el netcode básico te ahoga, el MMO te ahogará el triple.
- **Si tu meta son miles de jugadores concurrentes en un mundo único desde el día uno.** El
  cliente GameMaker aguanta; lo que NO es fortaleza de GameMaker es la **operación** de ese
  servidor: sharding, DB, colas, monitorización. Para eso, el backend va fuera (Colyseus/Node o
  servicio gestionado — §2) y el trabajo real es de infraestructura, no de GML.
- **Si lo que quieres es «sensación MMO» sin jugadores reales** (una ciudad con NPCs que viven,
  simulación social, un mundo que progresa sin ti). Eso es un single-player con sistemas de
  simulación: [04 · 05](./05%20-%20Roguelike%20y%20generaci%C3%B3n%20procedural.md) y
  [13 · 01](../13%20-%20Dise%C3%B1o%20y%20producci%C3%B3n%20de%20videojuegos/01%20-%20Dise%C3%B1o%20de%20juego%20-%20core%20loop,%20mec%C3%A1nicas,%20balance%20y%20dificultad.md),
  sin una línea de netcode. Construir red para eso es elegir el género más caro posible para
  un problema que no lo necesita.
- **Si tu target principal es HTML5 o consola.** HTML5 no puede alojar servidor y solo llega
  por WebSocket (14 §4.1); consolas sin IPv6 (14 §7). Un MMO necesita servidor propio: si tu
  plataforma es HTML5, el servidor es externo forzosamente y el proyecto cambia de forma.
- **Si eres un equipo de una persona sin experiencia en operaciones.** El cuello de botella de
  un MMO no es grafistar ni programar zonas: es guardar sin perder datos, mantener el servidor
  en pie y gestionar cuentas. Si esas tres cosas no las puedes operar, el alcance realista es
  un **coop o un MMO de decenas de jugadores**, no un mundo persistente masivo.

> 💡 **El umbral honesto:** GameMaker es un buen **cliente** para un MMORPG (2D, ligero, con
> sockets y buffers completos). Lo que hace difícil el género no es el motor: es que un MMO es
> sobre todo **servidor, datos y operaciones**. Decide si ese es tu proyecto antes de abrir el
> editor de rooms.

---

## 11 · Puntos clave

1. **El servidor es la única autoridad del mundo.** El cliente envía intenciones, nunca
   estados: ni posición, ni daño, ni oro, ni zona (§2, §7).
2. **Una room por zona**, con `room_goto()` en la transición; el jugador NO es persistente —
   es estado de zona que el servidor resucita en el spawn destino (§3).
3. **El servidor decide el viaje entre zonas**: el cliente pide, el servidor valida
   adyacencia y existence, y avisa con `zona_change` (§3.3).
4. **AOI obligatorio**: rejilla espacial en el servidor + snapshot filtrado por radio; sin
   eso, un snapshot de zona no cabe en un paquete (§4).
5. **El personaje es dato del servidor** con cuatro fronteras de guardado: cambio de zona,
   desconexión, autoguardado y acciones que alteran dinero o ítems (§5).
6. **La prueba decisiva del guardado**: matar el proceso servidor y reabrirlo — el personaje
   debe seguir ahí (§5.4, §8 paso 4).
7. **Sesión antes de mundo**: token emitido por el backend, sesión única, latido con plazo
   propio (§6). GML transporta y compara credenciales; no las emite ni las protege.
8. **Anti-cheat honesto**: GML no puede proteger al cliente (bytecode extraíble, memoria
   editable, reloj del cliente). Todo lo que funciona es validación del servidor (§7).
9. **Orden de construcción por capas**: juego local → transporte → una zona → AOI →
   persistencia → auth → varias zonas → producto → operaciones (§8).
10. **Cuándo NO**: si buscas miles de CCU, «sensación MMO» sin jugadores, o eres solo sin
    operaciones — el género se reescala o se cambia (§10).

---

## 12 · Ejercicio propuesto

> **Objetivo:** construir el prototipo «puerta a MMO» — dos zonas, dos jugadores, servidor
> autoritativo, AOI y persistencia real — y verificar las tres promesas del §1 con pruebas
> que se puedan repetir.

1. **Juego local primero (paso 0 de §8).** Sala con un personaje que se mueve, combate y
   guarda su estado en un JSON local (01 · 14). Que funcione SIN red.
2. **Transporte (14 §5).** Servidor TCP + cliente; lobby con dos procesos; conexión y
   desconexión limpia. Verifica: cerrar el cliente no deja registro fantasma en el servidor.
3. **Dos zonas y transición.** Registra `zona_registrar()` para dos rooms con spawns;
   implementa `zona_request`/`zona_change` (§3.3-§3.4) con pantalla de carga. Verifica:
   (a) al cambiar de zona, las entidades viejas mueren y las nuevas llegan; (b) un cliente
   que pide una zona NO adyacente recibe `zona_denied` y sigue donde estaba.
4. **AOI (§4).** Rellena una zona con 200 entidades de relleno (instancia simple con
   `instance_create_depth`). Verifica: el snapshot de un cliente cabe en < 1200 bytes y solo
   contiene entidades dentro de `AOI_RADIO`; al caminar, las entidades entran y salen del
   snapshot sin trompones (interpolación de 14 §5.6).
5. **Persistencia (§5).** Implementa `personaje_serializar/guardar/cargar` con autoguardado.
   Verifica decisiva: cambia el oro del personaje, **mata el proceso servidor a la fuerza**,
   reábrelo y reconéctate — el personaje debe volver con el oro modificado y en la misma zona.
   Si vuelve al spawn inicial o con el oro de siempre, la frontera de guardado falla.
6. **Sesión (§6).** `auth_login` con token de prueba; sesión única. Verifica: dos clientes con
   la misma cuenta — el segundo recibe `auth_fail` y el primero sigue jugando.
7. **Anti-cheat mínimo (§7.3).** Implementa `servidor_validar_movimiento`. Verifica: mueve el
   personaje del cliente a una posición imposible (editor de variables en debug) — el servidor
   debe rechazar la intención y corregir la posición, no aceptarla.
8. **Criterio de aceptación del ejercicio:** los siete pasos verificados con dos procesos
   reales, con la versión del runtime anotada. Ese prototipo es la base sobre la que se
   añade contenido (chat, grupos, economía, misiones) — no al revés.

---

## Ver también

- [14 · Multijugador](./14%20-%20Multijugador.md) — el netcode entero sobre el que este
  documento se apoya (transporte, predicción, interpolación, salas, NAT).
- [04 · 04 · RPG / Action RPG](./04%20-%20RPG%20_%20Action%20RPG.md) — inventario y
  equipamiento (§5.2): el formato que `personaje_serializar()` reutiliza.
- [04 · 16 · Señales y desacoplamiento](./16%20-%20Se%C3%B1ales%20y%20desacoplamiento.md) —
  el bus de señales para desacoplar zona, AOI y guardado entre sí.
- [04 · 17 · Interoperabilidad con la web](./17%20-%20Interoperabilidad%20con%20la%20web%20%28HTML5%29.md)
  §6 — autenticación con tokens sobre HTTP: el servicio que emite los tokens de §6.
- [04 · 41 · Transiciones, carga y pausa](./41%20-%20Transiciones%2C%20carga%20y%20pausa.md) —
  la pantalla de carga del viaje entre zonas (§3.4).
- [01 · 14 · Persistencia y archivos](../01%20-%20Fundamentos/14%20-%20Persistencia%20y%20archivos.md)
  §9 — el sistema de guardado completo para el prototipo (§5.4).
- [13 · 10 · Testing y QA](../13%20-%20Dise%C3%B1o%20y%20producci%C3%B3n%20de%20videojuegos/10%20-%20Testing%20y%20QA.md)
  §14 y §14.7 — validación en servidor y rate limiting del backend; §8.6 — verificar el
  guardado matando el proceso.
- [12 · 04 · Multijugador y red](../12%20-%20Utilidades%20e%20integraciones/04%20-%20Multijugador%20y%20red.md) —
  Photon y Colyseus como backends externos (§2).

## Fuentes

- Manual oficial LTS 2026 (espejo español, verificado con `_indice/buscar.py`):
  - `room_goto` —
    [Asset_Management/Rooms/room_goto](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Asset_Management/Rooms/room_goto.md)
  - `instance_create_depth`, `instance_destroy`, `instance_exists` —
    [Asset_Management/Instances](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Asset_Management/Instances/instance_create_depth.md)
  - `point_distance` —
    [Maths_And_Numbers/Angles_And_Distance/point_distance](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Maths_And_Numbers/Angles_And_Distance/point_distance.md)
  - `ds_map_create`, `ds_map_add`, `ds_map_find_value`, `ds_map_exists`, `ds_map_delete`,
    `ds_map_destroy` —
    [Data_Structures/DS_Maps](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Data_Structures/DS_Maps/ds_map_create.md)
  - `json_encode`, `json_decode` —
    [File_Handling/Encoding_And_Hashing](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_encode.md)
  - `date_current_datetime` —
    [Maths_And_Numbers/Date_And_Time](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Maths_And_Numbers/Date_And_Time/date_current_datetime.md)
  - `network_create_server`, `network_socket_tcp`, `network_connect`, `network_send_packet`,
    `network_destroy`, `network_set_config`, `network_config_enable_reliable_udp` —
    [Networking](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Networking/network_create_server.md)
  - `buffer_create`, `buffer_seek`, `buffer_write`, `buffer_read`, `buffer_tell`,
    `buffer_delete` —
    [Buffers](../09%20-%20Manual%20oficial/manual-lts-2026-es/GameMaker_Language/GML_Reference/Buffers/buffer_create.md)
- Receta propia: **14 — Multijugador** (transporte, predicción, interpolación, salas, NAT).
- GameMaker Update Spring 2026 (Russell Kay, 30 abr 2026) — estrategia oficial de multijugador
  por extensiones (citada en 14 §1.1).

---

> **Estado de verificación de este documento.** Todos los símbolos de GML citados en el cuerpo
> (código y prosa) fueron verificados con `python3 "_indice/buscar.py" <símbolo>` contra el
> runtime LTS 2026.0.0.23 antes de escribirlos:
> `room_goto`, `instance_create_depth`, `instance_destroy`, `instance_exists`,
> `point_distance`, `array_push`, `array_delete`, `array_length`, `array_contains`,
> `variable_struct_get_names`, `variable_struct_exists`, `current_time`, `delta_time`,
> `json_encode`, `json_decode`, `date_current_datetime`, `buffer_create`, `buffer_seek`,
> `buffer_write`, `buffer_read`, `buffer_tell`, `buffer_delete`, `buffer_u8`, `buffer_s16`,
> `buffer_u16`, `buffer_u32`, `buffer_string`, `network_create_server`, `network_socket_tcp`,
> `network_connect`, `network_send_packet`, `network_destroy`, `network_set_config`,
> `network_config_enable_reliable_udp`, `network_type_connect`, `network_type_disconnect`,
> `ds_map_create`, `ds_map_add`, `ds_map_find_value`, `ds_map_exists`, `ds_map_delete`,
> `ds_map_destroy`, `string`, `real`, `floor`, `random`, `noone`, `file_exists`,
> `file_text_open_write`, `file_text_write_string`, `file_text_close`,
> `file_text_open_read`, `file_text_readln`.
> `os_is_online` se comprobó y **no existe** en el runtime: no se usa en este documento.
> `senal_emitir`/`senal_escuchar` no son símbolos del runtime: son funciones de la biblioteca
> definidas en 04 · 16.