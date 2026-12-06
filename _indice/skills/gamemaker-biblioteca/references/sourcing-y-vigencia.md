# Sourcing y vigencia: mantener la biblioteca al día

Referencia para **refrescar** la biblioteca y la skill cuando el entorno cambia: novedades del
motor, nuevos vídeos de YouTube y comprobación de que lo citado sigue siendo cierto. Complementa
[`research-first.md`](research-first.md) (que cubre repos, assets y decisiones costosas antes de
construir); esta cubre el **mantenimiento periódico y el sourcing externo**.

## Cuándo activarla

- Al retomar un proyecto o encargo después de semanas: los índices y los cursos caducan.
- Cuando YoYo publica un release, un runtime nuevo o un blog oficial.
- Cuando el usuario pega un vídeo, canal o enlace y pide incorporarlo.
- Antes de afirmar «la biblioteca está al día»: esta referencia da el procedimiento, no la afirmación.

## 1 · Novedades del motor: fuentes primarias y orden

| Fuente | URL | Qué da |
|---|---|---|
| Release notes 2026.100 (beta) | <https://releases.gamemaker.io/release-notes/2026/100.html> | Releases R1..R12 con IDE/RT y fecha por release |
| Release notes LTS 2026.1 | <https://releases.gamemaker.io/release-notes/2026/1.html> | LTS estable 2026.1.0/2026.1.1 con IDE/RT, fecha y features del estable |
| Release notes GMRT | <https://releases.gamemaker.io/release-notes/2026/GMRT_MS_22.html> | Cambios y **incompatibilidades** del runtime 3D |
| Blog oficial | <https://gamemaker.io/en/blog> | Anuncios de ciclo (p. ej. el calendario JS/TS/C# de spring 2026) |
| Milestones de bugs | <https://github.com/YoYoGames/GameMaker-Bugs> | Lista cerrada por release (enlace «Changes» de cada release) |

Reglas:

1. **Fecha y versión antes que prosa**: captura IDE/RT y fecha por release; un snapshot sin fecha
   es una afirmación sin dueño.
2. **No atribuyas features a un release** salvo que el bullet aparezca bajo su encabezado en la
   página oficial; si el orden de la página no lo permite, agrupa **por tema** y enlaza el release.
3. Las **incompatibilidades** (p. ej. GMRT vs Prefabs y vídeo) son lo que más rompe proyectos:
   siempre copian la lista completa, no un resumen.
4. Lo no verificado se marca ⚠️ y se nombra la fuente secundaria que lo sostiene.

## 2 · Sourcing de YouTube: metadatos primero, transcripción después

Para cada vídeo candidato, **antes** de escribir nada:

1. **Metadatos por oembed** (público, sin sesión):
   `curl -s "https://www.youtube.com/oembed?url=https%3A//youtu.be/<ID>&format=json"`
   da título, canal y URL canónica. Duración y fecha: del `ytInitialPlayerResponse` de la página
   (`videoDetails.lengthSeconds`, `microformat...publishDate`) o de una fuente adicional nombrada.
2. **Cruce contra lo ya documentado**: `_ENLACES-ORIGINALES.md` y `_INDICE-CURSOS-ES.md` de las
   carpetas 03 y 10. Si el vídeo ya está, no se duplica; si la biblioteca lo señala como
   «aún no documentado», esa nota se cumple y se retira.
3. **Transcripción a disco, no a contexto**:
   - Primero `yt-dlp --skip-download --write-auto-subs --sub-langs en -o <dest> <url>`; convierte
     el VTT a texto plano con un script que descarta timestamps y líneas repetidas.
   - Si responde **429** (límite de tasa del servicio de subtítulos), espera y reintenta **una vez**;
     si persiste, prueba `--extractor-args "youtube:player_client=android"`.
   - `agent-reach youtube subtitle` es alternativa, pero su canal se pausa ante RATE_LIMITED:
     no reintentes en bucle ni cambies de backend dentro de esa skill.
   - El panel «Transcripción» de la página (navegador) es el último recurso; su texto llega al
     contexto, así que resérvalo para vídeos cortos.
4. **Borra o conserva el vídeo/auxiliar** según el encargo; la transcripción queda en disco
   temporal o en el capítulo, nunca el binario en la biblioteca.

## 3 · Escritura del capítulo o la receta

- Formato de casa: cabecera con Canal/URL/Duración/Publicado/Nivel/Motor/Código GML, índice de
  contenido, secciones numeradas, **Puntos clave** y **Ejercicio propuesto**.
- La transcripción es la fuente de verdad; las opiniones del autor van atribuidas.
- Cada símbolo GML se verifica **antes** de fijarlo: una sola llamada que carga
  `_indice/simbolos.json` una vez (nunca `buscar.py` por símbolo en bucle), o `buscar.py` suelto
  para fichas puntuales. Lo que no existe en el runtime se marca ⚠️ y **no** se usa en código.
- Los ejemplos GML de vídeos largos pueden ser **reconstrucciones**: márcalo y enlaza el repo
  companion (si existe y es libre) como fuente del código exacto.
- Los índices (`_INDICE-CURSOS.md`, `_ENLACES-ORIGINALES.md`, `MAPA.json`, skill) los actualiza
  el cierre del encargo, no el autor de un capítulo suelto.

## 4 · Cadencia y evidencia

- Revisión mensual de las cuatro URLs de la tabla 1; en cada revisión, anota la fecha de
  comprobación en el snapshot del índice (la práctica de `02 - Novedades 2026`).
- Cada fuente incorporada deja rastro: URL, fecha, duración y veredicto (verificado / asumido).
- Un índice caducado que calla es peor que no tener índice: si `actualizar.py` avisa, se atiende
  antes de fiarse de cualquier ficha.

## Límites

- Esta referencia **no** autoriza a instalar motores, cambiar modelos ni publicar: el sourcing
  alimenta documentos; la distribución sigue las puertas de `CONTRIBUTING.md` y `PUBLICAR.md`.
- Los transcripts y subs son material de trabajo: no redistribuyas el binario del vídeo ni el
  manual ajeno fuera de su licencia.