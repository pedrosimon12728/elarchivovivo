# Nota del día — 03.12.2026
## Cómo publicar el video de otra cuenta en X: «Publicar video», «Clip video», «Insertar post» (estado a diciembre 2026)

**Preparada para:** @El_ArchivoVivo · Santiago, Chile
**Fecha de la nota:** 03.12.2026 (America/Santiago)
**Estado:** documento de trabajo para revisión editorial. No se ha publicado nada en X.
**Metodología:** búsqueda web, lecturas públicas de X (API), comparación de fuentes y análisis de fotogramas del video de demostración oficial. **No hubo acceso a un navegador ni a la app**, así que no se capturó ninguna pantalla propia: todas las descripciones visuales vienen de fuentes citadas. Cada afirmación lleva una etiqueta: **[Verificado]** = fuente oficial o primaria; **[Reportado]** = fuente secundaria o testimonio de usuarios; **[No verificado]** = no se pudo confirmar.

---

## 1. Resumen ejecutivo

| Punto | Hallazgo | Estado |
|---|---|---|
| 1. «Publicar video» («Post video») | **No desapareció del todo.** Hay usuarios que lo usan el 03.12.2026 (mantener presionado el video o «Compartir → Post video»). Pero X anunció el 18.08.2026 un «Citar» mejorado que permite mostrar solo el video con atribución, y un usuario de Android escribió el 13.11.2026 que el antiguo «Post video» «pasó a Quote». La variación entre versiones es coherente con un **despliegue escalonado / prueba A/B**. | Parcialmente verificado |
| 2. «Clip video» | Existe desde el 09.11.2026. Las reglas de la premisa (video pregrabado ≥ 2 min, clip de 5 a 60 s, máx. 30 % del original, etiqueta «Clip from») están confirmadas por X. **Corrección:** ya no es solo móvil: X lo declara disponible también en x.com (web). | Verificado |
| 3. «Insertar post» («Embed post») | Existe en el menú de tres puntos, pero **sirve para incrustar posts en sitios web (publish.x.com), no para publicar un video en X.** No es una alternativa de repost. | Verificado (función) / etiqueta en español no verificada |
| 4. Pasos por plataforma | Ver sección 5. iPhone y Android: Repost → Clip video; web: Repost → Clip video. «Publicar video»: mantener presionado el video (iPhone; Android según versión). | Mixto |
| Causa de la opción ausente | Lo más probable: **cambio de interfaz desplegado por etapas (por versión de app/cuenta)**. No hay evidencia de un bug generalizado ni de un requisito Premium. | Confianza media |

**Premisa corregida:** el usuario describe «Publicar video» en el menú de compartir «junto a RT y Citar». Según las fuentes, **Repost y Quote están en el menú del ícono Repost**, mientras que «Post video» aparece al mantener presionado el video o, según algunos reportes, en el menú de **Compartir** (ícono de flecha). No es el mismo menú que Repost/Citar.

---

## 2. «Publicar video» («Post video»): qué es y qué pasó

### 2.1 Qué hace [Reportado, múltiples fuentes]
- Abre un **post nuevo** que lleva el video de otra cuenta, sin la tarjeta del post original completo, y con **atribución automática** («From @usuario» según guías de 2023–2026).
- Se distingue de un Repost (no queda en tu perfil como repost) y de un Citar clásico (tarjeta con el texto y los medios del post citado).
- Un usuario de Android describió el 05.11.2026 que en la app existe una diferencia visual entre post, repost y «post video», y que en este último «es fácil ver quién lo publicó originalmente y el post original» (@Darkknightdirty, 05.11.2026).
- El 19.08.2026 un creador pidió que X **notifique al dueño del video cuando se re-comparte «directamente»**, porque «solo puedo ver quote posts y reposts normales»: es decir, un «Post video» **no aparece** en las listas de citas/reposts del original (@kneubuehl, 19.08.2026). [Reportado: testimonio de un usuario]

### 2.2 Dónde está el control (reportes en conflicto)
- **Mantener presionado el video → «Post video»**: iPhone, y Android según versión. Fuentes: Gadgets To Use (2023), Reddit r/Twitter (2024), posts de usuarios del 03.12.2026 (@ZadXTz: «copia el link del tweet que quieres citar, luego mantén presionado el video que quieres usar y elige la opción post video»; @hashimoomf: «mantén el video y toca post video»). [Reportado]
- **Compartir (flecha) → «Post video»**: AplWire (19.08.2026) escribe que «para repostear solo el video hay que ir al menú de compartir y elegir Post video»; @DrClownPhD (03.12.2026): «toca Compartir → "Post video"». [Reportado]
- La documentación oficial de X en el Centro de Ayuda **no pudo leerse** (bloquea las descargas automáticas). **No hay página oficial verificada que describa «Post video».**

### 2.3 Evidencia de que sigue existiendo en diciembre 2026 [Reportado]
- 03.12.2026: @DrClownPhD (≈24 000 impresiones) recomienda «Compartir → Post video».
- 03.12.2026: @wraveesmi (≈19 000 impresiones) se queja de que otros usan «post video» sobre sus ediciones.
- 03.12.2026: @ZadXTz y @hashimoomf lo explican como función vigente.
- 04.11.2026: @hoksingha (Android) describe que, al elegir Post Video, ahora se puede reproducir el clip durante el borrador (mejora).
- 14.09.2026: @sheye_majek: «por fin arreglaron la función Post Video en Android» → hubo fallos previos en Android.

### 2.4 Evidencia de que cambió o se mueve [Verificado el anuncio / Reportado el despliegue]
- **18.08.2026, 18:55 UTC — @benjitaylor (jefe de diseño de producto de X):** «Pronto lanzaremos una experiencia mejorada para citar videos en 𝕏, que permite mostrar el post completo, o solo el video (con atribución).» [Verificado: lectura directa del post, id 2089788266958705128]
- AplWire (19.08.2026) interpreta: hoy «Citar» trae el post completo y, para el video solo, hay que ir a «Post video»; el cambio lo simplifica con un botón en pantalla. [Reportado]
- **04.09.2026:** el seguimiento de Matt Navarra (Geekout) registra «Un nuevo diseño para citar videos está en **prueba** — una opción reduce el post citado al video con una pequeña etiqueta de fuente; la otra mantiene el texto completo». En el fragmento revisado de su página (actualizada el 27.11.2026) figura como prueba; no encontré una entrada que lo marque como lanzamiento general. [Reportado]
- **13.11.2026 — @EggSandwich_zip (usuario de Android, en chino):** tras el rediseño de la app de Android «el antiguo post video quedó incorporado a quote» («以前的post video 歸進quote去»). [Reportado: un solo testimonio]
- **23.09.2026 — @Cyberiusz** responde a Benji: «¿Pero no se puede hacer eso desde siempre? Puedo citar el post entero o insertar solo el video». [Reportado: indica que la función ya existía en su versión]
- **08.11.2026 — @M3r1ca1st** (Android): el truco `/video/1` «ya no funciona» al comentar con video de otro post. [Reportado: un solo testimonio]

### 2.5 Descripción visual de la nueva pantalla «Citar» (iPhone)
Fuente: **fotogramas del video de demostración oficial** de @benjitaylor (descargado y revisado; es una captura de pantalla de iPhone de la pantalla de redacción):
1. Barra superior: «Cancel» a la izquierda, «Drafts» y botón azul «Post» a la derecha. Debajo, avatar y campo «Add a comment».
2. El post citado aparece como **tarjeta con borde**: logo y nombre del autor con insignia, @usuario y fecha, texto del post (truncado con «…») y el video/medio debajo.
3. En la esquina superior derecha del video hay un **pequeño botón de flechas diagonales (expandir/contraer)**.
4. Al tocarlo, la tarjeta se **reduce a solo el video**, y aparece una **etiqueta oscura en la esquina inferior izquierda con la insignia y el nombre del autor** (en la demo: «SpaceXAI ✓»). Al tocar otra vez vuelve la tarjeta completa. Esta es la «atribución» del anuncio.
5. En la parte inferior de la pantalla: «Only some regions can reply» y la barra de herramientas habitual del compositor.
*No se capturó el menú de Compartir ni el menú de Repost en una app real.*

---

## 3. «Clip video»: verificación punto por punto

Fuentes primarias: @XCreators (09.11.2026, 20:37 UTC; ids 2119892170224074832 y 2119892172757491898, leídos vía API), «The ultimate guide to clipping» de @XCreators (23.11.2026, citada por VetTV News), y la página de ayuda «About clipping on X» (leída en navegador por dos autores independientes; **no accesible para este análisis**).

| Afirmación de la premisa | Resultado | Fuente |
|---|---|---|
| Aparece en el menú de **Repost** | **Verificado.** «Toca Repost, luego Clip video.» | @XCreators 09.11.2026 |
| Solo para videos de **más de 2 minutos** | **Verificado** con matiz: pregrabados y de **al menos** 2 minutos. Las transmisiones en vivo no se pueden clipear «todavía». En un video de 54 s el menú de Repost mostraba solo Repost y Quote (prueba de un usuario en iPhone). | @XCreators; Centro de Ayuda citado por terceros; SoundMinds |
| Clip de **5 a 60 segundos** | **Verificado.** | @XCreators |
| **Máximo 30 %** del original | **Verificado** vía Centro de Ayuda (citado por Hong Ding, que lo leyó el 16.11.2026) y por prensa (Digital Trends, Social Media Today, Tech Prolonged). Un video de 2 min permite máx. 36 s; para 60 s hace falta ≥ 3 min 20 s. La guía del 23.11 **no menciona el %**, solo remite a la ayuda; @XCreators tampoco lo dice en sus posts. | Centro de Ayuda (secundario) |
| Atribución **«Clip from»** | **Verificado.** Etiqueta «Clip from» que enlaza al original en el segundo en que empieza el clip; marca de tiempo tipo «1:14 / 25:00». Un clip **no sube una copia nueva** del video: se reproduce desde el post original. | Guía 23.11.2026 (VetTV); Social Media Today |
| Solo en móvil | **Desactualizado.** Al lanzamiento: iOS y Android, «web próximamente». La guía del 23.11.2026 y el anuncio de X del 27.11.2026 (Social Media Today, 28.11) dicen «disponible en iOS, Android y **web**». No hay fecha exacta de llegada a la web. | VetTV; Social Media Today |

**Otras reglas verificadas:**
- Los creadores **no pueden desactivar** que clipeen sus videos (X dice que trabaja en esa opción); si el creador borra el video, **se borran todos los clips**.
- Ganancias: el clipeador y el creador original ganan **solo si están inscritos en Original Content Rewards**. Los clips no cuentan para el Video Kickstart Bonus.
- La guía advierte que descargar el video de otro y subirlo como propio **puede marcarse como contenido no original** y afectar las ganancias.
- No se encontró requisito de Premium ni lista de países; el Centro de Ayuda dice que puede variar según versión de la app y región (citado por Hong Ding).

**Pasos exactos oficiales:** abrir el video (≥ 2 min) → tocar **Repost** → **Clip video** → arrastrar los tiradores del recortador → **Next/Siguiente** → comentar → **Post**. Se puede tocar el clip en el borrador para reabrir el recortador. Si te pasas del 30 %, la app muestra una alerta.

**Descripción visual (reportada):** el recortador es una barra con dos tiradores; el borrador muestra el clip dentro del post; una prueba en iPhone (SoundMinds, 09.11.2026) mostró «Clip video» inmediatamente en un video de 3 min 39 s y un recortador con una selección inicial de 17,8 s. Una vez publicado, el clip lleva el rótulo «Clip from» y, según Social Media Today, un recuadro con el @ del creador. [Reportado]

---

## 4. «Insertar post» («Embed post»)

- **Qué es:** opción del menú de tres puntos del post (esquina superior derecha) en **x.com en navegador**. Abre publish.x.com con las opciones «Embedded post» (post completo) o **«Embedded video»** (solo el video). Se copia el código HTML con «Copy code» para pegarlo en un sitio web o blog. [Reportado: wikiHow, actualizado el 11.05.2026; referencia al Centro de Ayuda «How to embed a post»]
- **En móvil** no hay opción de código de inserción en la app: se copia el enlace del post y se pega en publish.x.com. [Reportado: wikiHow]
- **No sirve para publicar un video en X**; no genera un post de X. Solo funciona con posts públicos (los de cuentas protegidas no tienen la opción).
- **Etiqueta en español «Insertar post»:** [No verificado]. Las fuentes en español hablan de «incrustar». No se pudo comprobar el nombre exacto en la app en español.
- **Dato lateral:** el Centro de Ayuda de X usa «embedded reposts» para explicar cómo se calculan las ganancias del creador original por los clips; es otro concepto (reposts incrustados), no la función «Embed post» de sitios web.

---

## 5. Pasos por plataforma

### iPhone (iOS)
1. **Clip video** (video ≥ 2 min): tocar Repost → Clip video → recortar → Next → comentar → Post. [Verificado]
2. **Post video:** mantener presionado el video → «Post video» → se abre un post nuevo con el video y la atribución → añadir texto → Post. [Reportado]
3. **Citar solo el video** (nuevo diseño, si tu versión lo tiene): Repost → Quote → en la tarjeta, tocar el botón de flechas diagonales para reducirla a solo el video con la etiqueta del autor → Post. [Reportado: demostración oficial; despliegue no confirmado]
4. Alternativa manual: ver sección 6.

### Android
1. **Clip video:** igual que en iPhone. [Verificado]
2. **Post video:** mantener presionado el video → «Post video»; o Compartir → «Post video». La disponibilidad **varió por versión**: hubo fallos reportados hasta septiembre 2026 y, según un testimonio, tras el rediseño de la app (TechCrunch tituló el 20.07.2026 que X relanzó una app de Android reconstruida; solo se leyó el titular) la función quedó incorporada en «Citar». [Reportado / no unificado]
3. **Citar solo el video:** igual que iPhone, si tu versión lo trae. [No verificado en Android]
4. **/video/1** en la app de Android: un usuario reportó el 08.11.2026 que ya no funciona. [Reportado: un testimonio]

### x.com (web, navegador)
1. **Clip video:** Repost → Clip video (X lo declara disponible en web desde la guía del 23.11.2026 y el anuncio del 27.11.2026; si no aparece, actualizar la página). [Verificado por X; flujo exacto en web no probado]
2. **Insertar post:** tres puntos → Embed post → «Embedded video» → Copy code (para sitios web). [Reportado]
3. **Post video en web de escritorio:** no se encontró una fuente que confirme este control. Las guías para escritorio usan el truco de la URL. [No verificado]
4. **Truco de URL** (ver sección 6).

---

## 6. Alternativa manual: pegar el enlace + `/video/1`
- Pasos (guías 2023–2026): copiar el enlace del post (Compartir → Copiar enlace), abrir un post nuevo, pegarlo, **borrar todo lo que sigue al ID** (el `?s=20…`), añadir `/video/1` al final, publicar. El post muestra el video con un crédito pequeño «**From @usuario**» (Gadgets To Use 2023; TJR; TechBloat). [Reportado]
- Cautelas: una guía de 2024 indicó cambiar `x.com` por `twitter.com` (Rindi Tech); un usuario de Android reportó el 08.11.2026 que ya no funciona en la app para comentarios; una guía de agosto de 2026 avisa que «X ajusta este comportamiento de vez en cuando; pruebe primero». **No hay fuente oficial de X** que describa este truco. [Reportado, frágil]

---

## 7. «Publicar video» vs «Citar» vs «Clip video» vs «Insertar post»

| | Publicar video | Citar (clásico) | Citar con solo el video (nuevo) | Clip video | Insertar post |
|---|---|---|---|---|---|
| Qué crea | Post nuevo con el video y atribución automática | Post nuevo con tarjeta del post original (texto + medios) | Post nuevo con el video y etiqueta del autor | Post nuevo con un fragmento y etiqueta «Clip from» | Código HTML para un sitio web; no crea post |
| Visual | Video con crédito «From @…» | Tarjeta con borde (autor, texto, medio) | Video con etiqueta oscura del autor abajo a la izquierda | Video corto con «Clip from» y marca de tiempo | Vista previa en publish.x.com |
| Duración | Video completo | Video completo | Video completo | 5–60 s, ≤ 30 %, original ≥ 2 min | Video completo |
| Aparece en citas/reposts del original | No (reportado) | Sí | No verificado | No verificado | No aplica |
| Estado | Existe; ubicación variable | Existe | Anunciado 18.08.2026; en prueba 04.09; despliegue no confirmado | Lanzado 09.11.2026 | Existe |

---

## 8. Diagnóstico: ¿cambio de interfaz, limitación por cuenta o bug?

**Conclusión: cambio de interfaz desplegado por etapas (con comportamiento de prueba A/B), no un bug ni una restricción Premium. Confianza: media.**

Evidencia a favor:
1. Anuncio oficial (18.08.2026) de un flujo de «Citar» que reemplaza la necesidad de «Post video» → razón de diseño documentada.
2. Prueba registrada el 04.09.2026 en el seguimiento de Geekout (actualizado el 27.11.2026), sin entrada de lanzamiento general en el fragmento revisado.
3. Testimonios contradictorios en las mismas fechas (13.11: «se movió a quote» en Android; 03.12: otros usuarios aún lo usan en iPhone y móvil): patrón típico de despliegue gradual por versión/cuenta.
4. Nadie reporta un error («crash», fallo de carga) asociado a la desaparición del botón; los únicos fallos reportados (Android, septiembre; `/video/1` en noviembre) son otras situaciones.

Evidencia en contra de las otras hipótesis:
- **Bug:** sin comunicado de X ni reportes masivos de que sea un error. Sí hubo un fallo previo de «Post video» en Android (arreglado el 14.09.2026, según un usuario), lo que deja abierta la posibilidad de errores puntuales por versión. No se descarta en casos individuales.
- **Limitación de cuenta (Premium, ajuste del autor):** no se encontró ninguna fuente que exija Premium para «Post video» ni «Clip video». Para clips, X dice expresamente que **el autor no puede desactivarlos** todavía. Para «Post video» no hay ajuste del autor documentado. Pero sí es posible que variaciones por cuenta (grupos de prueba) expliquen que algunos vean la opción y otros no.
- **Qué faltaría para cerrar el caso:** comunicado de @Support/@XCreators/Benji Taylor, notas de versión de Google Play/App Store, o prueba directa en dispositivos (no disponible).

**Qué hacer si no aparece (recomendación práctica, reportado):**
1. Actualizar la app. 2. Probar mantener presionado el video y el menú Compartir. 3. Probar Repost → Quote y buscar el botón de flechas en la tarjeta. 4. Usar «Clip video» si el video dura ≥ 2 min. 5. Como último recurso, el truco `/video/1`. 6. Evitar descargar y resubir el video ajeno.

---

## 9. Nota de riesgo editorial
- La guía oficial de clipping advierte que subir como propio un video descargado de otro puede considerarse **contenido no original** y afectar ganancias. En el seguimiento del 02–03.12.2026 circulan además mensajes (algunos generados por Grok) sobre una supuesta aplicación más estricta contra la resubida de videos de otras plataformas; **no se pudo verificar ninguna política oficial nueva** [No verificado].
- «Post video» y «Clip video» **atribuyen** al autor, pero no equivalen a un permiso del autor (en clips no hay opción de rechazo todavía). Un usuario se quejó públicamente (03.12.2026) de que usen «post video» sobre sus ediciones.
- Conforme a la orden vigente de Pedro, esta nota **no implica ninguna publicación** en X.

---

## 10. Límites de esta nota
- No hubo capturas reales de pantalla: solo descripciones basadas en fuentes y en fotogramas del video oficial de Benji Taylor (iPhone).
- No se pudo abrir help.x.com (bloqueo anti-bots). Las reglas de «Clip video» se contrastaron con posts oficiales de @XCreators, la guía del 23.11.2026 citada por prensa y lectores directos de la página de ayuda.
- Las etiquetas en español («Publicar video», «Insertar post») **no están verificadas**; se usan los nombres en inglés de la app.
- La ubicación exacta de «Post video» (long-press vs. menú Compartir) y su disponibilidad en Android y en la web de escritorio **no están confirmadas oficialmente**.
- Muchos hallazgos de usuarios vienen de pocos testimonios y no representan a toda la base.

## 11. Fuentes
**Primarias (X):**
- @XCreators, «Clipping is here», 09.11.2026 20:37 UTC — https://x.com/XCreators/status/2119892170224074832
- @XCreators, cómo clipear, 09.11.2026 — https://x.com/XCreators/status/2119892172757491898
- @benjitaylor, mejora de citar videos, 18.08.2026 — https://x.com/benjitaylor/status/2089788266958705128
- Respuestas de usuarios: @kneubuehl 19.08.2026 (https://x.com/kneubuehl/status/2089879672545005607), @Cyberiusz 23.09.2026 (https://x.com/Cyberiusz/status/2102843737558925793), @sheye_majek 14.09.2026 (https://x.com/sheye_majek/status/2099623721803608206), @M3r1ca1st 08.11.2026 (https://x.com/M3r1ca1st/status/2119391879271788961), @Darkknightdirty 05.11.2026 (https://x.com/Darkknightdirty/status/2118443167771242714), @EggSandwich_zip 13.11.2026 (https://x.com/EggSandwich_zip/status/2121063976629071975), @DrClownPhD 03.12.2026 (https://x.com/DrClownPhD/status/2128521375841185982), @wraveesmi 03.12.2026 (https://x.com/wraveesmi/status/2128318023824179214), @ZadXTz 03.12.2026 (https://x.com/ZadXTz/status/2128571892688908610)

**Prensa y análisis:**
- AplWire, 19.08.2026 — https://www.aplwire.com/2026/08/19/x-ios-app-will-make-video-quoting-simpler/
- Social Media Today, «X adds video clipping», 10.11.2026 — https://www.socialmediatoday.com/news/x-adds-video-clipping/874341/
- Social Media Today, «X expands access to video creation features», 28.11.2026 — https://www.socialmediatoday.com/news/x-expands-access-to-video-creation-features/875824/
- VetTV News, guía de clipping, 24.11.2026 — https://news.vettvstudios.com/posts/x-ultimate-guide-to-clipping/
- Digital Trends, 09.11.2026 — https://www.digitaltrends.com/social-media/x-adds-built-in-video-clipping-to-make-sharing-easier/
- Tech Prolonged, 11.11.2026 — https://techprolonged.com/2026/11/x-adds-a-clip-tool-that-credits-and-pays-the-original-creator/
- The X Algorithm Book, 12.11.2026 — https://thexalgorithmbook.com/updates/x-clipping-photo-resharing-and-code-updates-november-2026
- Hong Ding, 17.11.2026 (cita la página «About clipping on X») — https://www.liamding.com/posts/2026-11-17-x-clipping-ships-credit-not-consent/
- SoundMinds, prueba en iPhone, 09.11.2026 — https://www.soundminds.ai/faq/x-clipping
- Geekout / Matt Navarra, seguimiento de funciones de X (actualizado 27.11.2026) — https://geekout.mattnavarra.com/x-updates
- TechCrunch, «X relaunches a rebuilt Android app after year-long effort», 20.07.2026 (solo titular) — https://techcrunch.com/2026/07/20/x-relaunches-a-rebuilt-android-app-after-year-long-effort/
- wikiHow, «Embed a Tweet», 11.05.2026 — https://www.wikihow.com/Embed-a-Tweet
- Gadgets To Use (2023), TechBloat (25.05.2026), Rindi Tech (2023–2024), TJR, Reddit r/Twitter (2024) para «Post video» y `/video/1`.
