# Sarase

> ⚠️ Estado: ***FINALIZADO*** Versión académica

Sitio web informativo de Sarase, una propuesta de aplicación de atención médica para poblaciones vulnerables en el marco de las ciudades inteligentes, hecho con HTML y CSS.

## El problema

El proyecto del curso pedía proponer, en equipo, una solución tecnológica con enfoque social para una ciudad inteligente, sustentar su modelo de negocio con un modelo Canvas y presentarla en una página web.

## La propuesta

Sarase es una aplicación pensada para atender emergencias y servicios de salud de forma remota y presencial. El sitio la presenta en cinco páginas:

- **Inicio:** la propuesta y el modelo Canvas.
- **Sobre nosotros:** qué es Sarase y quiénes la proponen.
- **Servicios:** emergencias, atención personalizada (chat de voz con un centro de salud y chat de texto), medicamentos, bienestar y una tienda de dispositivos.
- **Descarga:** una versión para usuarios y otra para centros y personal de salud.
- **Testimonios:** opiniones sobre la propuesta.

## Material del proyecto

- **Prototipo de la aplicación:** [Marvel](https://marvelapp.com/prototype/i1f87d1)

## Tecnologías

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=flat-square&logo=jquery&logoColor=white) ![Nicepage](https://img.shields.io/badge/Nicepage-555555?style=flat-square)

## Estructura del proyecto

```
Sarase-INSI/
├── index.html                  ← inicio: la propuesta y el modelo Canvas
├── pages/
│   ├── sobre-nosotros.html
│   ├── servicios.html
│   ├── descarga.html
│   └── testimonios.html
├── assets/
│   ├── css/                    ← un estilo por página
│   ├── images/
│   └── vendor/                 ← nicepage.css, nicepage.js y jquery.js
├── .gitignore
└── LICENSE
```

## Requisitos

Un navegador web. No necesita servidor ni dependencias.

## Ejecución

```bash
git clone https://github.com/JuanGuayazanC/Sarase-INSI.git
cd Sarase-INSI
```

Abre `index.html` en el navegador y recorre las secciones desde el menú.

## Cómo se usa

El sitio es solo informativo: los botones de descarga y los formularios no están conectados a nada.

## Pruebas

El repositorio no incluye pruebas; el sitio se revisa navegando entre las páginas.

## Estado y limitaciones conocidas

- La aplicación quedó como prototipo navegable en Marvel, sin funcionalidad real.
- El diseño parte de plantillas de Nicepage, de donde vienen los archivos de `assets/vendor/`.

## Autores

JENNIFER XIOMARA BARAJAS OLIVEROS y OSWALDO CASTILLO NAVETTY  
* JUAN MANUEL CASTILLO CORREDOR · diseño de la aplicación para el personal de salud
* CRISTIAN FELIPE CASTILLO GUARDIA
* [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC) · diseño de la página web
* DIEGO ALEJANDRO MONTES BONILLA · diseño de la aplicación para el personal de salud

Introducción a la Ingeniería de Sistemas (INSI-2 LEC)  
Decanatura de Ingeniería de Sistemas (ISIS)  
Ingeniería de Sistemas  
Escuela Colombiana de Ingeniería Julio Garavito  
2022-1  

## Estadísticas del repositorio

![Tamaño del código](https://img.shields.io/github/languages/code-size/JuanGuayazanC/Sarase-INSI?style=flat-square&label=tama%C3%B1o%20del%20c%C3%B3digo)

## Licencia

El código se distribuye bajo la licencia MIT. Ver [LICENSE](LICENSE).
