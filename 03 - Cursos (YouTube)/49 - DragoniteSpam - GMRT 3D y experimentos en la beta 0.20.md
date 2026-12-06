# 49 · DragoniteSpam — GMRT 3D y experimentos en la beta 0.20

> **Serie:** vídeo suelto del canal · fuera de la playlist *Getting Started*
> **Emite:** stream en vivo en directo con el chat votando qué mirar primero
> **Cronología:** junio de 2026 — **anterior** a los capítulos 45 y 46 de esta biblioteca y a
> GMRT 0.21 (julio) y 0.22 (ver [02 · 03](../02%20-%20Novedades%202026/03%20-%20GMRT%20-%20El%20nuevo%20runtime.md)
> y [02 · 11](../02%20-%20Novedades%202026/11%20-%20Beta%202026.100%20R6-R12%20y%20GMRT%200.22.md))

| | |
|---|---|
| **Canal** | DragoniteSpam (Michael) |
| **URL** | <https://www.youtube.com/watch?v=lIIl2XLQ3F8> |
| **Duración** | 2 h 01 min 31 s |
| **Publicado** | 18 de junio de 2026 |
| **Nivel** | Avanzado–experimental (GMRT beta; supone conocer GML con soltura y 3D básico) |
| **Motor** | **GMRT 0.20 beta** (salió «el viernes anterior» al stream); contrasta con GMS2 VM y YYC |
| **Código GML** | símbolos GMRT (`gm3d_vec3`, `spawn_into`, `load_scene`, …) **⚠️ no verificados** + funciones GMS2 verificadas en el índice: `show_message()`, `array_length()`, `array_concat()`, `ds_list_create()`, `ds_list_destroy()`, `collision_point_list()`, `collision_rectangle_list()`, `place_meeting()`, `instance_destroy()`, `variable_clone()` |

> **⚠️ AVISO DE VERIFICACIÓN — leer antes que nada.** GMRT es un **runtime beta** y el índice de
> símbolos de esta biblioteca (3 486 entradas derivadas del `GmlSpec.xml` del runtime **GMS2
> 2026.0.0.23**) **NO acredita la API de GMRT**: los símbolos `gm3d_*`, los métodos de vector,
> `spawn_into`, `load_scene` y compañía se citan aquí **tal y como los pronuncia el autor en el
> stream**, marcados con ⚠️ en cada mención. No son funciones verificado-en-índice; pueden haber
> cambiado de nombre o de firma desde 0.20. La arquitectura de GMRT y su estado **actual** (0.22,
> con sus incompatibilidades con GMS2: prefabs, vídeo, SVG, `flexpanel_node_get_measure()`,
> `vertex_buffer_exists()`, `vertex_format_exists()`, `application_surface_is_draw_enabled()`)
> están en [02 · 03](../02%20-%20Novedades%202026/03%20-%20GMRT%20-%20El%20nuevo%20runtime.md) y
> [02 · 11](../02%20-%20Novedades%202026/11%20-%20Beta%202026.100%20R6-R12%20y%20GMRT%200.22.md);
> este capítulo **no los duplica**: documenta lo que el vídeo mostraba en junio de 2026.

Stream en el que el autor —«me gusta los magos, los dragones y hacer juegos»— se sienta por
primera vez con **GMRT 0.20 beta**, publicada «hacía una semana o así», antes de la cual solo
había comprobado que «los proyectos de GameMaker actuales no implosionan al ejecutarlos». La
pregunta del chat era la de siempre: **¿qué opina de las nuevas funciones 3D?** Su respuesta
sincera: «no lo sé, me marché el fin de semana y solo empecé a mirarlo hace un día». Lo que
sigue es el examen en directo: tipos vectoriales, escenas, carga de modelos, animaciones,
instanciación por GPU, benchmarks y una tanda de bugs reportados en vivo.

## Índice de contenido

1. El contexto: sin documentación, solo un proyecto de ejemplo en GitHub
2. El repaso de nombres: un prefijo más largo que el tipo
3. Los vectores y el `.add` que modifica el original
4. Escenas, grafo y `spawn_into`: la API 3D de GMRT 0.20
5. Cargar modelos: GLB sí, FBX no
6. 5 000 bates: instanciación por GPU y el eje Y hacia arriba
7. Animaciones: `find_animation_component()` y el dragón que no camina
8. El bosque de 20 000 árboles y los zorros animados
9. Qué NO podía GMRT 0.20 en junio de 2026
10. Las nuevas funciones de colisión que devuelven matrices (y el disgusto del autor)
11. Benchmarks: qué tan rápido es GMRT de verdad
12. GMRTVM contra GMRT native
13. Bugs reportados en directo
14. Cierre: la opinión del autor

---

## 1. El contexto: sin documentación, solo un proyecto de ejemplo en GitHub

El autor busca documentación de GMRT 0.20 y **no encuentra ninguna página**: ni wiki de GitHub,
nada. Solo hay un **proyecto de ejemplo en el repositorio oficial**, y dentro del propio
proyecto hay documentación en markdown (cosas de *animation players*, código de cámara,
**dual quaternions**, `gm3d_euler` ⚠️). Le molesta: «esperaba una wiki de GitHub porque al
menos podrías hacer Ctrl+F»; con el markdown largo y el visor lateral sin búsqueda, «simplemente
no voy a molestarme en leerlo entero». Su lectura de esa documentación: «no esperamos que hagas
nada con C#, pero si quieres, supongo que puedes».

> **Dato de época:** en junio de 2026 esto era todo lo que había. GMRT 0.20 se instala desde el
> **Package Manager** (el propio autor lo recuerda al cierre), y el autor advierte de que para el
> *target* de Android «puede que tengas que refrescar la licencia».

El stream es en vivo: el título de la retransmisión sale mal (copia de settings viejos, «gran
trabajo, YouTube»), el chat vota entre **instanciación por GPU** o **animaciones** (ganan
instanciado), y hay unos 23 espectadores simultáneos.

---

## 2. El repaso de nombres: un prefijo más largo que el tipo

Lo primero que abre es el proyecto de ejemplo y lo primero que opina son **los nombres**:

- `gm3d_` como prefijo «**es demasiado largo** para algo que voy a usar mucho». Para una librería
  de matemáticas, «`matrix4` es lo máximo que debería durar un nombre; `vector3`, `vector4`…
  no quiero un prefijo largo en cada constructor».
- Y el remate: en los tipos vectoriales, **el prefijo es más largo que el tipo**: `gm3d_vec3` ⚠️.
  «YoYo Games, en serio, si estás escuchando esto: el nombre del prefijo es más largo que el
  nombre del tipo de datos. No lo hagáis. Es realmente inelegante. **No os pongáis como
  Java: los desarrolladores de Java cobran por carácter.**»
- Un enum del modo de renderizado de cámara con prefijo `GM_3D_ENUM_…` ⚠️ (nombre reconstruido
  del transcript, no verificado): «esto no podría haberse hecho más largo». Y pregunta si GMRT
  no iba a soportar **espacios de nombres reales**.
- Sobre **camelCase** frente al snake_case de GameMaker: «en realidad no me importa, mientras
  sea consistente». GameMaker anterior es mayormente snake_case con «algunas excepciones raras»;
  GMRT parece mayormente camelCase. «Puedo vivir con eso. Mi favorito es PascalCase, pero no es
  una colina en la que vaya a morir.»

> **Opinión del autor, atribuida a él:** espera que cambien los prefijos, pero «sinceramente no
> tengo buena espina de que YoYo Games cambie esto: cuando publican cosas en beta y dicen que
> aceptan feedback, recogen todo el feedback y no hacen nada con él». Y admite que echará de
> menos la unicidad del GameMaker actual: «lo que me gusta del 3D de GameMaker es que las cosas
> **son simples y no te hacen todo el trabajo**. Lo que me enfada de Unity es que intenta hacer
> todo lo que yo no quiero y luego tengo que encontrar la forma de que Unity no lo haga».
> También confiesa: «podría quedarme en GMS2 para siempre; el problema es que **quiero** las
> nuevas funcionalidades de shaders y la instanciación por GPU integrada en el motor; solo no
> quiero todo el sistema de escena que en su mayor parte no me importa».

Sobre el código fuente de esos sistemas: aún **no está disponible**; han hablado de publicarlo
como **módulos de GMRT**, pero «no creo que hayan llegado ahí». Su esperanza: «si el código fuente se
hace disponible, se podrán arrancar las partes que quieras y quitar las que no». Y un temor: «me
preocupa un poco un futuro donde el **renderizado en modo inmediato** quede marginado; si
hicieran eso, habría muchas discrepancias».

---

## 3. Los vectores y el `.add` que modifica el original

El autor hace «ciencia» en directo con los tipos vectoriales ⚠️ (`gm3d_vec2`, `gm3d_vec3`,
`gm3d_vec4`): contenido «bastante ordinario» — valor absoluto, suma, rotación sobre un eje,
distancias, métodos `set_` por componente, `set_from_matrix_column` «algo avanzado». Y una
pregunta que se hace en cuanto los usa: ¿`a.add(b)` **devuelve un vector nuevo o modifica el
original**?

```gml
// Prueba del método add de los vectores GMRT (símbolos ⚠️ no verificados en el índice)
var _a = new gm3d_vec3(10, 20, 30);
var _b = new gm3d_vec3(5, 5, 5);
var _c = _a.add(_b);          // ⚠️ gm3d_vec3.add()
show_message(_c);             // ⚠️ stringificar el struct «no hacía nada» en GMRT 0.20
```

Su observación en el runtime: «parece que **ha modificado los structs originales**». Y añade:
«prefiero que el comportamiento por defecto de `add` sea **devolver un struct nuevo**, no
modificar el existente en línea. Eso va a causar muchos bugs en gente acostumbrada a lo
contrario en prácticamente cualquier otra librería de matemáticas, y serán bugs difíciles de
rastrear: de repente un valor deja de ser el que creías que era». Acepta como opción un
**parámetro opcional de salida** que rellene el struct en vez de crear uno, «pero la mayoría de
las veces, cuando haces `add` en otro lenguaje, se construye uno nuevo».

> **Broma del autor:** «GameMaker, lo siento, vas **zero for two** en tu implementación de
> `vec3` hasta ahora». Y la súplica: «por favor, decidme que esto no se va a convertir en una
> discusión de varios años con YoYo Games sobre cómo hacer esto».

Retoma el tema más adelante (sección 10) al comparar con las colisiones: `dot add` «**no es un
método puro en el sentido matemático**: modifica el original». Y describe el envoltorio que él
prefiere: `a.add(b, a)` para el comportamiento actual, y `a.add(b)` devolviendo un `c` nuevo si
pasas un vector de salida opcional. «He hablado del prefijo `gm3d_` con un amigo y ambos
estamos de acuerdo en que es algo tonto. O sea, no soy solo yo.»

Matices menores que menciona: las funciones nuevas **aún no tienen coloreado sintáctico** en
Feather («deberían funcionar igual»), y se le queda una línea roja al arrastrar texto fuera de
la parte inferior del editor («eso me suena a otro bug»).

---

## 4. Escenas, grafo y `spawn_into`: la API 3D de GMRT 0.20

Trazando cómo se dibuja un modelo en el proyecto de ejemplo, el autor recorre la cadena ⚠️:

```gml
// Cadena de la API de escena de GMRT 0.20 (símbolos ⚠️ no verificados en el índice)
var _escena = gm3d_scene.create_empty();            // ⚠️ escena vacía
var _modelo = load_scene("baseball.glb");           // ⚠️ carga GLB/glTF
var _raiz = _modelo.spawn_into(_escena, obj_x, undefined);  // ⚠️ inserta en el grafo y devuelve la raíz
_raiz.set_local_position(px, py, pz);               // ⚠️ posición local
_raiz.set_local_scale(sx, sy, sz);                  // ⚠️ escala local
_raiz.set_local_rotation(rx, ry, rz);               // ⚠️ rotación local
renderer.render();                                  // ⚠️ render del todo
```

Según la documentación del propio proyecto ⚠️: `spawn_into()` tiene **escena destino**, **tipo
de objeto**, **nodo padre** (para la jerarquía), y **devuelve la raíz de la jerarquía
insertada** «para que puedas encadenarlos». Luego se pone posición, escala y rotación, y al
dibujar se llama a `renderer.render()` ⚠️.

> **Opinión del autor:** «no puedo quejarme demasiado porque no se me ocurren bastantes formas
> de simplificar esto, pero **carece de la simplicidad del 3D actual de GameMaker**». Con
> instanciación de vértices a mano (algo como el proyecto de Patrick Crave ⚠️, nombre citado de
> memoria) es «un proceso de cinco pasos»; y justo eso es lo que le gusta del 3D de GMS2: «las
> cosas normalmente no están así de convolutas». Pregunta en el chat si GMRT se mueve hacia un
> lenguaje más orientado a objetos — «se están moviendo hacia camelCase en general» — y repite
> su postura: le da igual mientras no haya casos mixtos, «eso solo me enfurece».

---

## 5. Cargar modelos: GLB sí, FBX no

Experimento: coger un modelo de su colección de pruebas (un cofre del tesoro de Xenoblade en
FBX) y ver si `load_scene()` ⚠️ lo traga tal cual. **No**: el build falla con «cannot access
property of undefined», y al rastrearlo descubre que `load_scene` termina llamando a
`load_gltf()` ⚠️ — o sea, **solo GLB/glTF**, no FBX, y no ve ninguna `load_obj` ⚠️.

> **Aclaración del autor** (para quien no lo sabe): «la diferencia entre GLB y glTF es que son
> básicamente el mismo formato, pero **GLB es binario y glTF es texto**».

Sus convertidores fallan por despiste (guarda el fichero en la carpeta equivocada, «no estaba
mirando lo que hacía»), y acaba buscando un GLB suelto en internet («busco arte 3D de un pájaro…
ah, es un `.blend`, no quiero trabajo extra, solo quiero un GLB»). En su carpeta de modelos de
prueba solo hay **un GLB**: un `baseball.glb` (béisbol) que descarga de una búsqueda de arte.
«Tiempo de hacer un juego de béisbol, Steven: no tienes idea de cuánto me habría apetecido,
pero me obligo a pensar solo en cinco platos malabareando a la vez.»

El GLB carga sin queja. Lo que **no** carga es su propio modelo — «no sé qué problema tiene
este fichero» — y el debug por breakpoint «no llega a disparar el breakpoint»: «¿el depurador
funciona ya en GMRT?» Queda sin resolver.

---

## 6. 5 000 bates: instanciación por GPU y el eje Y hacia arriba

Con el GLB que funciona, el autor monta el experimento estrella del stream: **instanciar 5 000
bates**. El proyecto de ejemplo ya instanciaba **2 000 zorros animados y árboles** con una
mezcla ponderada (dos.normal por uno.pino ⚠️, según su lectura del código). Su reconstrucción:

```gml
// Instanciación de bates (símbolos GMRT ⚠️ no verificados en el índice)
var _bate = load_scene("baseball.glb");   // ⚠️
if (_bate != undefined)                  // si la carga devuelve undefined, lo demás revienta
{
    // ⚠️ En GMRT 0.20 el eje de «arriba» es la Y (Y-up); el autor lo nota y lo acepta:
    //    usar Z como up obligaría a rodearlo y perder funciones por defecto de la librería.
    var _raiz = _bate.spawn_into(_escena, obj_bates, undefined);   // ⚠️
    _raiz.set_local_position(_x, 0, _z);                           // ⚠️
    _raiz.set_local_scale(20, 20, 20);                             // ⚠️ ×20: los bates eran diminutos
}
```

Detalles que comenta:

- **Y-up**: «estamos usando Y como vector hacia arriba. Es otra cosa que no me importa demasiado,
  pero va a costar acostumbrarse». Feather le ayuda a localizar `spawn_into` («esto sí es
  Feather siendo útil»: te dice que un símbolo está definido donde no esperabas).
- `set_local_scale` ×20: sin eso, los bates son «comparativamente diminutos» y «parece muy
  tonto tener un objeto de resolución extremadamente alta» a ese tamaño. Con la escala, «ahora
  el bate tiene el tamaño de los zorros: no puedes metértelo en la boca y largar corriendo como
  hacen los cánidos».
- Rotación: menciona `set_local_rotation` ⚠️, `normalize_safe()` ⚠️ («normaliza usando el valor
  actual; si la magnitud está muy cerca de cero pero no exactamente cero, no intenta
  normalizar para no obtener un valor raro») y algo tipo `from_axis_angle` ⚠️ con el vector up.
  Sobre el debate Y-up vs Z-up: «es gracioso, pero no es EL debate más importante de los
  gráficos por ordenador».
- Controles del proyecto de ejemplo ⚠️: **clic derecho** para orbitar la cámara, **WASD** para
  mover, **E/Q** para subir y bajar, **shift** para mover rápido, **P** activa **pantalla
  dividida** (para enseñar distintas características de cámara).
- Al cerrar, errores tipo «buffer used and submitted while destroyed» y «unhandled SDL
  exceptions»: «supongo que el juego aún intentaba renderizar mientras se cerraba».

> «No estoy por reescribir *Wizard Axe* para usar instanciación por GPU, pero es bueno saberlo
> para futuras referencias.»

---

## 7. Animaciones: `find_animation_component()` ⚠️ y el dragón que no camina

Cómo funcionan las animaciones según su lectura del código ⚠️: se busca un **animation
component** — en el nodo raíz o **recursivamente en los hijos** —, se obtiene el **índice** de la
animación por su **nombre** (`idle`, `walk`…) y se le dice que **reproduzca** ese índice.
«Eso en realidad no es complicado. Esto me gusta.»

El experimento: sustituir el modelo por su **wyvern** (dragón, `wyvern.glb` ⚠️) y reproducir la
animación `walk`. **No camina.** Prueba a hardcodear el índice a 0: «nope». «No sé qué hacer
con esto.» Lo reportará como bug (sección 13). Además el dragón «no es del tamaño que yo pensaba»
y lo escala ×5 en todos los ejes con `set_local_scale` ⚠️.

> **Apartado del autor** (no es GMRT, pero lo cuenta): su **BB mod** — modelos humanoides de la
> colección Synty ⚠️ con animaciones de béisbol pegadas encima — y sus pruebas quitando todo el
> PBR «para ver cuánto aceleramiento conseguía». En GMRT los modelos salen con fallos graciosos:
> «el tipo parece un **marioneta** a la que levantan», otro «parece **Pinocho**», otro «al que
> han colgado de una caña de pescar por la nariz y lo balancean». «Probablemente lo más gracioso
> que me ha pasado en todo el día.» Y la UI de debug «aplastada hacia un lado: intencional,
> no lo van a arreglar, definitivamente».

---

## 8. El bosque de 20 000 árboles y los zorros animados

La demo de instanciación por GPU del proyecto de ejemplo: **20 000 árboles y 2 000 zorros**
animados — «los zorros están animados. Esto es adorable». Rendimiento que observa en su
**GTX 1070** (su PC principal «sigue con problemas»; descarta enchufar su otra GPU «porque no
tengo ganas de lidiar con eso ahora»):

- De lejos, **~44 FPS**.
- Al mirar al cielo, **los FPS suben**: «rasteriza menos triángulos y eso».

Sobre los shaders del proyecto ⚠️: vértice y fragmento, «básicamente el shader de GameMaker de
toda la vida **con el preámbulo pegado dentro del shader**»; no ve compute shaders. Su
sospecha: «las luces D3D definidas siguen aquí con otra capa de pintura»: en GMS2 se
renombraron de *D3D defined light* a *GPU light* cuando el resto de D3D se deprecó, «y esto
parece decir que la mayor parte de este código sigue aquí». Lo nuevo que ve: datos **por
instancia** (per-instance) para la geometría instanciada, y cálculos de *normal maps*.

> **Chiste del stream** (atribuido al chat/autor): sobre el visor VR que el chat le «dejó» la
> Navidad pasada: «definitivamente he pensado en enchufarlo. Debería ir bien en una 1070,
> honestamente».

---

## 9. Qué NO podía GMRT 0.20 en junio de 2026

El autor prueba sus proyectos viejos contra GMRT 0.20 (probó «cinco o seis», tiene muchos más).
Resultado por proyecto, **tal como lo reportó entonces**:

| Proyecto | Estado en GMRT 0.20 (junio 2026) |
|---|---|
| *Wizard X* (Wizard Duck) | **No funciona**: «aparentemente por los *shader includes*, que no se llevan bien con ningún compilador nuevo» |
| Cosas de nicho | «`draw_sprite_tile`… y cosas así no funcionan correctamente» (nombre citado de memoria del transcript ⚠️) |
| Room layers | «Intercambiar capas lo rompe todo» |
| Profundidad | «`depth = -y` rompió mi juego; normalmente funciona» |
| Su sistema de colisión 3D | «ciertas cosas provocaban un cierre duro al escritorio sin saber por qué» |
| Proyecto con DLL (sprite atlas, funciones D3D11 extendidas) | **Funciona sin problemas** — «no sé si con punteros raros vía extensión YY seguiría funcionando» |
| Empaquetado de sprites en GML vs DLL | **Resultados idénticos**, sin problemas yendo de uno a otro |
| Proyecto SSAO | Funciona (frame rate «dejando algo que desear», pero no sabe si es GMRT o su GPU vieja con sample count alto); un shader de agua roto **no compila** |
| Fuentes SDF | «pensé que las fuentes SDF estaban arregladas, pero quizá no, al menos en algunos casos»: error «could not set spread value» al renderizar SDF |
| *Bombardier* (tower defense hecho en 2.3.3, «solo structs») | **Roto**: «ID no está definido» al cargar la escena (save/load async); «voy a decir que esto no funciona y no voy a lidiar con ello ahora» |
| Escena de iluminación con **deferred renderer** | Funciona en el runtime actual; en GMRT **pantalla negra** («mejor que crashear») → bug reportado en directo |

> **Dato histórico del autor sobre *Bombardier*:** se llama mal (le faltaba una R desde hace un
> año; «le echaré la culpa a mi acento»), y fue «lo primero que hice cuando salió 2.3 oficial:
> intentar un juego entero usando **nada más que structs**». «Funcionó, pero no era algo que
> digamos que valiera la pena» — y encima usaba los structs **originales** de 2.3, no la versión
> actual con tipos.

Sobre las **promesas grandes de GM3** ⚠️ que ve en los foros: «cualquier plazo que te dé
YoYo Games, **dóblalo**; tripíalo si es especialmente ambicioso. Es la naturaleza de las
cosas, ha sido así desde siempre». Y recuerda que YoYo es «una empresa de unas 50 personas,
mitad QA, mitad manos en el código»: «las empresas más grandes con esos temas ni los terminan
a tiempo». Cuando preguntan «¿van a añadir X?», responden «bueno, no estamos diciendo que NO
vamos a añadir X» — y «algunas peticiones han estado realmente fuera de lugar».

También desmonta la idea de un **editor 3D**: «hay una lista entero de cosas que quiero que
GameMaker arregle **antes** de perder tiempo en un editor 3D: GMRT estable, el nuevo editor de
código estable, Feather estable, **sequences parchadas después de 6 años**, UI layers
production-ready… Lo que duele es que sequences **estuvo tan cerca de ser bueno hace 6 años** y
llevan casi todo ese tiempo sin arreglarlo. Yo sería feliz con poder **colocar objetos en el
espacio 3D del room editor** sin cacharrería: la distancia desde eso hasta un editor 3D de
verdad (Unity, Godot) es muchísimo mayor que la distancia desde donde estamos hasta eso». Y
avisos de historial: «si GameMaker intenta algo así, el 'todo el mundo lo odia' (como Hammer)
siempre es un riesgo, porque tienen el habito de no hacer las cosas de forma user-friendly» —
«de ahí mi aluvión de quejas del principio sobre por qué prefijáis los tipos con un prefijo más largo que
el tipo».

> **Herramientas 3D del autor** (aparte): usaba *Model Creator for GameMaker* hasta descubrir
> **Blockbench**, «del que ahora estoy obsesionado en todos los sentidos de la palabra»;
> Model Creator seguiría para «un bloque, un cuadrado o una esfera», «sobre todo porque tiene
> algunos problemas en Windows moderno».

> **Aparte del propio GMRT:** para que su proyecto funcionara, el autor actualiza en directo su
> librería **Input** — el proyecto usaba la versión 6, «bastante vieja» — a una más reciente
> (menciona la 8 y descarta la 10 «porque tiene cambios mayores de los que no quiero
> preocuparme ahora»), redefine todos los *verbs* y sustituye `input_cursor_previous_x` ⚠️ por
> `input_cursor_dx`/`input_cursor_dy` ⚠️ (ninguna de las tres aparece en el índice de símbolos).
> De paso se queja de Feather: «no sé por qué Feather pensó que era un asset de script» y «no
> deberías tener que abrir un fichero para que Feather entienda los símbolos de dentro». Tras la
> actualización: «todo funciona como estaba previsto».

---

## 10. Las nuevas funciones de colisión que devuelven matrices (y el disgusto del autor)

El chat le cuenta que las funciones de colisión **ya tienen versiones que devuelven matrices**:
`collision_circle_array`, `collision_list_array`, `collision_line_array`,
`collision_ellipse_array`, `instance_place_array`, `instance_position_array` ⚠️ **— ninguna de
ellas aparece en el índice de símbolos de esta biblioteca** (runtime 2026.0.0.23): son añadidos
posteriores al runtime que indexa, así que **ni firma ni comportamiento están verificados aquí**.
Las versiones *list* clásicas sí están verificadas: `collision_point_list(x, y, obj, prec,
notme, list, ordered)` y `collision_rectangle_list(x1, y1, x2, y2, obj, prec, notme, list,
ordered)`.

Prueba un proyecto de test con esas funciones: un jugador magenta que salta arriba y abajo
(«no sé por qué lo haces»), comprobaciones con `place_meeting()` (verificada en el índice)
y los arrays de colisión alrededor del cursor. Observa que detecta «tres objetos; yo cuento dos, puede que haya pájaros
dentro de otros, y también el tile map».

Su veredicto de diseño, sin anestesia:

> «**Yo quería que devolviera una matriz nueva.** Está bien, es mejor que usar una lista y
> acordarte de destruirla al final… pero esto no resuelve mi problema con las funciones de
> colisión tipo list. Es **la función exacta pero con una matriz**. Devuelve el **número de
> impactos**, y tienes que crear la matriz tú y pasársela por referencia: un estilo **C de
> 1970**. No quiero crear una matriz y pasarla por referencia a la vieja manera.»

Matiza lo bueno: «al menos puedes crear tu matriz y no tener que `ds_list_destroy()` al final».
Y el caso donde sí compensa: «si tienes montones de agentes NPC haciendo colisiones y no
quieres que cada uno cree y destruya una montón de arrays de tamaño 1 **cada fotograma**». Su
propuesta (la misma que hizo con los vectores): «podríais pasar una **matriz opcional** como
último argumento — como hacen muchas funciones de matrices — y usarla si el usuario ya tiene
una, o crear una nueva si no se proporciona». «Aun así es mejor que una lista, pero es un 10 %
mejor que una lista, no un 100 % mejor.» Anuncia que «voy a molestar a la gente con esto y ver
qué opinión hay». En la prueba en vivo, la llamada «crasheó» porque al no haber impactos
devuelve cero y «`array_length(0)` no va a funcionar» ⚠️ (comportamiento observado por él, no
verificado).

---

## 11. Benchmarks: qué tan rápido es GMRT de verdad

Su *benchmark suite* (ya había ejecutado cinco o seis proyectos antes del stream): «básicamente
no hay cambios desde la última vez»: **todo cae a mitad de camino entre GMS2 VM y GMS2 YYC**.

Test específico que monta en directo para el chat: **allocación, suma y dot product de vectores**
comparando tres caminos ⚠️/verificado-mezcla:

```gml
// Los tres caminos del test de vectores (gm3d_* ⚠️ no verificado en el índice)
var _c1 = _a.add(_b);        // add directo: modifica el original (sección 3)
var _c2 = _a.clone().add(_b); // clone + add: asignación nueva de verdad
var _d  = _a.dot(_b);        // dot product
```

Resultados observados (GMRT 0.20, su GTX 1070):

- **Asignación y suma GM3D**: «más lento que usar una matriz (array), pero **más rápido que un
  struct en GML normal**, lo cual es interesante». Y frente a su histórico «matriz vs struct»:
  «prácticamente lo mismo», y «si memoria me asiste, también era prácticamente lo mismo en GMRT».
- **Dot product**: «también a mitad de camino». «**Esperaba la versión GM3D más rápido** porque
  es código precompilado que no pasa por las capas de abstracción del GML normal; en GMRT el GML
  normal tiene menos overhead que en el runtime actual, pero aún tiene algo.»
- Un crash duro en un test («¿qué de esto no te gustó?») que se resuelve solo: había escrito
  `clone` **sin paréntesis** — «estaba haciendo `puntero.add`… probablemente un segfault o lo
  que equivalga dentro de este runtime». «Crisis evitada. No fue muy revelador, pero bien para
  confirmar estas cosas.»
- Su conclusión general: «la versión GM3D cae aproximadamente **entre matrices y structs**».
  Y sobre *Wizard X* en GMRT: si las funciones de colisión con arrays funcionan bien, «puede que
  sea motivación suficiente para cambiar *Wizard X* a GMRT en bloque»; «no sé si de verdad lo
  haré, es mucha prueba extra, pero uso `instance_place_list` un montón y me encantaría no
  volver a usar arrays para eso».

**Pathfinding** (su A* genérico, no MP grid): ruta larga tipo «Boston a Seattle» en **~0,268 ms**
(«un cuarto de milisegundo, honestamente bastante bueno»), otra ruta ~0,187 ms, y **GMRT y GMS2
VM dan prácticamente el mismo tiempo**; **YYC sigue siendo claramente el más rápido**. Aparte:
un proyecto de test con `surface_get_pixel` en bucles de 384 — «¿por qué? No lo sé» — que el
autor comenta de pasada; **ojo**: `surface_get_pixel` **no aparece ni en el índice de símbolos
ni en el espejo del manual LTS 2026** de esta biblioteca (comprobado con `buscar.py`), así que
no se documenta como símbolo vigente.

---

## 12. GMRTVM contra GMRT native

Pregunta del chat: «¿cuál es la diferencia entre GMRT y GMRTVM?». Respuesta del autor:

> «GMRTVM y GMRT native son **básicamente lo mismo**, a diferencia de GMS2 VM y GMS2 YYC, que
> toman caminos de compilación completamente distintos. La diferencia principal es que **GMRTVM
> viene con algunos módulos precompilados** para ejecutarse más rápido, mientras **GMRT native
> compila todo desde cero**, lo que puede permitir optimizaciones adicionales: si detecta mucho
> código que nunca usas o ciertas cosas que haces. Obviamente tardará más, pero tu juego puede
> acabar ejecutándose un poco más rápido. **Sospecho que casi todo el mundo probará en GMRTVM y
> publicará en native**, porque no debería haber diferencias funcionales entre los dos.»

---

## 13. Bugs reportados en directo

El autor hace su tanda de reportes en vivo («vamos a reportar bugs en directo, cosas muy
emocionantes»): crea el **paquete de bug report** desde GameMaker, enlaza el repositorio
(público en GitHub) y reporta:

1. **Pantalla negra** al correr la escena de iluminación diferida en GMRT — «eso suena a algo
   que debería simplemente reportar y decirle a YoYo Games que lo arregle». Su hipótesis:
   «sospecho que es porque el deferred renderer tiene que preparar montones de texturas y
   samplers».
2. **La animación `walk` del dragón** que no se reproduce (sección 7): «esta es la animación de
   walk del dragón y por alguna razón no funcionó del todo».

Aparte, comenta otros reportes del foro que le llegan: uno sobre **constructores usando
`variable_length` incorrectamente** («oía que algo raro pasaba con `length` siendo palabra
reservada o algo»), y su teoría sobre los reportes escritos con chatbots: «mi cerebro se
ilumina inmediatamente cuando veo guiones largos (em dashes) en un bug report… es una seña de
los chatbots de grandes lenguajes. Aunque a veces no puedo decir si alguien pidió a ChatGPT que
escribiera el report o si lo escribió en otro idioma y lo tradujo». En el suyo: «esto parece
claramente el trabajo de un chatbot que les escribió el bug report».

También menciona que desde que reportó «media docena de issues» hacía un par de días, «no he visto
otros realmente exóticos en 0.20», aunque ha visto «algunas quejas de instalación» de distintas
personas. Y sobre la respuesta de YoYo a un reporte ajeno («no pueden ver el editor de
código»): «¿qué reacciones hay aquí?… me parece suficientemente festivo».

---

## 14. Cierre: la opinión del autor

Resumen de su posición, textual en lo esencial:

- «**GMRT es más estable que 0.19, y mucho.** He pasado la mayor parte de la última hora mirando
  las funcionalidades 3D. Tengo quejas —bueno, 'quejas' es un poco fuerte— pero tengo opiniones
  sobre cómo está montado.»
- «Lo que he mirado (matemáticas, vectores, carga de escena) es **oficialmente beta**. Hay cosas
  que espero que cambien antes de que lleguen a estable; si de verdad lo harán, no lo sé.»
- «Aparte mis quejas de antes: **espero que os divirtáis con el futuro GameMaker, porque va a
  ser interesante, si no hay otra cosa.**»

Y lo práctico: **GMRT beta 0.20 «está disponible en el Package Manager»** («target: GMRT»; para
el export Android «puede que tengas que refrescar la licencia»), el juego del autor
**Wizard Duck: The Lost Hat** tiene demo y página de Steam enlazada abajo, y el cierre típico del canal:
«suscribíos, haced las cosas de YouTube».

> **Lectura crítica para 2026-12:** este vídeo documenta GMRT **0.20 de junio de 2026**. GMRT ha
> avanzado desde entonces (0.21 en julio, 0.22 con física Jolt y shadowmapping —ver
> [02 · 03](../02%20-%20Novedades%202026/03%20-%20GMRT%20-%20El%20nuevo%20runtime.md) y
> [02 · 11](../02%20-%20Novedades%202026/11%20-%20Beta%202026.100%20R6-R12%20y%20GMRT%200.22.md)),
> así que los «no funciona» de la sección 9 y los nombres ⚠️ de este capítulo son **fotografía de
> una beta concreta**, no estado actual. Lo que sí envejeció bien: la instanciación por GPU
> funciona, los benchmarks «a mitad de camino» y la advertencia de que GMRT es el futuro.

---

## Puntos clave

1. **GMRT 0.20 (junio 2026) era beta**: sin documentación pública aparte del proyecto de
   ejemplo en GitHub; se instala desde el **Package Manager**.
2. El autor critica los **nombres**: prefijo `gm3d_` «demasiado largo», y en los vectores el
   prefijo **es más largo que el tipo** (`gm3d_vec3` ⚠️). CamelCase le da igual mientras sea
   consistente.
3. **`.add()` de los vectores GMRT modifica el original** en vez de devolver uno nuevo ⚠️:
   «zero for two»; pide método puro por defecto + parámetro opcional de salida.
4. La API de escena ⚠️ (`gm3d_scene.create_empty()`, `spawn_into()`, `set_local_position/scale/
   rotation`, `renderer.render()`) es «un proceso de cinco pasos» que «carece de la simplicidad
   del 3D actual de GameMaker».
5. **Solo GLB/glTF**: FBX falla (`load_scene` ⚠️ llama a `load_gltf` ⚠️). GLB = binario,
   glTF = texto.
6. **Instanciación por GPU funciona**: 20 000 árboles + 2 000 zorros animados, ~44 FPS de lejos
   en una GTX 1070, y los FPS suben al mirar al cielo (menos triángulos rasterizados).
7. **Y-up** en GMRT 0.20 ⚠️; usar Z-up obligaría a rodearlo y perder funciones por defecto.
8. Animaciones ⚠️: buscar el *animation component* (raíz o recursivamente), índice por nombre,
   `play`. La animación `walk` del dragón **no se reproducía** (bug reportado en directo).
9. GMRT 0.20 **rota** proyectos viejos: shader includes (Wizard X), room layers, `depth = -y`,
   deferred renderer (pantalla negra), SDF parciales. **Las DLL/extensiones sí funcionan** y el
   empaquetado GML vs DLL da resultados idénticos.
10. Las colisiones con arrays (`collision_*_array`, `instance_*_array`) **no están en el índice
    LTS 2026.0** (añadidos después del runtime 2026.0.0.23) y el diseño no le convence:
    «devuelven el número de impactos y te obligan a pasar la matriz por referencia, estilo C de
    1970»; propone argumento opcional de matriz.
11. **Rendimiento**: todo GMRT cae **entre GMS2 VM y GMS2 YYC**; los vectores GM3D ⚠️ quedan
    entre arrays y structs; el pathfinding A* da ~0,268 ms igual en GMRT y GMS2 VM; YYC sigue
    ganando.
12. **GMRTVM** (módulos precompilados, para probar) vs **GMRT native** (compila desde cero, para
    publicar): sin diferencias funcionales esperadas.
13. Regla del autor para las promesas de YoYo: «**dobra el plazo; tripíalo si es ambicioso**».

---

## Ejercicio propuesto

> **Objetivo:** reproducir los experimentos del vídeo en una beta GMRT **actual** (comprobando
> qué sigue en pie desde 0.20) y contrastar el rendimiento con las funciones GMS2 verificadas.

**Parte A — Preparación (GMS2, verificable)**

1. Lee [02 · 03](../02%20-%20Novedades%202026/03%20-%20GMRT%20-%20El%20nuevo%20runtime.md) y
   [02 · 11](../02%20-%20Novedades%202026/11%20-%20Beta%202026.100%20R6-R12%20y%20GMRT%200.22.md)
   y anota las incompatibilidades de GMRT 0.22 con GMS2 antes de instalar nada.
2. Instala GMRT desde el Package Manager (versión **actual**, no 0.20) y abre un proyecto
   vacío. Si tu proyecto usa prefabs, vídeo o SVG, **no** lo abras en GMRT todavía.

**Parte B — Vectores (contrastar la queja de la sección 3)**

3. Crea dos vectores GMRT y llama al método de suma ⚠️; comprueba con dos lecturas si el
   **original cambió** (la queja del autor). Anota el nombre **real** de la clase en la beta
   actual y si el comportamiento sigue siendo el de 0.20.
4. Escribe el envoltorio que el autor propone: una función `_vector_suma(a, b)` que devuelva un
   vector **nuevo**, y comprueba que `a` y `b` quedan intactos (identificadores ASCII
   snake_case, locales con `_`, comentarios en español).

**Parte C — Escenas e instanciación (secciones 5–6)**

5. Consigue un **GLB** (no FBX) y carga escena ⚠️; instancia decenas de copias con posiciones
   distribuidas y comprueba que el eje «arriba» sigue siendo Y.
6. Sube el contador poco a poco (100 → 1 000 → 10 000) y anota FPS con `show_message()` cada
   60 fotogramas; compara con mirar al cielo (menos triángulos).

**Parte D — Benchmarks (sección 11)**

7. Monta un test de tres caminos con `array_length()` y `array_concat()` (verificadas en el
   índice) frente a los vectores GMRT ⚠️: asignación, suma y dot. ¿Siguen cayendo entre arrays
   y structs?
8. Ejecuta el mismo test en **GMS2 VM**, **GMS2 YYC** y GMRT (VM y native si tu beta los
   distingue) y anota los tres tiempos. ¿Se mantiene «mitad de camino»?

**Parte E — Para pensar**

9. Lista las quejas de la sección 9 y marca cuáles **siguen** rotas en la beta actual y cuáles
   se arreglaron entre 0.20 y hoy (consulta las notas de 0.21/0.22 en 02 · 11).
10. Pregúntate: ¿tu próximo proyecto necesitaría GMRT (shaders nuevos, instanciación GPU) o
    puedes quedarte en GMS2 hasta que las incompatibilidades de 0.22 se resuelvan? Esa es
    exactamente la balanza que el autor sopesa en el stream.