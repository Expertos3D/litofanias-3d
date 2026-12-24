# Generador de litofanías 3D

Convierte **tus fotos en litofanías listas para imprimir en 3D**: faroles, lámparas, esferas, paneles, cajas de luz, medallones y corazones. Descarga el **STL** o el **3MF por piezas**. Funciona en el navegador, sin instalar nada y sin cuenta, y las fotos no salen de tu dispositivo.

![Generador de litofanías 3D de EXPERTOS3D](portada.jpg)

👉 **Úsalo online:** https://expertos3d.com/herramientas/generador-litofanias-3d (con guía y preguntas frecuentes)

## Qué hace

- **Formas:** farol de 4 o 6 caras con una foto en cada una, lámpara cilíndrica con una a seis fotos, esfera, panel recto o curvo, medallón, corazón y placa de calibración con ocho grosores (de 0,6 a 3,4 mm).
- **Base para bombilla** en farol, cilindro y esfera: hueca, con una placa de 2,2 mm y un agujero para una bombilla LED USB de 5 V. De serie mide 16,6 mm, para la Toolmoon tBulb 2 (rosca de 16 mm); se ajusta de 10 a 30 mm.
- **Otros soportes:** base para LED de disco o para tira LED, con salida de cable; base sin luz; caja de luz para colgar y tapa.
- **Fotos:** hasta seis, con encuadre, zoom, giro, espejo, brillo, contraste, gamma, nitidez y niveles automáticos.
- **Textos:** sobre la foto y en la base.
- **Vista 3D** con la luz encendida y apagada, y «Ver por dentro» para ver cómo se monta la base.
- **Comprobaciones antes de imprimir:** malla cerrada, tamaño de la cama y grosor mínimo.
- **Descarga:** STL (un ZIP si hay varias piezas) y 3MF con la litofanía, la base, la placa y el texto por separado.
- **Interfaz** en español e inglés.

## Cómo calcula el grosor

El plástico blanco deja pasar menos luz cuanto más grueso es. Cada tono de la foto se convierte en el grosor que deja pasar esa luz, con una absorción exponencial: `luz = e^(−k · grosor)`. Al empezar, las zonas claras miden 0,8 mm, las oscuras 3 mm y `k` («Opacidad») vale 1,2 por milímetro; los tres valores se pueden cambiar. También hay una curva lineal. La placa de calibración sirve para ajustarlos a tu filamento.

## Limitaciones

- Un ejemplo de cada forma ha pasado por un laminador sin errores, pero **todavía no las hemos impreso**: haz una prueba pequeña antes de una pieza grande.
- La vista encendida es aproximada; el resultado depende del filamento, la luz y la impresora.
- La esfera puede necesitar soportes por dentro.
- La base para bombilla está dibujada con los datos del fabricante; no la hemos probado con la bombilla. Imprime primero la placa.
- Usa solo LED de baja tensión: una bombilla que se calienta puede ablandar el PLA.

## Usarlo en tu ordenador

Descarga `index.html` y ábrelo en el navegador. Es un solo archivo. Necesita conexión, porque carga three.js, Manifold, opentype.js y la fuente Inter desde jsDelivr. Las fotos se procesan en tu dispositivo y no se envían a ningún servidor.

Si lo integras en otra página dentro de un `iframe`:

```js
const g = iframe.contentWindow.E3DLitofania;
g.ajustes();                          // { forma, imagen }
g.aplicar({ forma: { ancho: 150 } }); // cambia los ajustes
await g.abrir([archivo]);             // abre fotos (File)
await g.exportar('3mf');              // descarga el archivo y devuelve un Blob; también 'stl'
// Al exportar avisa a la página: { tipo: 'e3d-litofania', evento: 'exportado', formato, forma }
```

## Licencias

- **Código** (este repositorio): licencia MIT, ver [LICENSE](LICENSE).
- Bibliotecas, no incluidas en el repositorio: [three.js](https://github.com/mrdoob/three.js) 0.187.0 (MIT), [Manifold](https://github.com/elalish/manifold) 4.0.0 (Apache 2.0), [opentype.js](https://github.com/opentypejs/opentype.js) 1.3.4 (MIT) y la fuente [Inter](https://github.com/rsms/inter) (SIL OFL 1.1).

Hecho por [EXPERTOS3D](https://expertos3d.com), guías de impresión 3D en español.

---

**EN:** Browser-based lithophane generator: turn your photos into 3D-printable 4- or 6-sided lanterns, cylindrical lamps with one to six photos, globes, flat or curved panels, light boxes, medallions and hearts. Hollow base with a hole for a 5 V USB bulb (sized for the Toolmoon tBulb 2, adjustable), LED bases, captions, lights-on and lights-off 3D preview, mesh and bed-size checks, a calibration plate, STL or multi-part 3MF. Spanish and English interface, no account; your photos never leave your browser. Slicer-checked but not yet test-printed. Online: https://expertos3d.com/herramientas/generador-litofanias-3d
