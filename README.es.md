# 城市观察 City Insight

[简体中文](README.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | **Español** | [Français](README.fr.md) | [Deutsch](README.de.md) | [English](README.en.md)

> 洞察城市，观见未来。 — «Comprender las ciudades, vislumbrar el futuro».

**City Insight （城市观察）** es un canal de videos cortos sobre ciudades chinas basado en datos. Su posicionamiento en una frase: **¿En qué puesto están exactamente Hefei y Anhui, y a qué distancia quedan?** Con estadísticas oficiales, comparaciones en igualdad de criterios y una contabilidad de brechas verificable, convierte las clasificaciones urbanas en videos breves que cualquiera puede entender, sobre los que puede tomar partido y que vale la pena guardar.

- 7.000 seguidores en Douyin, más de 1.100 videos, más de 87.000 «me gusta» en total
- Base de datos propia de ciudades e industrias con 3.217 filas (CSV / SQLite / JSON)
- Animación de marca *Una línea por China*: pintada a mano en estilo oriental, recorre todo el país y termina de vuelta en Hefei

El creador, You Ge （悠哥）, es de Hefei, formado en farmacia, y trabajó años en ventas farmacéuticas antes de pasarse a los medios en la mediana edad. «Primera mitad de la vida: mirar el ajetreo del mundo. Segunda mitad: mirar cómo crecen las ciudades».

## Secciones de contenido

| Sección | Enfoque | Cuota |
|---|---|---|
| A. Libro de la industria | Clasificaciones por escala industrial, ingresos, importaciones/exportaciones | ~40 % |
| B. Duelo del centro de China | Hefei contra Wuhan, Changsha y Zhengzhou, rivales reales | ~25 % |
| C. Explicadores de rankings | Cómo funcionan los criterios, las matemáticas detrás de las listas | ~20 % |
| D. Momentos hito | Momentos de avance de Anhui y Hefei | ~15 % |
| Comparaciones divertidas de fin de semana | Comparaciones urbanas lúdicas, no económicas | Fines de semana |

Tres videos al día todos los días (07:00 / 11:30 / 17:30), con comparaciones divertidas los fines de semana.

## Flujo de producción (11 pasos)

1. **Desduplicación de temas**: cada tema nuevo se contrasta con el registro de publicaciones y el archivo de cribado; las repeticiones sustanciales se bloquean.
2. **Confirmación continua**: solo se ofrecen las dos próximas fechas sin programar; las ya programadas se saltan. Cada pieza se confirma, se elimina o se cambia; nada se produce sin confirmación.
3. **Verificación de datos**: fuentes oficiales primero, doble fuente con el mismo criterio; las cifras estimadas se etiquetan como estimación propia y los números no verificables nunca se usan.
4. **Elección de método y voz**: los métodos aplicables se enumeran y se ordenan como recomendación, nunca como decisión; la pista de voz se elige al mismo tiempo.
5. **Fotograma fijo primero**: los estilos nuevos se validan con un fotograma fijo antes de la producción completa.
6. **Producción**: renderizado local, subtítulos sobre animación continua, cero jerga de producción en pantalla.
7. **Portada y texto**: estándar unificado de portada con foto real; tres variantes de título, cada una con recuento de caracteres.
8. **Revisión de doble rol y puerta de calidad**: gancho de los primeros 3 segundos, estructura de finalización, rival real, votación de postura al cierre, gran número en portada, criterios coherentes. Si no pasa, no se entrega.
9. **Sincronización de entrega**: video, portada, título, etiquetas y descripción como paquete de publicación en un clic; registro y tablero actualizados en la misma ronda.
10. **Publicado por el creador**: nunca por intermediarios.
11. **Conciliación diaria**: se contrasta con los datos reales de publicación de la plataforma, nunca con el plan original.

## Funciones

### Datos y temas
- **Base de datos de ciudades e industrias**: 3.217 filas de indicadores; consultar antes de producir, verificar e incorporar datos nuevos antes de usarlos; las cifras preliminares se sustituyen por revisiones y los criterios en conflicto se marcan en rojo.
- **Cribado de temas**: todos los temas realizados o rechazados se archivan y se criban antes de recomendar; los duplicados sustanciales se eliminan.
- **Línea roja**: solo macro urbano/regional y agregados industriales; nada de finanzas de empresas concretas ni historias negativas.

### Biblioteca de métodos visuales
- Pilares de luz sobre cielo estrellado brillante, iluminación en modo claro, plantillas de dos ciudades, carreras multiciudad, mapas de pilares de luz, efectos de evento con Remotion, acercamientos de mapa animado, pizarra de monigotes en código puro y escenas lentas de estilo oriental con espacio negativo.
- **33 tarjetas de estilo**: oriental, sanación infantil, tráileres de novelas, estilos lúdicos y más, recomendadas según el tema; el primer uso siempre se valida con un fotograma fijo.
- Los mapas de China incluyen siempre Taiwán y Hainan; los hitos deben ser reales y reconocibles: los hitos inventados por IA están prohibidos.

### Voz y música
- **Pista A**: narración con voz clonada + subtítulos, música atenuada debajo (voz ~25 dB por encima).
- **Pista B (predeterminada)**: sin narración, subtítulos + música.
- La música rota desde una biblioteca con licencia; solo se conservan cuatro efectos ligeros: prohibidos los risers ruidosos y los whoosh de transición.

### Estándar de portada
- Foto real con tipografía: dos ciudades apiladas con hitos reales, una sola ciudad a sangre completa; una banda azul marino central lleva el gancho del título y un gran número dorado.
- El logotipo original «城观 City Insight» nunca se redibuja; va semitransparente abajo a la derecha; versiones 9:16 y 3:4.
- Títulos de 20 caracteres como máximo, hashtags 5 como máximo, contados uno a uno antes de entregar.

### Narrativa comparativa
- Las comparaciones entre dos ciudades muestran un balance multidimensional de victorias y derrotas, ambas en pantalla; las comparaciones de largo plazo abarcan al menos 15 años en población y 10–15 años en ingresos, nunca solo el primer año contra el último.
- Los temas de cambio cuentan la cadena completa: cómo era → el cambio en sí → lo que trajo → una referencia horizontal.

## Sitios

- Sitio de la ciudad: https://fieldyoyo-yy.github.io/city-observer-workflow/
- Página personal: https://fieldyoyo-yy.github.io/city-observer-workflow/personal/

## Notas

Este repositorio documenta el flujo de trabajo y los métodos. Los datos siguen las publicaciones estadísticas oficiales; las cifras estimadas en los videos están etiquetadas. El trabajo a medida se presupuesta caso por caso y solo se acepta lo validado como entregable.
