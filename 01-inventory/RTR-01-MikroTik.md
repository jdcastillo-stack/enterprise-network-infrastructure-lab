# RTR-01 — MikroTik hAP ac²

**Proyecto:** Enterprise Network Infrastructure Lab  
**Fase:** 01 — Inventario y configuración inicial  
**Estado:** Inventario inicial completado. Validación de seguridad y conectividad pendiente.

## Objetivo

Identificar las capacidades y limitaciones del router mediante una inspección física y consultas de diagnóstico en RouterOS, sin modificar su configuración.

## Inventario técnico

| Característica | Resultado |
|---|---|
| Modelo | MikroTik hAP ac² (RBD52G-5HacD2HnD-TC) |
| Procesador | ARM de 32 bits, 4 núcleos |
| RAM | 128 MiB |
| Almacenamiento | 16 MB Flash (15.3 MiB reportados) |
| Interfaces | 5 Gigabit Ethernet, Wi-Fi de doble banda y 1 USB |
| Sistema operativo | RouterOS 6.49.19 (stable) |
| Firmware RouterBOOT | 6.49.19 |
| Licencia | Nivel 4 |
| Estado físico y acceso | Sin daños visibles; encendido y acceso mediante WinBox confirmados |

## Metodología

1. Inspección física e identificación del modelo.
2. Comparación con las especificaciones oficiales del fabricante.
3. Consulta de recursos, firmware, paquetes, interfaces y licencia mediante WinBox.
4. Registro de hallazgos y limitaciones.

Comandos de consulta ejecutados:

```routeros
/system resource print
/system routerboard print
/system package print
/interface print
/interface bridge port print
/system license print
```

## Topología inicial

```mermaid
flowchart TD
    U[Red de enlace ascendente] ---|Ethernet| R[MikroTik RTR-01]
    R ---|Wi-Fi| P[Estación de administración]
```

Se identificó un bridge con cuatro interfaces Ethernet y dos interfaces inalámbricas. La interfaz ether1 se encuentra fuera del bridge. El aislamiento lógico aún no se ha verificado.

## Hallazgos y decisiones técnicas

| Hallazgo | Acción prevista |
|---|---|
| Aproximadamente 2.1 MiB de almacenamiento libre | Evaluar el espacio antes de instalar paquetes o actualizar RouterOS. |
| Firmware actual igual a la versión disponible localmente | No aplicar una actualización de RouterBOOT innecesaria durante el inventario. |
| Paquete IPv6 deshabilitado | Evaluar su habilitación según los requisitos del laboratorio. |
| Acceso de administración por Wi-Fi | Establecer administración cableada antes de modificar la configuración inalámbrica. |
| Interfaces Ethernet sin enlace activo | Comprobar individualmente su funcionamiento y negociación de enlace. |

## Resultados y competencias practicadas

- Inventario y diagnóstico de dispositivos de red mediante CLI.
- Interpretación de métricas de CPU, memoria y almacenamiento.
- Distinción entre el sistema operativo RouterOS y el firmware RouterBOOT.
- Identificación de interfaces físicas y lógicas y su pertenencia a un bridge.
- Interpretación del estado de las interfaces y del hardware offloading.
- Documentación de limitaciones y planificación de verificaciones posteriores.

No se realizaron cambios de configuración. Las pruebas individuales de puertos, la revisión de la configuración inicial y el establecimiento de una administración aislada quedan pendientes.

## Evidencias

### Inspección física

![MikroTik hAP ac²](./evidence/mikrotik-physical.png)

Equipo utilizado en el laboratorio (imagen de referencia).

### Recursos del sistema

![Recursos del sistema](./evidence/router-resources.png)

Verificación de CPU, memoria RAM, almacenamiento y versión de RouterOS.

### Interfaces de red

![Interfaces de red](./evidence/router-interfaces.png)

Identificación de interfaces físicas y lógicas. Las direcciones MAC han sido ocultadas por privacidad.

### Bridge y conmutación

![Puertos del bridge](./evidence/bridge-ports.png)

Verificación de los miembros del bridge y del hardware offloading.

## Referencias

- [Ficha oficial del MikroTik hAP ac²](https://mikrotik.com/product/hap_ac2)
- [RouterOS — Resource](https://help.mikrotik.com/docs/spaces/ROS/pages/40992875/Resource)
- [RouterOS — RouterBOOT](https://help.mikrotik.com/docs/spaces/ROS/pages/136839241/RouterBOOT)
- [RouterOS — Bridging and Switching](https://help.mikrotik.com/docs/spaces/ROS/pages/328068/Bridging%2Band%2BSwitching)
