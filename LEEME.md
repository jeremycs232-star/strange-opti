# STRANGE OPTI

Gestor minimalista OLED de limpieza, bloatware y optimización para Windows 11.
**Un solo ejecutable, sin instalador, sin conexión y sin telemetría.**

Versión **1.3.2**.

## Uso

Doble clic en **`Strange Opti S.exe`**.

- **Resumen**: especificaciones básicas del equipo, estado del disco y avisos si queda poco espacio.
- **Limpieza**: analiza tamaños y borra solo los destinos que marques, tras confirmación. Incluye «Borrar recomendados» para limpiar de un clic solo las cachés seguras.
- **Apps por defecto**: lista el bloatware de Windows y apps de terceros; los componentes esenciales están protegidos. Incluye «Borrar recomendadas» y filtros/búsqueda.
- **Borrar todo lo recomendado** (en Resumen): un solo botón con vista previa y confirmación que limpia las cachés recomendadas y desinstala las apps recomendadas ya analizadas.
- **Optimizar**: perfiles Mínima / Media / Máxima y ajustes de Windows. Cada perfil termina en la pestaña CPU con una muestra de apps de fondo; Mínima marca las que superan 25% de CPU, Media 10% y Máxima 5%. Máxima muestra una vista previa de apps opcionales de Windows clasificadas como recomendadas y pide otra confirmación antes de cerrar procesos de fondo; no desinstala programas Win32 desconocidos.
- **Analizar espacio**: solo lectura; carpetas grandes y archivos > 200 MB.
- **Gaming**: detecta componentes, compara FPS externos y muestra temperaturas disponibles. La pestaña CPU va aparte para seguir carga, revisar procesos y administrar memoria.
- **Registro**: historial de acciones, gráfica de resultados, exportación de informe y reversión de ajustes.
- **Centro de consejos**: 120 recomendaciones en 10 temas, con búsqueda en vivo y detalle al abrir una fila. Son informativas; leerlas no cambia la configuración del equipo.

### Perfiles de optimización

En **Optimizar**, Mínima, Media y Máxima muestran una vista previa conjunta de limpieza, ajustes y apps antes de confirmar. Los perfiles pueden quitar Paint y LinkedIn si están instalados; Máxima también quita paquetes que el catálogo clasifica como recomendados. Las apps protegidas quedan excluidas. Las apps eliminadas se pueden reinstalar desde Microsoft Store, pero esa acción no se revierte desde el respaldo de ajustes.

### RAM y juegos

- **Recortar RAM de fondo** muestra los procesos que va a tocar y pide confirmación. Intenta recortar los working sets de procesos de usuario que no tienen ventana visible y omite procesos esenciales de Windows. No cierra apps ni garantiza más memoria libre o FPS; Windows puede volver a cargar esas páginas y provocar una pausa. El resultado queda en el Registro.
- **CPU** grafica el uso total del procesador y muestra apps de fondo por CPU/RAM. Toma una muestra corta y excluye servicios críticos de Windows. Máxima lista posibles candidatas y requiere confirmación antes de cerrarlas. Guardá tu trabajo antes de cerrar cualquier app.
- Todas las tareas largas usan la misma barra de carga animada de la ventana, así se ve el progreso mientras se analizan apps, discos o ajustes.
- El primer análisis de CPU ahora espera hasta que la interfaz y el indicador global estén inicializados; ya no bloquea el arranque.
- **Recortar marcados** actúa solo sobre procesos que marques. **Cerrar marcados** finaliza esos procesos después de mostrar sus nombres y pedir confirmación; guardá el trabajo antes, porque una app puede tener datos sin guardar.
- **Temperaturas** se actualiza automáticamente cada 5 segundos mientras estás en Gaming. Al tocar «Leer sensores» abre MSI Afterburner si está instalado para intentar leer también la temperatura CPU. Lee los sensores publicados por Afterburner, AMD ADL/PMLog y proveedores WMI locales. Si GPU aparece pero CPU no, activá «CPU temperature» en la pestaña Monitoring de Afterburner. CPU y ACPI solo se muestran cuando el equipo publica esos sensores; una zona ACPI nunca se presenta como temperatura exacta del procesador.
- **OSD en juego** usa el OSD compartido de RTSS. Al activarlo intenta abrir RTSS y MSI Afterburner si están instalados; muestra FPS reales cuando RTSS detecta el juego y expone el contador. Si RTSS no responde, STRANGE OPTI abre un monitor flotante de Windows con las temperaturas disponibles. Ese respaldo no muestra FPS y puede no aparecer sobre pantalla completa exclusiva. Algunos juegos o anticheats bloquean overlays.
- Los FPS son referencias de pruebas externas, no una medición ni promesa para esta PC. Resolución, calidad, drivers, temperatura y escena cambian el resultado. Cuando se detecta una GPU conocida, la tabla indica el perfil y el equipo de prueba usado como referencia.

Menú superior: **Archivo** (analizar, exportar, salir), **Herramientas** (punto de restauración, elevar a administrador, papelera, DISM), **Ayuda**.

### Atajos y bandeja
- **Flecha `‹` / `›`** arriba a la derecha del menú lateral (o **Ctrl+B**): retrae y despliega el menú con animación.
- **Ctrl+Alt+O** (o doble clic en el ícono de STRANGE OPTI en la bandeja): esconde y vuelve a mostrar toda la app. Desde el menú derecho de la bandeja también podés cerrarla.

## Seguridad

- Nada se elimina sin **analizar + confirmar** explícitamente.
- Solo se limpian rutas temporales/cachés conocidas; no se siguen enlaces ni junction points.
- Los archivos en uso se omiten sin interrumpir la tarea.
- Los cambios de registro, inicio y hibernación se guardan en `%LOCALAPPDATA%\StrangeOpti\backup.json` y se restauran con **Revertir ajustes**.
- El registro de acciones queda en `%LOCALAPPDATA%\StrangeOpti\strange-opti.log`.

## Permisos

Funciona como usuario estándar. Para desbloquear temporales de Windows, Windows Update, telemetría, hibernación, DISM y puntos de restauración, pulsá **Ejecutar como administrador** (o `Herramientas › Elevar a administrador`).

## Recompilar

Ejecutá `Compilar.bat` (requiere .NET Framework 4.x, ya incluido en Windows). Genera `Strange Opti S.exe` y limpia el icono y compilador temporales.
Fuentes: `StrangeOpti.cs` y `makeicon.cs`.
