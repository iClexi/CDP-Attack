[English](README.md) &nbsp; / &nbsp; **Español**

<h1 align="center">CDP en puertos de acceso</h1>

¿En qué interfaces hace falta descubrir vecinos? Compara el inventario previsto con los puertos donde está habilitado el descubrimiento.

Revisé las capturas que ya acompañaban a este laboratorio. Las observaciones corresponden al material original. La revisión del 27 de diciembre de 2026 no incluyó tráfico en vivo.

## 1. Comprobar en qué puerto se hizo el cambio

La consola muestra `int g0/1` y después `no cdp enable` en el modo de interfaz. Anoté el puerto junto a la orden para distinguir esta prueba de la que afecta al conmutador completo.

![Comprobar en qué puerto se hizo el cambio](images/cdp_disabled_interface.png)

## 2. Interpretar la consulta de vecinos

En otra captura, el cambio aparece en la configuración global. Al consultar `show cdp neighbors`, el equipo responde `% CDP is not enabled`. Esa respuesta explica por qué aquí falta la tabla. Queda por comprobar el registro de un teléfono en el puerto donde se espera un vecino.

![Interpretar la consulta de vecinos](images/cdp_disabled_global.png)

## Registro de verificación

Para una nueva medición, guarda una copia privada de la hoja. Usa el mismo equipo, la misma VLAN y el mismo intervalo. Incluye la fuente y la fecha de cada observación y deja sin rellenar lo que no hayas comprobado.

| Observación | Estado inicial | Después del control | Evidencia, origen y fecha |
| --- | --- | --- |
| Función del puerto | | | |
| Vecino esperado | | | |
| Última entrada válida | | | |
| Carga del plano de control | | | |

Algunos teléfonos dependen del descubrimiento para su configuración de voz. Comprueba el registro de un teléfono conocido antes de aprobar el cambio.

[Descargar la hoja CSV](docs/observaciones.csv) · [Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr2-fwd/cdp-lldp-mac-udld/cdp-lldp-mac-udld-configuration-guide/c-configure-cdp.pdf#page=5)

---

[MIT](LICENSE) · [Traducción](docs/LICENSE.es.md) para las aportaciones originales de Michael Robles. Las dependencias, marcas y obras de terceros conservan sus propias condiciones.
