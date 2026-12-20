# Mi Proyecto Web

Proyecto web estático desarrollado únicamente con HTML como parte de la Tarea 1 de control de versiones. El objetivo principal es practicar el uso de Git y GitHub: inicialización de repositorios, trabajo con ramas, Pull Requests y documentación con Markdown.

## Índice

- [Instalacion](#instalacion)
- [Estructura](#estructura)
- [Mejoras](#mejoras)
- [Control de versiones](#control-de-versiones)

## Instalacion

Para obtener y visualizar el proyecto en tu equipo:

1. Clona el repositorio:
   ```bash
   git clone https://github.com/Diego-lab24/Modulo-Profesional-Optativo-ASIR.git
   ```
2. Entra en la carpeta del proyecto:
   ```bash
   cd mi-proyecto-web
   ```
3. Abre el archivo `index.html` en cualquier navegador.

## Estructura

```text
mi-proyecto-web/
├── .gitignore       # Excluye la carpeta .vscode/ del control de versiones
├── index.html       # Página principal del sitio web
├── contacto.html    # Página de contacto enlazada desde el menú
└── README.md        # Este archivo de documentación
```

- `index.html`: página principal. Contiene el menú de navegación, el contenido inicial y la tabla con el estado de las mejoras.
- `contacto.html`: página de contacto a la que se accede desde el menú de navegación.
- `.gitignore`: indica a Git qué archivos o carpetas debe ignorar (en este caso, `.vscode/`).
- `README.md`: documentación del proyecto en formato Markdown.

## Mejoras

Las mejoras se han desarrollado en ramas independientes y se han integrado en `main` mediante Pull Requests fusionados con *Create a merge commit*.

1. **Menú de navegación y página de contacto** (rama `feature/menu`): se añadió un menú con dos enlaces (`Inicio` → `index.html` y `Contacto` → `contacto.html`) y se creó el archivo `contacto.html` como destino del segundo enlace.
2. **Tabla de estado de las mejoras** (rama `feature/tabla`): se añadió en `index.html` una tabla con cabecera (`Mejora`, `Rama`, `Estado`) y tres filas de datos que muestran el estado de cada mejora del proyecto.

## Control de versiones

### Utilidad de Git

Git es un sistema de control de versiones distribuido que permite registrar la evolución de un proyecto a lo largo del tiempo. Cada cambio queda guardado en forma de *commit*, de modo que es posible volver a cualquier estado anterior, saber quién hizo qué cambio y cuándo, y trabajar en paralelo sin sobrescribir el trabajo de otras personas.

### Diferencia entre Git y GitHub

Git es la herramienta local que se instala en el ordenador y que gestiona el historial de versiones. GitHub es un servicio en la nube que aloja repositorios Git y añade funcionalidades de colaboración: Pull Requests, revisiones de código, gestión de incidencias, permisos, etc. Es decir, Git es el sistema de control de versiones; GitHub es una plataforma que lo usa.

### Ventajas de trabajar con ramas

Trabajar con ramas permite desarrollar cada cambio de forma aislada sin tocar la rama principal (`main`). Así, `main` permanece siempre estable y solo se actualiza cuando una mejora está terminada y revisada. Las ramas también facilitan la revisión mediante Pull Requests, permiten descartar experimentos sin afectar al proyecto y hacen más sencillo el trabajo en equipo.