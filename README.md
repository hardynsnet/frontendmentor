# Frontend Mentor - QR code component solution

Esta es mi solución al [QR code component challenge en Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Los retos de Frontend Mentor me ayudan a mejorar mis habilidades de programación construyendo proyectos reales.

## Tabla de contenidos

- [Resumen](#resumen)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [Mi proceso](#mi-proceso)
  - [Construido con](#construido-con)
  - [Lo que aprendí](#lo-que-aprendí)
  - [Desarrollo continuo](#desarrollo-continuo)
  - [Recursos útiles](#recursos-útiles)
  - [Colaboración con IA](#colaboración-con-ia)
- [Autor](#autor)

## Resumen

### Screenshot

![](./images/Screenshot.jpg)

### Links

- Solution URL: [Agregar URL de la solución](https://www.frontendmentor.io/solutions/qr-code-frontendmentor-7TSIHfPtXp)
- Live Site URL: [Agregar URL del sitio](https://fronthdnqr.netlify.app/)

## Mi proceso

### Construido con

- HTML5 semántico
- CSS
- Flexbox
- Google Fonts

### Lo que aprendí

Este fue mi primer proyecto y fue todo un reto. Lo más difícil fue saber por dónde empezar — estuve a punto de rendirme porque quería hacerlo por mis propios medios sin depender de la IA. Pero esa decisión me enseñó más de lo que esperaba.

Algunos conceptos que me costaron entender pero que finalmente dominé:

- **Padding vs Margin** — aprendí que `padding` es el espacio *dentro* del elemento y `margin` es el espacio *fuera* de él.
- **Box-shadow** — entendí que recibe múltiples valores para controlar la posición, el difuminado y el color de la sombra.
- **Box-sizing** — descubrí que `border-box` hace que el padding se incluya dentro del ancho del elemento, evitando que se desborde.

Lo que más disfruté aprender fue la estructura de los elementos con `div`, los selectores y las clases en CSS:

```html
<div class="card">
  <img src="./images/image-qr-code.png" alt="QR code que lleva al sitio de Frontend Mentor">
  <div class="text-content">
    <h2>Improve your front-end skills by building projects</h2>
    <p>Scan the QR code to visit Frontend Mentor and take your coding skills to the next level</p>
  </div>
</div>
```

```css
.card {
  background-color: hsl(0, 0%, 100%);
  border-radius: 20px;
  box-shadow: 5px 10px 10px hsla(216, 15%, 48%, 0.3);
  width: 300px;
  text-align: center;
}
```

### Desarrollo continuo

En futuros proyectos quiero seguir practicando:

- **Flexbox** — entendí los conceptos básicos pero quiero dominar todas sus propiedades
- **Responsive design** — quiero aprender a hacer que los proyectos se vean bien en cualquier tamaño de pantalla
- **CSS Grid** — es el siguiente paso después de Flexbox

### Recursos útiles

- [MDN Web Docs](https://developer.mozilla.org) — La referencia más completa para HTML y CSS. Muy útil para entender cualquier propiedad en detalle.
- [CSS-Tricks Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) — Una guía visual increíble para entender Flexbox.
- [Google Fonts](https://fonts.google.com) — Para importar fuentes profesionales de forma gratuita.

### Colaboración con IA

Usé **Claude** de Anthropic como mentor durante este proyecto.

Lo usé principalmente para que me guiara con preguntas y pistas, no para que me diera las respuestas directamente. En vez de escribirme el código, me hacía preguntas como "¿qué elemento crees que necesita ese estilo?" o "¿qué pasa si experimentas con este valor?".

Lo que funcionó muy bien fue ese enfoque de aprendizaje guiado — cada concepto lo entendí porque lo razoné yo mismo antes de implementarlo. Lo que fue difícil al principio fue la frustración de no tener respuestas inmediatas, pero al final entendí que ese es exactamente el proceso de aprendizaje.

## Autor

- Frontend Mentor - [@hardynsnet](https://www.frontendmentor.io/profile/hardynsnet)