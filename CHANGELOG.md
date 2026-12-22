# Registro de Versiones (Changelog)

Todos los cambios notables realizados en **Heimdall Sentinel System** se documentan en este archivo.

El formato se basa en [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/),
y el proyecto sigue las directrices de [Semantic Versioning](https://semver.org/lang/es/).

---

## [2.2.12] - 2026-12-22

### Añadido
- **Persistencia automática de incidencias no relanzadas (Backup Mensual)**: Propagación idempotente de fallos pendientes en los días posteriores (`NO RELANZADA`) hasta el cierre con la hora real de relanzamiento, sin alterar los contadores de `General` ni `Graficas` y respetando las ediciones manuales.

### Mejorado
- **Respaldo `MultiStream` estrictamente posterior al fallo**: Prioridad a tareas principales con fallback a ejecuciones `MultiStream` únicamente si ocurren después de la finalización real del trabajo fallido (evitando subtareas de la misma ejecución).

---

## [2.2.11] - 2026-12-22

### Corregido
- **Detección de relanzamientos en Informe Mensual de Respaldos**: Exclusión de subtareas `MultiStream` y `User backup` al recopilar ejecuciones exitosas de referencia y validación estricta contra la hora de finalización real del trabajo fallido (ignorando fechas inválidas), eliminando falsos positivos en la hora de relanzamiento y el cálculo de ANS.

---

## [2.2.10] - 2026-12-22

### Añadido
- **Módulo de Consolidación Mensual de Respaldos (Modo Piloto)**: Carga de informes diarios `.xlsx`, carpetas o paquetes `.zip`/`.rar`, importación incremental de reportes mensuales previos, cuadrícula diaria e incidencias editables con reglas ANS, sugerencia automática de relanzamientos y exportación Excel con fórmulas dinámicas y gráficos sin solapamientos.
- **Soporte `.rar` y `.zip` en Registros SSL**: Admisión directa de paquetes comprimidos (uno o varios CSV internos) manteniendo compatibilidad con `.csv` individuales.

### Mejorado
- **Jerarquía y Trazabilidad en Respaldos Diarios**: Priorización cronológica cuando dos ejecuciones no exitosas coinciden en la misma política, bloque informativo diferenciado en el resumen `.txt` para ejecuciones desplazadas y marcas de tiempo con segundos (`DD/MM/YYYY HH:MM:SS`).

---

## [2.2.9] - 2026-12-19

### Añadido
- **Módulo de Estadísticas Diarias SSL (Modo Piloto)**: Consolidación incremental de múltiples meses a partir de archivos `.xlsx`, `.zip` y `.rar`, con lectura paralela XML de bajo consumo, detección de días sin registro, importación de informes previos, vista previa gráfica nativa y generación de Excel con fórmulas dinámicas, desglose laborable/fin de semana y gráficos sin solapamientos.
- **Módulo Enciclopedia de Procedimientos (Modo Piloto)**: Importación e indexación local de documentos `.txt`/`.md` con persistencia en `config.json`, buscador por palabras clave con *debounce* y caché en memoria, enlaces cruzados a procedimientos relacionados, historial de recientes, paso a paso guiado interactivo, exportación/importación de paquetes `.json` compartibles, integración con Spotlight y el Intérprete de Comandos, y refinamiento opcional con IA bajo confirmación explícita.

### Optimizado
- **Reducción drástica de peso y tiempo de compilación**: Exclusión segura de librerías de terceros no utilizadas en el empaquetado y desactivación de compresión UPX innecesaria, reduciendo el binario de ~659 MB a ~506 MB y acelerando el tiempo de compilación en más de un 50%.

### Corregido
- **Legibilidad de gráficos en informes exportados**: Configuración explícita de márgenes internos (`ManualLayout`), leyendas y títulos no superpuestos (`overlay=False`) y etiquetas de datos limpias en gráficos de líneas y barras.

---

## [2.2.8] - 2026-10-27

### Añadido
- **Pantalla de Inicio Adaptativa con Versión Semántica**: Generación dinámica automática del *splash screen* durante la compilación, vinculando la versión activa del sistema y anonimizando los descriptores de módulos técnicos.

### Optimizado
- **Liberación de Memoria RAM en Módulo de Reconocimiento Óptico (OCR)**: Destrucción explícita de modelos neuronales y limpieza forzada del *Working Set* de Windows tras el análisis documental, recuperando cientos de megabytes de memoria para el sistema operativo.

### Corregido
- **Consolidación Integral de Incidencias Diarias**: Corrección en el generador de reportes planos de respaldo para incluir adecuadamente tareas en estado de error y pendientes de finalización del ciclo en curso junto a las subsanaciones.

---

## [2.2.7] - 2026-10-26

### Añadido
- **Soporte Multimonitor Integral**: Interceptor global de diálogos (`messagebox` y `filedialog`) que asegura la apertura de cualquier ventana emergente directamente en el monitor donde se encuentra la aplicación activa.
- **Posicionamiento Geométrico en Pantallas Secundarias**: Nuevo algoritmo de centrado para ventanas modales sobre espacios de escritorio virtual con coordenadas negativas o extendidas.
- **Formato Estructurado de Resumen de Conciliación**: Nuevo diseño en texto estilizado con métricas claras de balance, agrupación limpia por estado y marcas temporales normalizadas.
- **Segregación Estricta de Estados**: Clasificación independiente entre incidencias resueltas respecto al período anterior y procesos que se encontraban en curso.

### Cambiado
- **Flujo Directo en Módulo de Sincronización**: Procesamiento y generación de diagnóstico automáticos al cargar el fichero de registros, retirando pasos manuales redundantes.
- **Barra Superior Dinámica**: Reorganización responsiva de botones de acceso rápido y búsqueda Spotlight con anclaje adaptable para evitar colisiones en resoluciones con escalado DPI (125%, 150%).

### Corregido
- **Ordenación Cronológica en Lotes de Registros**: Extracción precisa de fechas en cabecera durante la ejecución en segundo plano para garantizar el emparejamiento exacto de datasets heterogéneos.
- **Visualización de Tooltips de Asistencia**: Corrección en el cálculo de límites de pantalla para evitar desvíos hacia el monitor primario en configuraciones multimonitor.

---

## [2.2.6] - 2026-10-21

### Añadido
- **Pantalla de Carga Dinámica (Splash Screen)**: Indicador de inicio con barra de progreso, identidad visual del sistema y reporte en tiempo real de carga de componentes.
- **Automatización por Días Operativos**: Lógica contextual en la interfaz para destacar flujos de auditoría de registros según el día de la semana.
- **Filtrado y Exportación de Indicadores Críticos**: Modal interactivo para consolidar y exportar listados de direcciones IP anómalas a partir de telemetría perimetral.
- **Base de Conocimiento de Comandos**: Árboles de referencia técnica offline estructurados para sintaxis operativa y diagnóstico de sistemas.

### Optimizado
- Mayor estabilidad y comprobaciones de integridad en el script autónomo de reemplazo transaccional de versiones.

---

## [2.2.5] - 2026-10-15

### Añadido
- **Modo Vigía (Keep-Awake Sentinel)**: Módulo de micro-actividad en segundo plano para estaciones de supervisión en tiempo real.
- **Sentinel Spotlight**: Búsqueda omnidireccional con atajo de teclado para direccionamiento de red, diagramas de topología y documentación.
- **Integración con Feeds de Amenazas**: Ingesta y comprobación automática de variaciones en listas públicas de indicadores de compromiso (IOCs).

---

## [2.2.0] - 2026-09-25

### Añadido
- **Particionado de Scripts de Configuración**: División parametrizable de scripts de aprovisionamiento en bloques de tamaño configurable para consolas de administración CLI.
- **Módulo NetKit**: Herramientas integradas para cálculo de subredes, detección de colisiones IP y normalización de formatos de red.
- **Persistencia Avanzada**: Panel de Ajustes con detección de modificaciones sin guardar.

---

## [2.1.0] - 2026-09-18

### Añadido
- **Motor de Conciliación de Registros**: Cruce y desduplicación jerárquica de registros entre distintas plataformas de almacenamiento.
- **Generación de Libros de Cálculo**: Informes estructurados con formato condicional y cálculo automático de métricas.

---

## [2.0.0] - 2026-09-15

### Añadido
- **Lanzamiento de la Plataforma Heimdall**: Unificación de utilidades operativas y de seguridad bajo una suite modular moderna en Python y CustomTkinter.
- **Actualizador Idempotente**: Detección y despliegue autónomo de revisiones.
