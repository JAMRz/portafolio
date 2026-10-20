# Portafolio de Jose Alonso Martinez Reyes

Este es mi portafolio personal como Junior Backend Developer. Lo construi para mostrar de forma sencilla quien soy, que tecnologias uso, algunos proyectos, certificaciones y mis enlaces de contacto.

La idea del sitio no es ser una landing demasiado cargada, sino una presentacion clara: que alguien pueda entrar, entender mi perfil rapido y revisar mi trabajo sin tener que buscar demasiado.

## Stack

- Astro
- Tailwind CSS
- JavaScript / TypeScript
- GitHub Pages para el despliegue

## Secciones del sitio

- Inicio: presentacion rapida y foto de perfil.
- Sobre mi: resumen de mi enfoque como desarrollador backend.
- Habilidades: tecnologias que manejo o estoy fortaleciendo.
- Proyectos: trabajos publicados o repositorios relevantes.
- Certificaciones: cursos y certificados, con vista ampliada de imagen.
- Contacto: GitHub y LinkedIn.

## Estructura principal

```text
src/
  components/
    About.astro
    Certifications.astro
    Contact.astro
    Footer.astro
    Header.astro
    Hero.astro
    Projects.astro
    Skills.astro
  layouts/
    Layout.astro
  pages/
    index.astro
  styles/
    global.css
public/
  CNAME
  favicon.svg
  profile.jpg
```

La mayor parte del contenido esta dentro de los componentes de `src/components`. Si quiero cambiar un proyecto, una certificacion o un link, normalmente solo necesito editar el componente correspondiente.

## Comandos

Instalar dependencias:

```sh
npm install
```

Levantar el sitio en local:

```sh
npm run dev
```

Generar la version de produccion:

```sh
npm run build
```

Previsualizar el build:

```sh
npm run preview
```

## Despliegue

El sitio esta preparado para publicarse en GitHub Pages con el dominio:

```text
josealonsomartinezreyes.dev
```

La configuracion importante esta en:

- `astro.config.mjs`: define el `site` del portafolio.
- `public/CNAME`: indica el dominio personalizado para GitHub Pages.
- `.github/workflows/deploy.yml`: automatiza el build y despliegue cuando se hace push a `main`.

Para que el dominio funcione, en el proveedor DNS deben apuntarse los registros del dominio raiz a GitHub Pages. Tambien es recomendable configurar `www` como CNAME hacia el dominio de GitHub Pages del usuario.

## Notas personales

Este proyecto tambien me sirve para practicar frontend con Astro y Tailwind, cuidando que el diseno sea limpio, responsive y facil de mantener. Mi enfoque principal sigue siendo backend, pero quiero que el portafolio refleje mejor el trabajo que hago y como pienso los sistemas.
