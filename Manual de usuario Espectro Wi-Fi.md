# Manual de usuario de Espectro Wi-Fi para Android

Usa Espectro Wi-Fi en tu teléfono para explorar los canales de 2,4 y 5 GHz, simular la transmisión de varios puntos de acceso y comparar el modelo con las redes detectadas en el lugar del escaneo.

## Instalar y abrir la app

1. Copia el archivo del proyecto, **app-debug.apk**, a un teléfono con Android 7.0 o posterior.
2. Abre el archivo desde **Descargas** o desde el administrador de archivos y sigue las indicaciones de Android para instalarlo.
3. Busca **Espectro Wi-Fi** en el menú de aplicaciones. En vertical, la pantalla principal muestra «Espectro Wi-Fi en Colombia».

## Elegir una banda y una vista

Toca **2.4 GHz** o **5 GHz** en la parte superior. Luego selecciona una de las tres vistas.

| Vista | Qué puedes hacer |
| --- | --- |
| **Canales** | Consultar frecuencias centrales, anchos y frecuencias compartidas entre canales. |
| **Puntos de acceso** | Ver, agregar y editar puntos de acceso simulados. También puedes escanear redes cercanas con el teléfono. |
| **Simulación** | Observar las ráfagas en movimiento y cómo cambia el espectro al modificar el ancho de un punto de acceso. |

## Leer la gráfica de canales

El eje horizontal muestra la **frecuencia en MHz**. La altura de las curvas representa potencia relativa normalizada. Los números encima de las curvas identifican los canales o los centros de los bloques.

En **Canales**, toca un ancho y luego un canal. Debajo de la gráfica verás su centro, el rango que ocupa y los MHz que comparte con otros. Por ejemplo, en 2,4 GHz a **22 MHz**, los canales 1 y 3 comparten **12 MHz**.

En 2,4 GHz a **40 MHz**, el borde blanco marca el canal seleccionado y el rayado ámbar señala las frecuencias compartidas. Pellizca para acercarte, arrastra para recorrer la banda y toca dos veces para volver a la vista completa.

## Puntos de acceso y simulación

### Crear y editar un punto de acceso

1. Elige la banda y abre **Puntos de acceso**. Desliza hacia abajo hasta la lista y toca **+ AP**.
2. Indica el nombre, el estándar, el ancho y el canal primario. Puedes ajustar la potencia simulada (PIRE), la distancia al punto de observación y la carga de tráfico.
3. Pulsa **Agregar**. Para modificarlo después, toca el lápiz de su ficha y pulsa **Guardar**. Toca la curva o la ficha para seleccionarlo.

El interruptor de cada ficha controla su inclusión en el análisis. En el botón **Canales** que aparece junto a **+ AP**, puedes desactivar canales para el escenario de la app. Si un punto de acceso usa un canal desactivado dentro de su bloque, queda excluido del análisis y de la simulación.

En esta vista, el **relleno** identifica un punto incluido y el **contorno punteado**, uno excluido. La línea vertical gruesa marca su canal primario.

### Observar las ráfagas

1. Selecciona el punto de acceso que quieres observar y entra en **Simulación**. El nombre en negrita de la leyenda identifica la selección.
2. Pulsa otro ancho o **Reproducir anchos** para ver la transición. En vertical, el botón aparece como un icono de reproducción dentro de un círculo. En **Opciones** puedes ajustar la velocidad y elegir una ventana de **20 ms** o **400 ms** para la cascada.

| En pantalla | Cómo interpretarlo |
| --- | --- |
| **Gráfica superior** | Muestra las frecuencias que ocupa cada ráfaga en el instante simulado. |
| **Cascada inferior** | «Ahora» queda arriba y el pasado debajo. El ancho de cada rectángulo muestra las frecuencias que ocupa la ráfaga y su altura indica cuánto dura. |
| **Zonas rojas** | Indican que dos ráfagas simuladas coinciden en frecuencia y tiempo. |

### Consultar interferencia y canales alternativos

Debajo de la lista encontrarás **Solapamiento e interferencia estimada**. Compara los MHz compartidos y, cuando aparezca, la **SIR** (relación señal a interferencia). El panel también indica cuándo el modelo estima que dos puntos de acceso podrían turnarse.

Usa **Sugerir canal** en la ficha de un punto de acceso para comparar alternativas. **Aplicar** actualiza un punto simulado. En una red escaneada, **Probar en simulación** crea una copia y excluye la red original del análisis de la app. Puedes incluirla de nuevo desde su ficha.

## Escaneo real y reporte PDF

### Escanear redes cercanas en Android

1. Activa el **Wi-Fi** y la **ubicación** del teléfono. Abre **Puntos de acceso**, baja hasta **Escaneo real** y toca **Escanear**.
2. Cuando la app lo solicite, concede **Ubicación precisa** y, si aparece en tu equipo, **Dispositivos cercanos**. Regresa a la app y pulsa **Escanear** si hace falta.
3. Revisa ambas bandas. En cada ficha puedes consultar el canal, la frecuencia, el ancho del perfil dibujado y el **RSSI medido en dBm**. Por ejemplo, −55 dBm indica una señal recibida más fuerte que −75 dBm.

Activa **Solo redes reales** para aislar lo detectado en la banda seleccionada. Usa **RSSI mínimo** para filtrar señales débiles y **Mostrar antiguas** si necesitas consultar resultados de mayor antigüedad. **Limpiar** retira los resultados del escaneo.

El celular mide el **RSSI** en el lugar del escaneo. La app usa un modelo para estimar la interferencia y generar las ráfagas de la cascada. Algunas redes pueden aparecer en **No dibujadas** con el motivo correspondiente.

### Generar y encontrar el reporte

1. Toca el icono **Reporte PDF** en la parte superior de la app de Android.
2. Completa **Lugar del escaneo** y **Observaciones** si quieres documentar el sitio y el escenario. Pulsa **Generar**.
3. En Android 10 o posterior, búscalo en **Descargas** o pulsa **Compartir** en el aviso. En versiones anteriores, la app abre **Compartir** para que puedas sacar el archivo de su carpeta.

El PDF reúne las gráficas de ambas bandas, las redes incluidas en el análisis, los solapamientos y la interferencia estimada del escenario.

### Si algo no funciona

| Qué ocurre | Qué hacer |
| --- | --- |
| **Android solicita permisos de escaneo** | Toca «Dar permisos». Si ya los habías negado, usa «Abrir ajustes» y habilita Ubicación precisa y Dispositivos cercanos cuando corresponda. |
| **El escaneo quedó incompleto** | Comprueba los permisos, el Wi-Fi y la ubicación. Si se muestran resultados anteriores, revisa su hora y espera antes de volver a escanear. |
| **Un punto de acceso no entra en el análisis** | Revisa su interruptor y comprueba si alguno de los canales de su bloque está desactivado en la app. |
