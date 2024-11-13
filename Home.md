# Bitácora de la asignatura de Mecatrónica
## Índice

- [L2: Clase Markdown.](#l2-clase-markdown)
  + [1. Encabezados](#1-encabezados)
  + [2. Énfasis](#2-énfasis)
  + [3. Listas](#3-listas)
  + [4. Enlaces](#4-enlaces)
  + [5. Imágenes](#5-imágenes)
  + [6. Citas](#6-citas)
  + [7. Código](#7-código)
  + [8. Tablas](#8-tablas)
  + [9. Separadores](#9-separadores)
  + [10. Listas de Tareas](#10-listas-de-tareas)
  + [11. Creación de Diagramas](#11-creación-de-diagramas)
  + [12. Creación de Mapas](#12-creación-de-mapas)
  + [13. Crear Modelos 3D en Formato STL](#13-crear-modelos-3d-en-formato-stl)
  + [14. Escritura de Expresiones Matemáticas en Markdown](#14-escritura-de-expresiones-matemáticas-en-markdown)
- [L3-4: Clase Diseño 2D. Inkscape.](#l3-4-clase-diseño-2d-inkscape)
  + [Reto 1: Dibuja un Robot con rectángulos](#reto-1-dibuja-un-robot-con-rectángulos)
  + [Reto 2: Cadena de eslabones rectangulares](#reto-2-cadena-de-eslabones-rectangulares)
  + [Reto 3: Cadena de eslabones redondeados y sin relleno](#reto-3-cadena-de-eslabones-redondeados-y-sin-relleno)
  + [Reto 4: Objetos con círculos y sus variantes](#reto-4-objetos-con-círculos-y-sus-variantes)
  + [Reto 5: Mosaico de figuras geométricas](#reto-5-mosaico-de-figuras-geométricas)
  + [Reto 6: Dibuja una margarita](#reto-6-dibuja-una-margarita)
  + [Reto 7: Objetos con curvas](#reto-7-objetos-con-curvas)
  + [Reto 8: Noche estrellada](#reto-8-noche-estrellada)
  + [Reto 9: Teselación de plano](#reto-9-teselación-de-plano)
- [L5: Técnicas de diseño 2D](#l5-técnicas-de-diseño-2d)
- [L6: Diseño 3D. FreeCAD](#l6-7-diseño-3d-freecad)
  + [Reto 1: Vistas](#reto-1-vistas)
  + [Reto 2: Traslaciones y rotaciones](#reto-2-traslaciones-y-rotaciones)
  + [Reto 3: Pieza de mecano](#reto-3-pieza-de-mecano)
  + [Reto 4: Portapendrives](#reto-4-portapendrives)
  + [Reto 5: Castillo](#reto-5-castillo)
  + [Reto 6: Anillo osito](#reto-6-anillo-osito)
  + [Reto 7: Anillo diablillo](#reto-7-anillo-diablillo)
  + [Reto 8: Pieza retro: Marcianito del space invaders](#reto-8-pieza-retro-marcianito-del-space-invaders)
- [L7: Diseño 3D. Croquis](#l7-diseño-3d-croquis)
  + [Reto 1: Moneda Corazón SVG](#reto-1-moneda-corazón-svg)
  + [Reto 2: Cabeza de robot](#reto-2-cabeza-de-robot)
  + [Reto 3: Pieza de mecano](#reto-3-pieza-de-mecano)
  + [Reto 4: Soporte para móvil](#reto-4-soporte-para-móvil)
  + [Reto 5: Ficha](#reto-5-ficha)
  + [Reto 6: Tope con tornillo y tuerca](#reto-6-tope-con-tornillo-y-tuerca)

## L2: Clase Markdown.
Markdown es un lenguaje de marcado ligero que facilita la escritura de texto formateado utilizando una sintaxis simple y legible. A continuación, se presenta un resumen de la sintaxis de escritura y formato básicos en Markdown.

### 1. Encabezados
Los encabezados se crean utilizando el símbolo `#`. La cantidad de `#` indica el nivel del encabezado (de 1 a 6).

```markdown
# Encabezado 1
## Encabezado 2
### Encabezado 3
#### Encabezado 4
##### Encabezado 5
###### Encabezado 6
```

### 2. Énfasis
Para aplicar **negrita** o *cursiva* al texto:

- **Negrita**: Rodear el texto con dos asteriscos (`**texto**`) o guiones bajos (`__texto__`).
- *Cursiva*: Rodear el texto con un asterisco (`*texto*`) o guión bajo (`_texto_`).

```markdown
Este texto es **negrita** y este es *cursiva*.
```

### 3. Listas
#### 3.1. Listas no ordenadas
Usa asteriscos (`*`), guiones (`-`), o signos más (`+`) para crear listas no ordenadas.

```markdown
- Elemento 1
- Elemento 2
  - Sub-elemento 1
  - Sub-elemento 2
```

#### 3.2. Listas ordenadas
Usa números seguidos de un punto para crear listas ordenadas.

```markdown
1. Primer elemento
2. Segundo elemento
   1. Sub-elemento 1
   2. Sub-elemento 2
```

### 4. Enlaces
Para insertar enlaces, utiliza corchetes `[]` para el texto visible y paréntesis `()` para la URL.

```markdown
[Texto del enlace](https://ejemplo.com)
```

### 5. Imágenes
La sintaxis es similar a los enlaces, pero con un signo de exclamación `!` al principio.

```markdown
![Texto alternativo](https://ruta-de-la-imagen.com/imagen.jpg)
```

### 6. Citas
Se puede crear una cita usando el símbolo `>` al principio de una línea.

```markdown
> Esta es una cita.
```

### 7. Código
Para mostrar código en línea, usa una sola comilla invertida \` (backtick) alrededor del código. Para bloques de código, usa tres comillas invertidas \`\`\`.

```markdown
`Código en línea`

```

### 8. Tablas
Para crear tablas, usa tuberías (`|`) para separar las columnas y guiones (`-`) para definir los encabezados.

```markdown
| Encabezado 1 | Encabezado 2 |
|--------------|--------------|
| Fila 1 Col 1 | Fila 1 Col 2 |
| Fila 2 Col 1 | Fila 2 Col 2 |
```

### 9. Separadores
Para agregar una línea horizontal, usa tres guiones (`---`), asteriscos (`***`) o guiones bajos (`___`).

```markdown
---
```

### 10. Listas de Tareas
Puedes crear listas de tareas usando corchetes `[ ]` para casillas vacías y `[x]` para tareas completadas.

```markdown
- [ ] Tarea pendiente
- [x] Tarea completada
```

### 11. Creación de Diagramas
Markdown no tiene soporte nativo para diagramas, pero se puede integrar con otras herramientas como [Mermaid](https://mermaid-js.github.io/) o [Graphviz](https://graphviz.org/), que permiten crear diagramas dentro de archivos Markdown. A continuación, te muestro un ejemplo con **Mermaid**.
Para crear un diagrama con **Mermaid**, primero debes asegurarte de que la plataforma que usas (como GitHub, VSCode o algún otro visualizador Markdown) soporte esta funcionalidad.
Tipos de Diagramas en Mermaid:
- **Gráficos de flujo**:
    ```mermaid
    graph TD;
        A-->B;
        A-->C;
        B-->D;
        C-->D;
    ```
  
- **Diagramas de Gantt**:
    ```mermaid
    gantt
        dateFormat  YYYY-MM-DD
        title Diagrama de Gantt Ejemplo
        section Sección 1
        Tarea A :a1, 2024-10-01, 3d
        Tarea B :after a1, 5d
    ```

### 12. Creación de Mapas

Markdown, por sí solo, no tiene soporte nativo para la creación de mapas. Sin embargo, puedes integrar mapas utilizando bibliotecas externas, APIs, o complementos en plataformas específicas. A continuación, te muestro algunas formas de incorporar mapas en Markdown.

#### 1. Mapas con **GeoJSON**

GeoJSON es un formato basado en JSON (JavaScript Object Notation) que se utiliza para representar datos geográficos. Permite describir objetos espaciales como puntos, líneas, polígonos, y sus atributos asociados. Es ampliamente compatible con muchas plataformas y bibliotecas de mapas, como Leaflet, Mapbox, y D3.js.

```geojson
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "id": 1,
      "properties": {
        "name": "New York (Manhattan)"
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [-73.926678, 40.876916],
            [-73.906422, 40.872244],
            [-73.933544, 40.833550],
            [-73.927708, 40.802631],
            [-73.913288, 40.796394],
            [-73.978176, 40.711610],
            [-74.015942, 40.701720],
            [-74.008045, 40.753235],
            [-73.926678, 40.876916]
          ]
        ]
      }
    }
  ]
}
```

#### 2. Mapas con TopoJSON

TopoJSON es una extensión de GeoJSON que almacena datos geoespaciales de manera más eficiente. La principal diferencia con GeoJSON es que TopoJSON representa la topología, es decir, en lugar de duplicar coordenadas para cada entidad geográfica, comparte las aristas comunes entre polígonos adyacentes. Esto reduce significativamente el tamaño del archivo, especialmente cuando se trata de grandes conjuntos de datos.

```topojson
{
  "type": "Topology",
  "objects": {
    "example": {
      "type": "GeometryCollection",
      "geometries": [
        {
          "type": "Point",
          "properties": {"city": "London"},
          "coordinates": [-0.1278, 51.5074]
        },
        {
          "type": "Point",
          "properties": {"city": "Paris"},
          "coordinates": [2.3522, 48.8566]
        },
        {
          "type": "Point",
          "properties": {"city": "Rome"},
          "coordinates": [12.4964, 41.9028]
        },
        {
          "type": "Point",
          "properties": {"city": "Madrid"},
          "coordinates": [-3.7038, 40.4168]
        },
        {
          "type": "LineString",
          "properties": {"name": "Route"},
          "arcs": [0]
        }
      ]
    }
  },
  "arcs": [
    [[-0.1278, 51.5074], [2.3522, 48.8566], [12.4964, 41.9028], [-3.7038, 40.4168]]
  ]
}
```

### 13. Crear Modelos 3D en Formato STL

Para crear un modelo 3D en formato STL, es importante entender que STL es un formato utilizado en impresión 3D que representa superficies de objetos tridimensionales usando una colección de triángulos.

#### 1. Ejemplo de Código para Crear un Cubo

```stl
solid cube
  facet normal 0 0 0
    outer loop
      vertex 0 0 0
      vertex 1 0 0
      vertex 1 1 0
    endloop
  endfacet
  facet normal 0 0 0
    outer loop
      vertex 0 0 0
      vertex 1 1 0
      vertex 0 1 0
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 0 1
      vertex 1 0 1
      vertex 1 1 1
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 0 1
      vertex 1 1 1
      vertex 0 1 1
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 1 0 0
      vertex 1 1 0
      vertex 1 1 1
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 1 0 0
      vertex 1 1 1
      vertex 1 0 1
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 0 0 0
      vertex 0 1 0
      vertex 0 1 1
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 0 0 0
      vertex 0 1 1
      vertex 0 0 1
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 0 1 0
      vertex 1 1 0
      vertex 1 1 1
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 0 1 0
      vertex 1 1 1
      vertex 0 1 1
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 0 0 0
      vertex 1 0 0
      vertex 1 0 1
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 0 0 0
      vertex 1 0 1
      vertex 0 0 1
    endloop
  endfacet
endsolid cube
```

#### 2. Ejemplo de Código para Crear una Pirámide
```stl
solid pyramid
  facet normal 0 0 0
    outer loop
      vertex 0 0 0
      vertex 1 0 0
      vertex 0.5 0.5 1  // Vértice superior
    endloop
  endfacet
  facet normal 0 0 0
    outer loop
      vertex 1 0 0
      vertex 1 1 0
      vertex 0.5 0.5 1
    endloop
  endfacet
  facet normal 0 0 0
    outer loop
      vertex 1 1 0
      vertex 0 1 0
      vertex 0.5 0.5 1
    endloop
  endfacet
  facet normal 0 0 0
    outer loop
      vertex 0 1 0
      vertex 0 0 0
      vertex 0.5 0.5 1
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 0 0 0
      vertex 1 0 0
      vertex 1 1 0
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 0 0 0
      vertex 1 1 0
      vertex 0 1 0
    endloop
  endfacet
endsolid pyramid
```

#### 3. Ejemplo de Código para Crear un Prisma Rectangular
```stl
solid rectangular_prism
  facet normal 0 0 0
    outer loop
      vertex 0 0 0
      vertex 1 0 0
      vertex 1 2 0
    endloop
  endfacet
  facet normal 0 0 0
    outer loop
      vertex 0 0 0
      vertex 1 2 0
      vertex 0 2 0
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 0 1
      vertex 1 0 1
      vertex 1 2 1
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 0 1
      vertex 1 2 1
      vertex 0 2 1
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 1 0 0
      vertex 1 2 0
      vertex 1 2 1
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 1 0 0
      vertex 1 2 1
      vertex 1 0 1
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 0 0 0
      vertex 0 2 0
      vertex 0 2 1
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 0 0 0
      vertex 0 2 1
      vertex 0 0 1
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 0 2 0
      vertex 1 2 0
      vertex 1 2 1
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 0 2 0
      vertex 1 2 1
      vertex 0 2 1
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 0 0 0
      vertex 1 0 0
      vertex 1 0 1
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 0 0 0
      vertex 1 0 1
      vertex 0 0 1
    endloop
  endfacet
endsolid rectangular_prism
```

### 14. Escritura de Expresiones Matemáticas en Markdown

Markdown estándar no incluye soporte nativo para fórmulas matemáticas, pero puedes usar **LaTeX** para escribir expresiones matemáticas en plataformas que lo soporten, como GitHub, Jupyter Notebooks o algunas implementaciones de Markdown.

#### Expresiones Matemáticas en Línea

Para escribir expresiones matemáticas en línea, rodea la fórmula con un solo signo de dólar `$`. Ejemplo:

```markdown
Este es un ejemplo de una fórmula en línea: $E = mc^2$
```

Esto generará: `E = mc^2`

#### Expresiones Matemáticas en Bloque

Para escribir ecuaciones en formato de bloque, usa dos signos de dólar `$$`. Ejemplo:

```markdown
$$
\int_{a}^{b} f(x)\, dx = F(b) - F(a)
$$
```

Esto generará:

$$
\int_{a}^{b} f(x)\, dx = F(b) - F(a)
$$

## L3-4: Clase Diseño 2D. Inkscape.
### Reto 1: Dibuja un Robot con rectángulos

<div align="center">
  <img src="https://github.com/user-attachments/assets/93e5bf51-97ca-4c4f-9cf1-3d06ed22876d" alt="EVA" width="400"/>
  <img src="https://github.com/user-attachments/assets/a2bee08c-6064-4967-ab0c-b29ab6ecac43" alt="Wall-e" width="400"/>
</div>

### Reto 2: Cadena de eslabones rectangulares

<div align="center">
  <img src="https://github.com/user-attachments/assets/b1cf2435-ab2c-4fdb-97c6-2b4e2f86bf4d" alt="Cadena de eslabones rectangulares" width="400"/>
</div>

### Reto 3: Cadena de eslabones redondeados y sin relleno

<div align="center">
  <img src="https://github.com/user-attachments/assets/11b418c6-0ba6-421f-a970-aa39a7f6ad72" alt="Cadena de eslabones redondeados y sin relleno" width="400"/>
</div>

### Reto 4: Objetos con círculos y sus variantes

<div align="center">
  <img src="https://github.com/user-attachments/assets/0f29f8af-7da4-47d1-92db-bd48ef6fd87c" alt="Objetos con círculos y sus variantes" width="400"/>
</div>

### Reto 5: Mosaico de figuras geométricas

<div align="center">
  <img src="https://github.com/user-attachments/assets/770652aa-989e-4bc9-9a90-c5687f14dc84" alt="Mosaicos de figuras geométricas" width="400"/>
</div>

### Reto 6: Dibuja una margarita

<div align="center">
  <img src="https://github.com/user-attachments/assets/42818c14-bba3-49ca-a2f6-5b33451ccbbc" alt="Dibuja una margarita" width="400"/>
</div>

### Reto 7: Objetos con curvas

<div align="center">
  <img src="https://github.com/user-attachments/assets/e983a7df-2bd1-41d8-8c4d-9aa20a0b0204" alt="Objetos con curvas" width="400"/>
</div>

### Reto 8: Noche estrellada

<div align="center">
  <img src="https://github.com/user-attachments/assets/95391ed7-b8f1-4c13-bbd8-604ae541c75c" alt="Noche estrellada" width="600"/>
</div>

### Reto 9: Teselación de plano

<div align="center">
  <img src="https://github.com/user-attachments/assets/6d98b41f-45ef-44b4-b0f3-bf4e518d855e" alt="Teselación de plano" width="600"/>
</div>

## L5: Técnicas de diseño 2D

## L6: Diseño 3D. FreeCAD

### Reto 1: Vistas

#### 1. **Abrir vistas adicionales**:
   - Ve al menú superior **"View" (Vista)** y selecciona **"Create new view" (Crear nueva vista)** para abrir dos vistas adicionales.
   - Así tendrás tres ventanas visibles.

#### 2. **Organizar las ventanas**:
   - Ve al menú superior **"Windows" (Ventanas)** y selecciona **"Title" (Título)** para colocar las tres ventanas abiertas a la vez en la pantalla.
   - Arrastra y ajusta cada ventana dentro del espacio de trabajo de FreeCAD para que se acomoden como en la imagen.

#### 3. **Asignar las vistas correctas**:
   - **Vista Frontal**: Selecciona la cara frontal.
   - **Vista Superior**: Selecciona la parte superior del cubo de vistas.
   - **Vista Lateral**: Selecciona el lado derecho del cubo de vistas.

#### 4. **Guardar la disposición**:
   - Si deseas mantener esta disposición para futuros proyectos, puedes guardar la disposición de ventanas desde el menú **"View" -> "Save View State" (Guardar estado de vista)**.

<div align="center">
  <img src="https://github.com/user-attachments/assets/3cda2fd8-4117-4387-b78c-9afa7c2d355d" alt="Imagen 3 Vistas" width="1000"/>
</div>

### Reto 2: Traslaciones y rotaciones

#### Opción 1: Usar la herramienta de **Transformar** desde el menú contextual:
1. **Selecciona el objeto** que deseas mover en la vista 3D o en el árbol de objetos (a la izquierda de la pantalla).
2. Haz **clic derecho** sobre el objeto seleccionado.
3. En el menú desplegable, selecciona **Transformar**. 

Esto abrirá un conjunto de flechas y arcos alrededor del objeto, que te permitirá moverlo en los ejes X, Y, Z (flechas) o rotarlo alrededor de esos ejes (arcos circulares).

#### Opción 2: Usar la herramienta de **Mover** desde el menú "Edit":
1. Selecciona el objeto que quieres mover.
2. Ve al menú superior y selecciona **Edit** (Editar) -> **Placement** (Colocación).

Se abrirá una ventana donde puedes modificar la posición exacta del objeto en los ejes X, Y y Z, así como rotarlo en los tres ejes.

#### Opción 3: Modificar directamente en el panel de propiedades:
1. Selecciona el objeto en el árbol de objetos.
2. Ve al panel de **Data** (Datos) en la parte inferior izquierda de la pantalla.
3. En la propiedad **Placement** (Colocación), haz clic en los tres puntos **[...]** que aparecen a la derecha.

Esto te abrirá una ventana donde puedes ajustar la **Posición** y **Rotación** del objeto manualmente.

<div align="center">
  <img src="https://github.com/user-attachments/assets/c7bf9f11-3189-42ee-8ea0-1f975853fb4a" alt="03-bottle-can-euro" width="400"/>
</div>

### Reto 3: Pieza de mecano

#### Paso 1: Crear los objetos
Asegúrate de que ya tienes los dos objetos que deseas usar:
- El **objeto principal** (del cual se va a sustraer).
- El **objeto que se va a restar** (que será utilizado para hacer el recorte o hueco).

#### Paso 2: Seleccionar los objetos
1. En la vista de árbol (a la izquierda), selecciona **primero el objeto principal (al cual le quieres hacer el recorte)**.
2. Luego, mantén presionada la tecla **Ctrl** y selecciona el **objeto que quieres restar** (el objeto que hará el hueco).

#### Paso 3: Aplicar la operación booleana de diferencia
1. Ve a **Part** (Parte) en el menú superior y selecciona **Boolean** (Booleana).
2. En la ventana de **Boolean**, selecciona la opción **Cut** (Cortar).
   - El primer objeto que seleccionaste (el objeto principal) estará en la sección de "Base" (base).
   - El segundo objeto que seleccionaste (el que será restado) aparecerá en la sección de "Tool" (herramienta).

#### Paso 4: Usar el Módulo **Draft**
1. Cambia al módulo **Draft** desde la lista desplegable de los Workbenchs en la parte superior de la pantalla.
2. Selecciona la herramienta **Dimensión** o **Cota** (el ícono es una flecha doble con dos líneas).
3. En la vista 3D, selecciona los dos puntos entre los cuales quieres mostrar la medida:
   - Haz clic en el primer punto (o vértice).
   - Luego, haz clic en el segundo punto (o vértice) que quieres medir.
4. Mueve el cursor para posicionar la cota en el lugar deseado y haz clic para colocarla.

#### Paso 5: Ajustar la orientación de las cotas en el Módulo **Draft**:

1. Haz clic en la cota (dimensión) que deseas ajustar en el espacio 3D o en la vista de árbol en el panel izquierdo.

2. Modificar las propiedades de la cota:
   - En la parte inferior izquierda, donde dice **Edit** (Editar), busca las propiedades de la cota. 
   - Encuentra la propiedad **"Flip Text"** y cambiar a true.

<div align="center">
  <img src="https://github.com/user-attachments/assets/8fdd4d1f-1df4-45a1-96cc-e78f14d1f6f9" alt="Pieza de mecano" width="800"/>
</div>

### Reto 4: Portapendrives

<div align="center">
  <img src="https://github.com/user-attachments/assets/f104aebb-ca21-4e3a-9891-d8c5c19512ba" alt="Portapendrives" width="800"/>
</div>

### Reto 5: Castillo

<div align="center">
  <img src="https://github.com/user-attachments/assets/e306236b-5d64-4e67-b38c-ebeb928e918b" alt="Castillo de la Reina" width="800"/>
</div>

### Reto 6: Anillo osito

<div align="center">
  <img src="https://github.com/user-attachments/assets/c400a7f7-168c-49dd-83b0-580404bfcb15" alt="Anillo Oso" width="800"/>
</div>

### Reto 7: Anillo diablillo

<div align="center">
  <img src="https://github.com/user-attachments/assets/a6be4ab0-d063-4719-8e86-e99f89844a73" alt="Anillo Diablo" width="800"/>
</div>

### Reto 8: Pieza retro: Marcianito del space invaders

Para cambiar el color de una **cara específica** de un objeto en FreeCAD, puedes usar la opción de **apariencia** en las propiedades del objeto. A continuación te explico cómo hacerlo:

#### Paso 1: Seleccionar el objeto
1. **Selecciona el objeto** en la vista 3D o en el árbol de objetos (en el panel izquierdo).
   
#### Paso 2: Seleccionar la cara específica
1. **Haz clic derecho** sobre el objeto seleccionado en la vista 3D.
2. En el menú desplegable, selecciona **Appearance** (Apariencia).

#### Paso 3: Modificar la apariencia
1. En la ventana emergente de **Apariencia**, busca la sección que te permite cambiar el color de la **Shape Color** (Color de la forma). Sin embargo, esta opción cambia el color de todo el objeto. Para cambiar solo una cara específica, sigue el siguiente paso.

<div align="center">
  <img src="https://github.com/user-attachments/assets/be28024a-d60e-4f8e-9612-1ae8f0a05232" alt="MONEDA" width="800"/>
</div>

## L7: Diseño 3D. Croquis

### Reto 1: Moneda Corazón SVG

### Reto 2: Cabeza de robot

### Reto 3: Pieza de mecano

### Reto 4: Soporte para móvil

### Reto 5: Ficha

### Reto 6: Tope con tornillo y tuerca


# Modelo 3D interactivo

Puedes visualizar el modelo 3D exportado a STL [aquí](/home/lroa/Documents/MECATRONICA/MONEDA.stl).
