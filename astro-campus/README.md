# Astro Campus

Proyecto desarrollado para la materia **Programación y Plataformas Web** utilizando **Astro** como framework moderno para desarrollo web.

---

# Descripción del Proyecto

**Astro Campus** es un proyecto incremental cuyo objetivo es aprender el framework Astro paso a paso.  

Cada práctica añade nuevas funcionalidades sin romper lo anterior, construyendo progresivamente un portal web funcional.

---

# Tecnologías Utilizadas

- Astro
- TypeScript
- Node.js
- pnpm
- HTML
- CSS

---

# Práctica 01 — Instalación y Configuración

## Objetivo

Crear y configurar el proyecto base con Astro y verificar que el entorno de desarrollo funciona correctamente.

---

## Funcionalidades realizadas

- Instalación de Astro CLI
- Creación del proyecto `astro-campus`
- Configuración de TypeScript (strict)
- Configuración de `astro.config.mjs`
- Ejecución del servidor local
- Build de producción
- Verificación del entorno
----

## Estructura inicial

📁 astro-campus  
├── public  
│   └── favicon.svg  
├── src  
│   └── pages  
│       └── index.astro  
├── astro.config.mjs  
├── package.json  
├── tsconfig.json  
└── pnpm-lock.yaml  


### Comandos utilizados

pnpm create astro@latest
pnpm astro info
pnpm dev
pnpm build
pnpm preview

### Evidencias Práctica 01
Las capturas se encuentran en la carpeta:

assets/

### Instalación del proyecto
![Instalación](assets/01-instalacion.png)

### Información del entorno
![Astro Info](assets/01-astro-info.png)

### Sitio en localhost
![Localhost](assets/01-localhost.png)

### Build de producción
![Build](assets/01-build.png)

### Validaciones

✔ Node.js instalado correctamente

✔ pnpm funcionando

✔ Proyecto creado correctamente

✔ pnpm dev ejecuta sin errores

✔ Sitio visible en http://localhost:4321

✔ pnpm build genera la carpeta dist/

--- 

# Práctica 02 — Fundamentos de Astro

### Objetivo
Aprender la estructura de archivos .astro, uso de componentes, props y renderizado dinámico.

---

### Funcionalidades realizadas

Creación del componente RecursoCard.astro

Uso de props tipados

Renderizado dinámico con .map()

Página about.astro

Navegación entre páginas

Renderizado condicional

Estilos encapsulados por componente

---

### Estructura del proyecto

📁 src  
├── components  
│   └── RecursoCard.astro  
└── pages  
    ├── index.astro  
    └── about.astro  

--- 

### Conceptos aplicados

Frontmatter en Astro

Componentes reutilizables

Props tipados con TypeScript

Renderizado dinámico

Renderizado condicional

Estilos encapsulados

---

### Evidencias Práctica 02
Las capturas se encuentran en la carpeta:

assets/

### Página principal
![Home](assets/02-home.png)

### Página About
![About](assets/02-about.png)

### Validación del proyecto
![Check](assets/02-check.png)

---

### Validaciones

✔ Componente RecursoCard creado correctamente

✔ Props tipados funcionando

✔ Página principal renderiza recursos

✔ Página /about accesible

✔ pnpm astro check sin errores

✔ Renderizado condicional funcionando

---

### Ejecución del Proyecto
Instalar dependencias

pnpm install


Ejecutar en desarrollo

pnpm dev


Verificar errores

pnpm astro check


Build de producción

pnpm build
pnpm preview

---

### Carpeta de Evidencias
Todas las capturas se encuentran en:

assets/


--- 
### Estado del Proyecto

✅ Práctica 01 completada

✅ Práctica 02 completada

---

## 👩‍💻 Autor

- **Nombre:** Cristina Loja  
- **Correo:** clojap1@est.ups.edu.ec
 