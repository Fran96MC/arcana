# Magic Infinity · Estado del proyecto (Fase 3)

Se genera con `node src/build.js` a partir de `src/estado.js`.

## Fases

| Fase | Contenido | Estado |
|---|---|---|
| 1 | Arquitectura, navegación, almacenamiento y motor universal | ✅ Hecho |
| 2 | Bloc de notas, dibujos, listas de forzaje, calculadora, baraja invisible y símbolos ESP | ✅ Hecho |
| 3 | Radar mágico, sensores, relojes, galerías y efectos visuales | ✅ Hecho |
| 4 | Sesiones multijugador, QR, búsquedas, cuadrículas interactivas y control remoto | 🟡 Parcial |
| 5 | Editor visual de rutinas, magia educativa, biblioteca de recursos y tutoriales | ⏳ Pendiente |
| 6 | IA opcional, efectos avanzados, optimización, pruebas y empaquetado Android/iOS | ⏳ Pendiente |

## Plataforma

| Pieza | Estado | Notas |
|---|---|---|
| Móvil Android simulado completo | ✅ Hecho | Al actuar, todo ocurre dentro de un Android: pantalla de bloqueo (deslizar, huella o PIN), escritorio con fondo propio, cajón de apps, cortina con ajustes rápidos y notificaciones, recientes y gestos de inicio y atrás. Cada efecto es una app más; hay Teléfono, Mensajes, Cámara, Ajustes y Calendario funcionales. |
| Motor universal de predicciones (salidas múltiples) | ✅ Hecho | Panel del mago → Predicciones. Lo usan Notas, Pantalla de bloqueo, Foto‑predicción, Calculadora, Carta pensada, Decisor X y varios efectos nuevos. |
| Activadores configurables | ✅ Hecho | Zonas táctiles, toques, mantener, secuencias, gestos con dos dedos, agitar, boca abajo, inclinar, mandos Bluetooth, voz, temporizador, hora exacta y mando remoto. |
| Panel secreto del mago con PIN / huella | ✅ Hecho | PIN guardado como huella SHA‑256; huella mediante WebAuthn del propio móvil (comprobación local, sin servidor). |
| Modo ensayo | ✅ Hecho | Marca las zonas secretas y avisa de cada gesto reconocido. |
| Pantalla neutra de emergencia | ✅ Hecho | Pantalla apagada o reloj de reposo; se asigna a cualquier activador. |
| Comprobación previa de recursos y conexión | ✅ Hecho | Panel → Comprobar. |
| Almacenamiento local (IndexedDB) | ✅ Hecho | Las imágenes van a IndexedDB; ajustes y rutinas en localStorage. Migración automática. |
| Funcionamiento sin conexión | ✅ Hecho | Service worker; todo salvo búsqueda real, enciclopedia, dos móviles y mando funciona sin Internet. |
| Catálogo, búsqueda, favoritos y filtros | ✅ Hecho |  |
| Tiempo real entre móviles | 🟡 Parcial | Funciona con ntfy.sh (servicio público, sin cuenta). Pendiente: servidor propio (Supabase u otro) y sesiones con QR. |
| Modo espectador por QR / enlace / código | ⏳ Pendiente | Fase 4. |
| Editor visual de rutinas por bloques | ⏳ Pendiente | Fase 5. |
| Biblioteca de recursos | ⏳ Pendiente | Fase 5. |
| Tutoriales completos (ficha de 17 apartados) | 🟡 Parcial | Cada efecto tiene «Cómo se hace» (qué ve el público, preparación, método, guion y qué hacer si falla), nivel, duración, espectadores y conexión. Falta práctica guiada. |
| Magia educativa | ⏳ Pendiente | Fase 5. |
| IA opcional | ⏳ Pendiente | Fase 6. Nunca será imprescindible para actuar. |
| App nativa Android / iOS (Capacitor) | ⚠️ Límite técnico | Pendiente de empaquetar como app nativa: necesita Android Studio / Xcode. Mientras, se instala como PWA o como APK que abre la versión publicada. |
| Botones de volumen | ⚠️ Límite técnico | El navegador de Android no los entrega a las páginas web. Requiere la app nativa (Capacitor). |
| Interfaz en React + TypeScript | ⚠️ Límite técnico | Decisión: se mantiene JavaScript sin dependencias (ver ESTADO.md). Se puede migrar más adelante. |

## Módulos

| # | Módulo | Estado | En la app | Notas |
|---|---|---|---|---|
| 1 | NOT.ESP · predicción de dibujos | 🟡 Parcial | Dibujo secreto, Test ESP, Foto‑predicción | Hay dibujo con presión, captura y revelación manuscrita. Falta biblioteca de dibujos y conversión de imagen a trazo. |
| 2 | Finder · radar mágico | ✅ Hecho | Radar | Radar de espectáculo con barrido, señales y posiciones; el mago marca la posición en secreto. No es un detector real. |
| 3 | iFLIX · magia cinematográfica | ✅ Hecho | Cartelera, Buscador (tema cine) | Cartelera con eliminación guiada que siempre acaba en la película elegida (57.720 recorridos verificados). Carteles dibujados, sin imágenes con derechos. |
| 4 | The Grid · cuadrículas | ✅ Hecho | Cuadrícula mágica | Editor de cuadrículas de 2×3 a 6×6, colecciones, recorridos por pasos con deletreo, cambio de final a mitad y verificador de todos los caminos. |
| 5 | Inject 2.0 · búsquedas | 🟡 Parcial | Buscador | Buscador propio con captura, sugerencias, voz y resultados reales opcionales. Falta encadenar revelaciones. |
| 6 | Enigma · lectura mental | ✅ Hecho | Lector de mentes, Escuela | Árboles de decisión por preguntas en 8 categorías que deducen lo pensado. |
| 7 | DFB · listas de forzaje | ✅ Hecho | Lista de forzaje, Decisor X | Listas de hasta 1.000 elementos, plantillas, combinar listas, importar/exportar CSV y JSON, forzaje por posición. |
| 8 | DFB X · forzajes avanzados | ✅ Hecho | Decisor X, Lista de forzaje | 12 herramientas, teclado invisible, tiradas libres, mando remoto, salidas del motor y secuencias de pasos. |
| 9 | ReaList · listas en el móvil del espectador | ⏳ Pendiente |  | Fase 4 (modo espectador). |
| 10 | AnyWeb · páginas propias | ⏳ Pendiente |  | Fase 4. |
| 11 | AnyWeb 2 · buscador de imágenes | 🟡 Parcial | Buscador + Foto‑predicción | Falta galería de resultados de imágenes con inserción. |
| 12 | iForce · predicciones múltiples | ✅ Hecho | Bloc de predicciones, motor universal | Bloc de dibujo en el que aparece la predicción elegida entre varias salidas. |
| 13 | Steno · mentalismo con palabras | ✅ Hecho | Palabras, Notas, Dos móviles | Diccionarios, captura de lo escrito y revelación letra a letra. |
| 14 | Magic Tricks · magia visual | ✅ Hecho | Magia visual | 12 efectos visuales encadenables (monedas, desapariciones, transformaciones) con cámara opcional. |
| 15 | Telepathic Wizard · telepatía | 🟡 Parcial | Carta pensada, Test ESP, Dos móviles | Falta telepatía entre dos espectadores. |
| 16 | WikiTest · prueba de palabras | 🟡 Parcial | Enciclopedia | Artículos reales (CC BY‑SA) con palabras tocables. Falta importar textos y modo educativo. |
| 17 | Magic Notes · notas | ✅ Hecho | Notas | Notas funcionales, predicción oculta, escritura fantasma, fecha simulada. Falta notas con imágenes. |
| 18 | The Stranger · llamada misteriosa | 🟡 Parcial | Carta pensada, Pantalla de bloqueo | Llamada entrante con voz sintética. Falta llamada saliente, audios grabados y programación. |
| 19 | Avaton · símbolos ESP | 🟡 Parcial | Test ESP | Falta coincidencias entre espectadores y estadísticas. |
| 20 | Magician Calculator | ✅ Hecho | Calculadora | Calculadora real con forzaje de número, fecha, hora, buzón o predicción del motor. |
| 21 | PhotoPrediction · galería | ✅ Hecho | Foto‑predicción | Galería con predicción manuscrita, incluso en perspectiva sobre tu foto real. |
| 22 | InvisibleDeck · baraja invisible | ✅ Hecho | Baraja invisible, Carta pensada | Baraja dibujada con entrada secreta de la carta y carta boca abajo. |
| 23 | Picasso Pro · dibujos | 🟡 Parcial | Dibujo secreto | Falta dibujos que se completan y biblioteca de personajes. |
| 24 | GEEmmicK · caja de herramientas | 🟡 Parcial | Motor universal | Activadores, sonidos, vibraciones, pantalla neutra. Falta acciones encadenadas (editor, fase 5). |
| 25 | MAGIC KIT Pro · kit de trucos | 🟡 Parcial | Escuela y rutinas | Falta biblioteca de trucos con tutoriales paso a paso. |
| 26 | Predict N' Grab · publicaciones | ✅ Hecho | Red social | Perfil propio y genérico con una publicación antigua que contiene la predicción. No toca redes reales ni cuentas de terceros. |
| 27 | MagicTime · tiempo | ✅ Hecho | Reloj y tiempo, Calculadora, Pantalla de bloqueo | Reloj, alarmas, temporizador y cronómetro con forzaje de hora, fecha y tiempos. |
| 28 | Black Mirror Project | ✅ Hecho | Libro, Lotería, Vistazo de palabra, Regalo de cumpleaños, Mapa y viajes, Foto‑predicción | Book Test con textos originales, Lotto, Word Peek, Birthday Gift, Maps y Vacation. |

## Compatibilidad

| Función | Android (Chrome) | iPhone / iPad (Safari) | Ordenador |
|---|---|---|---|
| Instalar como app | Sí | Sí («Añadir a inicio») | Sí (Chrome/Edge) |
| Pantalla completa | Sí | Solo instalada | Sí |
| Vibración | Sí | No | No |
| Mantener pantalla encendida | Sí | Sí (iOS 16.4+) | Sí |
| Agitar / boca abajo / inclinar | Sí | Sí, con permiso | Normalmente no |
| Voz sintética | Sí | Sí | Sí |
| Reconocimiento de voz | Sí (con Internet) | Parcial | Chrome |
| Mandos Bluetooth tipo teclado | Sí | Sí | Sí |
| Botones de volumen | No (solo app nativa) | No | No |
| Huella para el panel | Sí | Sí (Face ID / Touch ID) | Según equipo |
| Nivel de batería real | Sí | No | Chrome |
| Sin conexión | Sí | Sí | Sí |
| Tiempo real entre móviles | Sí (Internet) | Sí (Internet) | Sí (Internet) |

_Según la documentación de cada plataforma; pendiente de probar en dispositivos reales._

## Decisión de arquitectura

La especificación prefiere React + TypeScript. Se ha mantenido JavaScript sin dependencias porque los efectos ya funcionan y están probados, la app carga al instante sin conexión y se puede empaquetar igual con Capacitor. Cada efecto es un módulo independiente (perform/settings) que comparte el motor universal, así que una migración posterior a TypeScript se puede hacer módulo a módulo.
