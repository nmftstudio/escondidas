# 🍎 Escondidas de fruta

Juego de escondidas en realidad aumentada. Una persona esconde frutas 3D en un lugar real (debajo de la cama, arriba del placard, detrás de la puerta) y otra las busca con una linterna entre la niebla. Las frutas maduran y se pudren mientras tanto, así que encontrarlas rápido no alcanza: hay que encontrarlas **a tiempo**.

HTML, CSS y JS sin frameworks ni paso de build. Three.js 0.160.0 por CDN.

## Versiones

| Archivo | Cómo esconde | Frutas | Dispositivos |
|---|---|---|---|
| `escondidas-fruta.html` | Por **dirección** (la fruta queda a 2 m en la dirección en que apuntaste) | 1 manzana | Android y iPhone |
| `escondidas-fruta-xr.html` | Por **posición real** (WebXR), con anclas | Hasta 6, de 5 tipos | Solo Chrome en Android |

La versión XR tiene dos modos: **solo** (un celular que se pasa de mano en mano) y **dos celulares** (uno esconde y otro busca, conectados por PeerJS).

La versión por dirección es la prueba barata: usa cámara y sensores de orientación. La versión XR conoce la posición del celular en la pieza, así que cada fruta queda en un punto fijo del espacio.

## Cómo se juega

1. **Esconder.** Elegí una fruta, caminá, apuntá a una superficie (aparece un anillo) y tocá **ESCONDER**. Repetí hasta 6 veces y tocá **LISTO**.
2. **Pasar el celular.** Quien busca puede caminar por todo el lugar. No hay que cerrar la app ni tapar la cámara.
3. **Buscar.** La niebla tapa todo salvo un círculo de linterna en el centro. Cuando una fruta entra en el círculo (a menos de 3 m) aparece **AGARRAR**.
4. **Puntos.** Gana quien junta más puntos. Termina cuando agarraste todo o tocás **TERMINAR**.

### Frutas

| Fruta | Tamaño | Madura en | Multiplicador |
|---|---|---|---|
| 🍒 Cereza | diminuta | rápido (×0,6) | ×5 |
| 🍌 Banana | chica | medio (×0,8) | ×3 |
| 🍎 Manzana | media | normal (×1) | ×2 |
| 🍐 Pera | media | normal (×1) | ×2 |
| 🍉 Sandía | grande | lento (×1,6) | ×1 |

A más chica la fruta, más difícil de encontrar y más puntos vale.

### Madurez y puntaje

La vida base es de 300 segundos y cada fruta la multiplica por su factor. Los puntos base según el momento en que la agarrás:

| Etapa | % de la vida | Puntos base |
|---|---|---|
| Verde | 0–15 % | 1 |
| En su punto | 15–55 % | 3 |
| Pasadita | 55–80 % | 2 |
| Podrida | 80 % en adelante | 0 |

Puntaje final de cada fruta = puntos base × multiplicador.

### Moscas

Desde el 70 % de la vida de una fruta empieza a sonar un zumbido, y desde el 85 % aparecen moscas alrededor de ella. En la versión XR el zumbido sube cuanto más cerca estás de una fruta pasada, así que sirve de pista cuando te quedás sin ideas.

## Modo de dos celulares

Uno esconde y el otro busca, cada uno con su propio celular.

1. Quien esconde toca **ESCONDO · 2 CEL.** y ve un código de 4 caracteres.
2. Quien busca toca **BUSCO · 2 CEL.**, escribe el código y toca CONECTAR.
3. Cuando aparece "Conectado ✓", los dos tocan **ENTRAR EN AR**.
4. **Punto cero.** Los dos se paran en el mismo lugar, mirando hacia el mismo lado (por ejemplo, desde la puerta mirando la pared del fondo), con el celular a la altura del pecho, y tocan **CALIBRAR**.
5. Quien esconde coloca las frutas y toca **LISTO**. Las frutas viajan al otro celular como coordenadas respecto del punto cero.
6. Quien busca ve la niebla y juega. Quien escondió ve cuántas quedan y los puntos en vivo.

Cada celular tiene su propio origen de AR, por eso hace falta el punto cero: sin él, las frutas aparecerían corridas. La calibración manual tiene un error de unos pocos centímetros hasta decenas de centímetros según qué tan parejo se pare cada uno, así que conviene que las frutas se escondan con margen (no pegadas a la pared de un hueco justo).

La conexión usa el servidor público de PeerJS para encontrarse; después los datos van de celular a celular. Hace falta internet en ambos.

## Cómo probarlo

1. Subí los archivos a un hosting con **HTTPS** (por ejemplo GitHub Pages). La cámara y los sensores no funcionan sin HTTPS.
2. Abrí la URL en el celular.
   - **XR:** Chrome en Android, con ARCore instalado.
   - **Por dirección:** cualquier navegador moderno. En iPhone el permiso de sensores aparece al tocar EMPEZAR.
3. Agregá `?vida=60` a la URL para que las frutas maduren en minutos y no en cinco. Ejemplo: `.../escondidas-fruta-xr.html?vida=60`.

En la compu no hay cámara ni sensores. La versión por dirección se puede probar arrastrando el mouse para mirar. La versión XR necesita un celular.

## Límites conocidos

- **La versión XR no anda en iPhone.** Safari no soporta WebXR AR. Para iOS usá la versión por dirección.
- **El rastreo del celular puede perderse** con poca luz o paredes lisas. Las frutas pueden correrse. La pantalla avisa cuando el rastreo se pierde.
- **Anclas de WebXR:** cada fruta se ancla al entorno cuando el navegador lo permite (`anchors`), y la posición se corrige con el mapa de la pieza. Si el navegador no las ofrece, la pantalla lo avisa y las frutas quedan como posiciones fijas, que pueden derivar. Reducen la deriva, no la eliminan.
- **Dos celulares:** el punto cero se calibra a mano y no es exacto. Si un celular pierde el rastreo o se reinicia la sesión, hay que volver a calibrar.
- **La sesión no se puede cerrar** entre esconder y buscar. Si se cierra la app o se recarga la página, se pierden las frutas.
- **En la versión por dirección** las frutas quedan en una dirección a 2 m, no en un punto del espacio. Quien busca tiene que pararse en el mismo lugar que quien escondió.
- **La niebla en XR** se dibuja encima de la imagen de AR con `dom-overlay` de WebXR. Está pensada para Chrome de Android y conviene verificarla en cada dispositivo.
- Todo el juego depende de la cámara y de los sensores del celular, y de los permisos que el usuario acepte.

## Estructura

Cada versión es un archivo HTML autocontenido:

- Estilos y interfaz en el mismo archivo.
- Las frutas se generan por código con geometrías de Three.js (sin modelos 3D externos).
- Ajustes rápidos al principio del script:
  - `LIFE` (vida base, controlada también por `?vida=`)
  - `MAX_FRUITS` (versión XR)
  - el objeto `FRUITS` (tamaño, vida relativa, multiplicador y paleta de colores de cada fruta)

## Ideas para después

- Calibración compartida más precisa (marcador impreso con MindAR en vez de punto cero a ojo).
- Que quien esconde vea en su pantalla dónde está el otro buscando.
- Frutas nuevas: cambian en el objeto `FRUITS`.
- Una fruta diaria igual para todos, elegida con un hash de la fecha.
