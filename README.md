<div align="center">

# Pokédex Web (Edición Competitiva)

Una Pokédex web rápida y responsive para explorar el mundo Pokémon, con herramientas pensadas para el juego competitivo: estadísticas a nivel 100, efectividades de tipo y cobertura STAB.

[![Ver sitio](https://img.shields.io/badge/Ver_sitio-team--pokedex-E3350D?style=for-the-badge&logo=vercel&logoColor=white)](https://team-pokedex.vercel.app)

![HTML5](https://img.shields.io/badge/HTML5-0D233A?style=for-the-badge&logo=html5&logoColor=E34F26)
![CSS3](https://img.shields.io/badge/CSS3-0D233A?style=for-the-badge&logo=css3&logoColor=1572B6)
![JavaScript](https://img.shields.io/badge/JavaScript-0D233A?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![PokeAPI](https://img.shields.io/badge/PokeAPI-0D233A?style=for-the-badge&logo=pokemon&logoColor=FFCB05)

</div>

---

## Vista Previa (Capturas de Pantalla)

### Menú Principal
Todo a la vista en una sola pantalla: un buscador único por nombre o número, los 18 tipos como fichas con su logotipo oficial y la Pokéball para atrapar un Pokémon al azar.
![Menú principal](assets/screenshot_main.png)

### Buscador con Autocompletado
Sugerencias en tiempo real con el número de la Pokédex y la miniatura de cada Pokémon. Funciona escribiendo el nombre o el número.
![Autocompletado](assets/screenshot_autocomplete.png)

### Explorar por Tipo
Se eligen uno o dos tipos y la Pokédex muestra todos los Pokémon de esa combinación. Cada ficha toma el color de su tipo al seleccionarla.
![Explorar por tipo](assets/screenshot_type_select.png)

### Detalle - Resumen (Normal y Shiny)
La ficha de cada Pokémon muestra su arte oficial en alta definición, con un botón para alternar al instante entre la versión normal y la shiny, además de su descripción, región, peso, altura y habilidades.
![Resumen](assets/screenshot_modal_resumen.png)

### Detalle - Estadísticas a Nivel 100
Desglose de las estadísticas base, el total (BST) y los valores mínimo y máximo que cada estadística puede alcanzar a nivel 100.
![Estadísticas](assets/screenshot_modal_stats.png)

### Detalle - Efectividades y Cobertura STAB
Daño recibido según la combinación de tipos (4x, 2x, 0.5x, 0.25x, 0x) y, por cada tipo del Pokémon, a qué tipos hacen daño súper eficaz sus ataques STAB.
![Efectividades](assets/screenshot_modal_effectiveness.png)

---

## Características Principales

### Búsqueda
*   **Buscador único**: Un solo campo para nombre o número (1-1010). Si el número no es válido, lo avisa debajo del campo.
*   **Autocompletado**: Hasta 8 sugerencias con miniatura y número; se navega con las flechas y Enter.
*   **Explorar por tipo**: Las 18 fichas de tipo con su logotipo y su color. Se combinan hasta dos tipos.
*   **Pokémon al azar**: Una Pokéball hecha con CSS que se tambalea al pasar el cursor y gira al lanzarla antes de mostrar un Pokémon al azar.

### Detalle del Pokémon
*   **Resumen**: Descripción oficial en español, región de origen, peso, altura y habilidades, con el cambio a shiny.
*   **Estadísticas**: Barras por estadística, total base (BST) y rangos a nivel 100: el mínimo (naturaleza desfavorable, 0 IVs y 0 EVs) y el máximo (naturaleza favorable, 31 IVs y 252 EVs).
*   **Efectividades**: Multiplicadores defensivos combinando los dos tipos y cobertura ofensiva STAB separada por cada tipo.
*   **Tipos en español**: Todas las medallas de tipo muestran su nombre en español y su logotipo.

---

## Tecnologías

*   **HTML5, CSS3 y JavaScript (ES6+)**, sin frameworks ni dependencias.
*   **[PokeAPI](https://pokeapi.co/)** para los datos de cada Pokémon.
*   **[Íconos de tipo en SVG](https://github.com/duiker101/pokemon-type-svg-icons)** para los logotipos de cada tipo.

---

## Estructura del Proyecto

```
team_pokedex/
├── assets/          # Capturas de pantalla del README
├── index.html       # Estructura de la página
├── styles.css       # Estilos y diseño responsive
├── script.js        # Búsquedas, consumo de la PokeAPI y cálculos de tipos y estadísticas
└── README.md
```

---

## Uso Local

Abre `index.html` en el navegador. Si prefieres un servidor local:

```bash
npx serve -p 8000
```

y entra a [http://localhost:8000](http://localhost:8000).

---

## Autor

Desarrollado por **Sneider Araque**.

[![GitHub](https://img.shields.io/badge/GitHub-Sneider22-0D233A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sneider22)
