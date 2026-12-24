# Backlog

Lista única de features desde el 2026-12-24. Una feature, una rama y un PR a `develop` ([flujo](workflow.md)). El orden es el recomendado; lo decide el usuario. Los backlogs de `versiones/` quedan como historial.

## En curso
- **Corte 0.2.3**: ensayo de instaladores y publicación ([detalle](versiones/0.2.3.2/backlog.md)). Hasta que se publique no se fusiona nada en `develop`.

## Pendientes

### Imagen
Decidido por el usuario el 2026-12-24.
1. **Logo nuevo** «3B · Aro» (las dos «O» son un aro con un shuriken rojo) en el encabezado, la pantalla de espera, Acerca de, la bienvenida y la pantalla de error. El emblema SK sigue como icono de la app.
2. **Marca de agua** de los videos con la versión mínima del logo, en un color, y en la muestra del diálogo de exportar.
3. **README e INSTALAR al día**: aún dicen que no hay ninguna versión publicada.
4. **Color y títulos**: menos rojo para que destaque; más carácter en los títulos grandes.
5. **Motivo del shuriken** en portadas sin imagen, separadores y pantallas vacías.
6. **Movimiento**: barrido del logo al arrancar y shuriken como indicador de carga, con «reducir movimiento».
7. **Imagen del instalador de Mac, botones de descarga y GitHub.**
8. **Material para YouTube**, por confirmar.

### Plataforma y publicación
Decidido por el usuario el 2026-12-23 y 24, para después de la 0.2.3.
- Retirar el canal de compilaciones de desarrollo.
- Retirar Linux como sistema soportado, conservando una máquina para las pruebas del CI.
- Publicar los mismos instaladores que se prueban, certificados de procedencia y Dependabot.
- E2E críticos en Windows y macOS.
- Ajustes en GitHub (usuario): exigir `CI listo` en `main` y `develop`, y proteger `develop`.

### Arreglos y dudas anteriores
- Un aviso puede tapar botones en ventanas bajas ([0.2.3.2](versiones/0.2.3.2/backlog.md)).
- Botón «Abrir la carpeta de registros», pruebas intermitentes, guías sin ejecutar y preguntas abiertas: [0.2.3.1](versiones/0.2.3.1/backlog.md).

## Hecho desde el último corte
- Flujo de trabajo por features.
