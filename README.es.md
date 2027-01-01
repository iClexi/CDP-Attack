[English](README.md) &nbsp; / &nbsp; **Español**

# CDP en Cisco IOSvL2 · Vecinos, carga de CPU y mitigación

En SW-1, la lectura de CPU a cinco segundos pasó del 2 % al 38 %. Comparé las dos capturas con la tabla de vecinos y revisé por separado los cambios de CDP en el switch completo y en una sola interfaz.

> Práctica en una red virtual aislada. Las capturas y los resultados pertenecen al laboratorio original. Los identificadores se han omitido en los ejemplos que los contenían.

## Objetivo del laboratorio

El objetivo principal es observar el impacto del ataque en el switch, especialmente:

- Incremento en el uso de CPU.
- Generación masiva de vecinos CDP falsos.
- Consumo de recursos por procesamiento de paquetes CDP.
- Posible degradación del rendimiento del dispositivo.

La pregunta para la fase de verificación era qué puertos necesitaban descubrir vecinos y qué información debía seguir visible después del cambio.

## Topología del laboratorio

La topología utilizada en GNS3 está compuesta por una máquina Kali Linux, un switch Cisco IOSvL2 y una PC víctima.

El esquema también muestra R-1 como puerta de enlace. Este es el recorrido de los enlaces de la práctica.

```text
          R-1 (F0/0)
              |
            SW-1
             / \
    Gi0/1   /   \   Gi0/2
           /     \
   Kali Linux    PC1
```

| Dispositivo | Interfaz | Función |
| --- | --- | --- |
| R-1 | F0/0 | Puerta de enlace de la red |
| SW-1 | e1 / Gi0/1 | Puerto conectado a Kali |
| SW-1 | e2 / Gi0/2 | Puerto conectado a PC1 |
| Kali Linux | eth0 | Equipo de prueba |
| PC1 | eth0 | Estación de la LAN |

> Nota: En GNS3 las interfaces pueden mostrarse como `e0`, `e1` o `e2`, mientras que dentro del IOSvL2 pueden aparecer como `GigabitEthernet0/0`, `GigabitEthernet0/1` o `GigabitEthernet0/2`. Se debe validar el nombre real de la interfaz con `show ip interface brief`.

## Preparación del laboratorio

### 1. Verificar CDP en el switch

La primera consulta muestra los vecinos conocidos. Las otras dos permiten revisar los contadores del protocolo y las interfaces que participan en el descubrimiento.

```cisco
enable
show cdp neighbors
show cdp traffic
show cdp interface
```

| Consulta | Qué comparar entre lecturas |
| --- | --- |
| `show cdp neighbors` | Identidad, puerto local, tiempo de retención y puerto remoto. |
| `show cdp traffic` | Contadores de tráfico CDP en el mismo intervalo. |
| `show cdp interface` | Puertos donde se espera descubrir un equipo vecino. |

### 2. Verificar la CPU antes de la prueba

```cisco
show processes cpu sorted
```

En esta captura se observa el estado inicial del switch antes de iniciar el envío masivo de paquetes CDP.

![CPU inicial de SW-1, con lecturas de 2 %, 1 % y 4 %](images/cpu_before.png)

La primera línea es el resumen del switch. Debajo aparecen los procesos. La fila de un proceso individual y la utilización total del equipo son dos mediciones distintas.

## Observación del impacto

### 3. Uso de CPU durante la incidencia

Repetí la misma consulta en el mismo dispositivo para comparar ventanas de igual duración.

```cisco
show processes cpu sorted
```

![CPU de SW-1 durante la prueba, con lecturas de 38 %, 16 % y 7 %](images/cpu_after.png)

| Ventana de la consola | Antes | Durante la prueba | Diferencia |
| --- | --- | --- | --- |
| Cinco segundos | 2 % | 38 % | +36 puntos |
| Un minuto | 1 % | 16 % | +15 puntos |
| Cinco minutos | 4 % | 7 % | +3 puntos |

La diferencia mayor aparece en la ventana más corta. Los valores de cinco minutos ayudan a distinguir ese aumento puntual de una carga sostenida. Con dos capturas no se puede calcular cuánto duró el pico.

### 4. Revisar los vecinos de CDP

```cisco
show cdp neighbors
```

En la tabla aparecieron varias identidades de dispositivo por el mismo puerto local. Para interpretar el resultado comparé la columna de interfaz local con el enlace de SW-1 que figura en la topología. Los identificadores personales de las entradas originales se omiten aquí.

### 5. Distinguir filas de equipos físicos

Una fila corresponde a información aprendida por el protocolo. Contar las entradas y contrastarlas con los enlaces del esquema permite detectar una discrepancia. El número de filas no equivale al de equipos conectados físicamente.

| Dato | Interpretación en esta práctica |
| --- | --- |
| `Device ID` | Identidad anunciada por el vecino. Se contrasta con el inventario autorizado. |
| `Local Intrfce` | Puerto de SW-1 donde se recibió el anuncio. |
| `Holdtme` | Tiempo de retención de la entrada en la consulta. |
| `Port ID` | Puerto que declara el vecino. |

## Contramedidas aplicadas

Para mitigar el ataque DoS mediante CDP se aplicaron dos enfoques principales.

### 6. Deshabilitar CDP globalmente

Si CDP no es necesario en el switch, se puede deshabilitar completamente:

```cisco
configure terminal
no cdp run
end
```

Consulta de verificación en la consola de SW-1.

```cisco
show cdp neighbors
```

Respuesta registrada.

```text
% CDP is not enabled
```

![Consulta de vecinos tras deshabilitar CDP globalmente](images/cdp_disabled_global.png)

La consola confirma que el protocolo está deshabilitado. Si CDP estuviera activo y no hubiera vecinos, se leería una tabla sin entradas en lugar de este mensaje.

### 7. Deshabilitar CDP por interfaz

Si CDP se necesita en algunos enlaces, pero no en puertos conectados a usuarios o equipos no confiables, se puede deshabilitar solo en la interfaz del atacante.

La segunda configuración es una alternativa a la primera. Para observar sus efectos selectivos, el protocolo debe seguir activo en el resto del switch.

```cisco
configure terminal
interface gigabitEthernet0/1
no cdp enable
end
```

![Selección de Gi0/1 y desactivación de CDP en esa interfaz](images/cdp_disabled_interface.png)

Esta opción es más selectiva, porque mantiene CDP activo en otros puertos donde puede ser útil para administración o diagnóstico.

## Verificación posterior a la mitigación

### 8. Conservar la medición inicial

Los apuntes incluyen estas dos órdenes de limpieza. Descartan la tabla o ponen a cero los contadores. Antes de usarlas en la maqueta, guarda la salida anterior junto con la hora. Las dos capturas de configuración no muestran una limpieza.

```cisco
clear cdp table
clear cdp counters
```

### 9. Comparar las lecturas posteriores

```cisco
show cdp neighbors
show cdp traffic
show processes cpu sorted
```

En la variante por interfaz se espera que el puerto de usuario deje de incorporar vecinos inesperados y que continúen visibles los enlaces que utilizan CDP. La variante global produce el mensaje de protocolo deshabilitado.

| Comprobación | Evidencia disponible | Medición pendiente |
| --- | --- | --- |
| CPU | Lecturas antes y durante la incidencia. | Repetir en las mismas ventanas tras el cambio. |
| Configuración global | Salida de `show cdp neighbors`. | Confirmar qué servicios necesitan descubrimiento. |
| Configuración por interfaz | `no cdp enable` en Gi0/1. | Comparar los demás puertos con el inventario esperado. |

## Conclusión

La práctica evidencia que los protocolos de descubrimiento de capa 2, aunque son útiles para administración y diagnóstico, también pueden representar un riesgo si permanecen habilitados en interfaces no confiables.

Las capturas permiten distinguir el alcance de cada cambio y medir la diferencia de CPU inicial. Falta una muestra posterior de CPU para cuantificar la recuperación.

## Registro de verificación

Para una nueva medición, guarda una copia privada de la hoja. Usa el mismo equipo, la misma VLAN y el mismo intervalo. Incluye la fuente y la fecha de cada observación y deja sin rellenar lo que no hayas comprobado.

| Observación | Estado inicial | Después del control | Evidencia, origen y fecha |
| --- | --- | --- | --- |
| Función del puerto | | | |
| Vecino esperado | | | |
| Última entrada válida | | | |
| Carga del plano de control | | | |

Algunos teléfonos dependen del descubrimiento para su configuración de voz. Comprueba el registro de un teléfono conocido antes de aprobar el cambio.

[Descargar la hoja CSV](docs/observaciones.csv) · [Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr2-fwd/cdp-lldp-mac-udld/cdp-lldp-mac-udld-configuration-guide/c-configure-cdp.pdf#page=5)

---

[Licencia MIT](LICENSE) · [Traducción al español](docs/LICENSE.es.md)
