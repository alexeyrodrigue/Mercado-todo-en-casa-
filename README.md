# Mercado Todo en Casa

Proyecto de un negocio familiar. La única descripción presente en el repositorio antes de esta documentación era «Negocio familiar»; el alcance concreto y las funcionalidades del producto todavía no están definidos.

## Estado actual

Este repositorio es actualmente solo documentación. No contiene una aplicación, una página web, dependencias, pruebas ni instrucciones de ejecución. Consulta [PROJECT_STATUS.md](PROJECT_STATUS.md) para ver el inventario, las limitaciones y los próximos pasos.

## Estructura

```text
.
├── README.md          # Descripción del proyecto y guía de trabajo
└── PROJECT_STATUS.md  # Inventario y estado conocido del proyecto
```

## Requisitos y ejecución

No se necesitan herramientas ni dependencias para leer o editar estos documentos. No existe actualmente un comando para iniciar la aplicación porque todavía no hay una aplicación en el repositorio.

## Actualizar el proyecto

1. Obtén la última versión de la rama principal (`main`) con `git pull`.
2. Edita la documentación o el código dentro del alcance acordado y conserva los archivos existentes que no sea necesario cambiar.
3. Antes de proponer cambios, revisa el árbol y los archivos relevantes, y actualiza `PROJECT_STATUS.md` si cambia el estado del proyecto.
4. Cuando existan archivos ejecutables, sigue los comandos de instalación, ejecución y pruebas que se documenten junto con esa implementación.
5. Revisa los cambios con `git diff`, crea un commit descriptivo y súbelo a la rama autorizada.

## Cloudflare Pages

El repositorio **no está listo para publicar una página web**: no contiene `index.html`, recursos estáticos, código de aplicación, un comando de compilación ni una carpeta de salida. No hay un despliegue existente que se pueda verificar.

Cloudflare Pages podrá usarse cuando se incorpore una página o aplicación. Para una web estática sin compilación, la configuración tendrá que apuntar a la raíz del proyecto y a la carpeta que contenga `index.html`; si se introduce un framework, habrá que documentar su comando de compilación y directorio de salida. No se han añadido archivos de despliegue porque eso implicaría crear una página todavía inexistente.

## Configuración y variables

No se encontraron variables de entorno ni configuración de aplicación en el estado actual. No se requieren variables para estos documentos. Si más adelante se añaden, documenta sus nombres y propósito aquí, sin incluir valores secretos, tokens, contraseñas ni credenciales.

## Trabajo futuro con ChatGPT

Antes de cada cambio, comparte el objetivo concreto y los criterios de aceptación. Mantén los cambios limitados a ese objetivo, conserva el comportamiento y diseño existentes, y no añadas funcionalidades sin confirmación. Usa `PROJECT_STATUS.md` como referencia del estado observado y actualízalo después de cambios que alteren ese estado.
