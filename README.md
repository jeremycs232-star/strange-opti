<div align="center">
  <img src="assets/github-banner.svg" alt="STRANGE OPTI · Windows cleanup and performance tools" width="100%">
  <br><br>
  <a href="https://jeremycs232-star.github.io/strange-opti/"><strong>🌐 Sitio oficial</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/jeremycs232-star/strange-opti/raw/refs/heads/main/Strange-Opti-portable.zip"><strong>⬇ Descargar la última versión</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/jeremycs232-star/strange-opti/issues"><strong>🐛 Reportar un problema</strong></a>
  <br><br>
  <img src="https://img.shields.io/badge/versi%C3%B3n-1.3.2-15191f?style=flat-square" alt="Versión 1.3.2">
  <img src="https://img.shields.io/badge/plataforma-Windows%2010%20%2F%2011-15191f?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 y 11">
  <img src="https://img.shields.io/badge/portable-sin%20instalador-15191f?style=flat-square" alt="Portable">
</div>

## Un centro de control simple para Windows

STRANGE OPTI reúne limpieza, mantenimiento, gestión de apps y análisis de CPU en una interfaz oscura y liviana. Cada acción muestra lo que va a hacer antes de borrar, cambiar o cerrar algo.

> **Descarga recomendada:** [ZIP portable para Windows x64](https://github.com/jeremycs232-star/strange-opti/raw/refs/heads/main/Strange-Opti-portable.zip) · [Solo EXE](https://github.com/jeremycs232-star/strange-opti/raw/refs/heads/main/Strange-Opti.exe)

## Qué incluye

| Área | Herramientas |
| --- | --- |
| 🧹 Limpieza | Temporales, cachés e informes con análisis y vista previa. |
| 🧩 Apps | Catálogo de apps opcionales de Windows, búsqueda y selección múltiple. |
| 📈 CPU | Gráfica de carga total, progreso común de tareas y consumo de CPU/RAM por procesos de fondo. |
| 🎮 Gaming | Componentes detectados, FPS de referencia, sensores disponibles y OSD con RTSS. |
| 🛠️ Optimizar | Perfiles Mínima, Media y Máxima; ajustes reversibles con respaldo cuando aplica. |
| 🧾 Registro | Historial de acciones, exportación y restauración de ajustes respaldados. |

## CPU y perfiles

La pestaña **CPU** grafica el uso total del procesador y toma una muestra breve de apps en segundo plano. Los perfiles marcan candidatas a distintos niveles: Mínima sobre 25%, Media sobre 10% y Máxima sobre 5% de CPU durante la muestra.

Máxima puede quitar paquetes de Windows clasificados como recomendados y muestra las apps con uso alto antes de ofrecer cerrarlas. **El cierre necesita confirmación**; guardá tu trabajo primero. Servicios críticos quedan excluidos y el programa no desinstala software Win32 desconocido por su nombre o consumo.

## Empezar

1. Descargá el [ZIP portable](https://github.com/jeremycs232-star/strange-opti/raw/refs/heads/main/Strange-Opti-portable.zip) y extraelo.
2. Abrí `Strange Opti S.exe`.
3. Entrá en **CPU** o **Gaming** para ver carga, procesos y sensores que publique tu equipo.

Algunas tareas de mantenimiento profundo necesitan permisos de administrador. Los sensores térmicos dependen de los controladores y proveedores instalados. Los FPS de Gaming son referencias externas; la superposición requiere RTSS.

## Criterios de seguridad

- La limpieza analiza primero y pide confirmación.
- No borra documentos personales ni vacía la papelera en los perfiles de optimización.
- No cierra procesos por rutina ni desactiva antivirus, firewall, Windows Update o servicios esenciales.
- Los cambios de configuración reversibles se guardan para poder restaurarlos.
- La app no usa telemetría.

Las optimizaciones no garantizan un aumento de FPS: el resultado depende del equipo, las apps abiertas, el juego y sus ajustes.

## Historial breve

### 1.3.2

- Corrección del error de arranque de la 1.3.1: el análisis inicial de CPU espera a que la interfaz esté inicializada.

### 1.3.1

- Indicador de carga animado compartido por limpieza, análisis y optimización.
- Gráfica CPU separada con análisis de procesos de fondo.
- Perfiles CPU con selección por umbral y confirmación antes de cerrar apps.

### 1.3.0

- Apartado CPU con gráfica de uso total y tabla de procesos por CPU y RAM.
- Ajuste de la distribución del panel de memoria para pantallas pequeñas.

## Ayuda y errores

Si algo falla, abrí un [reporte de problema](https://github.com/jeremycs232-star/strange-opti/issues) e incluí la versión, la pestaña y una captura. No adjuntes documentos personales ni datos privados.
