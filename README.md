# POCmram con POCcore

**POCmram te permite ver cuánta memoria usa tu PC y ajustar la memoria virtual de Windows.** Si se te llena la RAM al jugar, editar video o renderizar, puedes consultar el uso de RAM y VRAM y decidir cuánto espacio del disco dedicar al archivo de paginación.

[**Descargar POCmram para Windows x64 (ZIP)**](https://github.com/GarrasDePantera/POCmram/releases/latest/download/POCmram-Windows-x64.zip) · [Ver versiones](https://github.com/GarrasDePantera/POCmram/releases)

## Novedades de la versión 1.1.0

Abre **Guía rápida** para elegir un modo según tu tarea. En **POCcore** ahora puedes arrastrar dos archivos para compararlos o usar `--compare` desde un script. La app también busca actualizaciones mientras está en la bandeja.

Si ya tienes la versión 1.0.0, abre la ventana y pulsa **Actualizar**. Para una instalación nueva usa el ZIP de Windows.

[Notas de la versión](https://github.com/GarrasDePantera/POCmram/releases/tag/v1.1.0) · [Código fuente de la app e instrucciones de compilación](https://github.com/GarrasDePantera/POCmram/releases/download/v1.1.0/POCmram-fuentes-1.1.0.zip)

## Qué puedes hacer

- **Ver** el uso de RAM y memoria gráfica, y consultar qué aplicaciones utilizan la GPU.
- **Ajustar la memoria virtual** para que Windows tenga más margen cuando escasea la RAM física. El disco es más lento que la RAM.
- **Reservar RAM o espacio en disco para la GPU** en aplicaciones que se conecten a POCmram. El modo Mixto permite ajustar por separado la paginación de Windows y la reserva en disco para la GPU.
- **Comparar archivos con POCcore** para comprobar, por ejemplo, si una copia en un pendrive es idéntica al original. Elige CPU, GPU o ambas y ajusta el reparto del trabajo.

Las reservas para GPU requieren una aplicación compatible. No aumentan la VRAM física de tu tarjeta ni se aplican automáticamente a todos los juegos.

## Primeros pasos

Necesitas Windows de 64 bits y .NET Framework 4.8. Las funciones CUDA requieren una GPU NVIDIA compatible y su controlador. Para cambiar la paginación de Windows necesitarás permisos de administrador, espacio libre y reiniciar el equipo.

1. Descarga **POCmram-Windows-x64.zip** y extrae todo en una carpeta donde puedas guardar archivos.
2. Abre **Launcher POCmram.exe**. Conserva **CREDITOS.txt** en la misma carpeta.
3. Entra en **Ver** para consultar el consumo sin cambiar la configuración.

La **X** deja la app en la bandeja de Windows. Usa **Cerrar** para salir. POCmram te avisará cuando haya una versión nueva. También puedes pulsar **Actualizar**.

Desarrollado por **GDPuwu & Co**.
