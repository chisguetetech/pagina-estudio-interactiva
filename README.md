# Página de estudio interactiva con Claude (skill)

**Autor:** [ChisgueteTech](https://www.youtube.com/@ChisgueteTech)
📺 Vídeo con el paso a paso: [ver en YouTube](https://www.youtube.com/watch?v=L-54unWPL5c)

Convierte cualquier material de estudio (PDF, Word, PowerPoint, fotos de apuntes o un zip con HTML) en una **página de estudio interactiva**:

- **Teoría fiel al material**, con sus propias imágenes y créditos.
- **Tarjetas** que se voltean para repasar.
- **Test** con modo simulacro y explicación de cada respuesta.
- **«Mis fallos»**: cada pregunta que fallas vuelve hasta que la aciertas **3 veces seguidas**.
- **Progreso** guardado en tu dispositivo.

## 1. Descarga la skill
Pulsa en **[pagina-estudio-interactiva.zip](pagina-estudio-interactiva.zip)** y luego en el botón de descarga (↓). **No lo descomprimas.**

## 2. Instálala en Claude (una sola vez)
1. En Claude: **Ajustes → Capacidades**. Activa **«Crear y editar archivos»** (ejecución de código). Sin esa opción la skill no funciona, porque usa scripts para leer los archivos y montar la página.
2. **Ajustes → Plugins → Añadir → Subir plugin**. Arrastra el zip y pulsa **Subir**.

Funciona en el plan gratis y en los de pago.

## 3. Úsala
Abre un chat nuevo, adjunta tu material y escribe, por ejemplo:

```
Usa la skill pagina-estudio-interactiva con este material.
Es para [curso y asignatura].
Publícala como artefacto con enlace   (o bien: Dame el archivo HTML)
```

- **Archivo HTML**: lo descargas y funciona sin conexión. Lo puedes pasar por WhatsApp, por correo o colgarlo en cualquier web.
- **Artefacto**: la misma página publicada dentro de Claude, con un enlace para compartir.

Tarda unos minutos: Claude lee todo el material, escribe la teoría, las tarjetas y las preguntas, y prueba la página en tamaño móvil. Al final te dice qué trae la página, qué ha comprobado y qué conceptos del material no ha podido incluir y por qué.

## Las reglas de la skill
- **Solo el contenido del material.** La teoría, las definiciones, los ejemplos y las respuestas correctas salen de lo que adjuntas. No se inventa teoría.
- **Lo que falta se dice.** Si el material nombra un concepto pero no lo explica, la página lo avisa con una nota y ese concepto no entra en el test.
- **Imágenes originales.** Se usan las del propio material, con sus créditos, nunca dibujos nuevos que las sustituyan.
- **Ayudas marcadas.** Los trucos y las reglas mnemotécnicas que no están en el material van marcados con 💡 y la nota «no es teoría del material».
- **Todo se puede comprobar.** Cada respuesta correcta tiene que poder señalarse en el material.

## Ojo
- **Revisa la guía** con el libro al lado: la IA también se equivoca.
- Si el material tiene derechos de autor (el libro del colegio, apuntes de otra persona), úsala **para ti** y pide el HTML, sin publicarla con enlace.
- La skill no envía tus datos a ningún sitio. La página guarda tu progreso solo en tu dispositivo.

## Qué lleva el zip
- `SKILL.md`: el método (cómo leer cada tipo de archivo y las reglas de arriba).
- `assets/plantilla.html` y `assets/build.py`: la página ya programada (tarjetas, test, «Mis fallos» y progreso). Gracias a esto, la página sale igual en cualquier Claude y no hay que pelearse con el diseño cada vez.

## Licencia y créditos
Creada por **[ChisgueteTech](https://www.youtube.com/@ChisgueteTech)**. Puedes usarla, modificarla y compartirla según la licencia MIT, siempre que mantengas este aviso de autoría.

¿Te ha servido? Suscríbete al canal o abre un *issue* con sugerencias.
