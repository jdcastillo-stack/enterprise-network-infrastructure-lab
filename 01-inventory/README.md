
# Fase 01 — Inventario y configuración inicial

## 1. Problema y objetivo

Antes de implementar una infraestructura de red empresarial, es necesario identificar los equipos disponibles, conocer sus capacidades, detectar limitaciones y verificar sus condiciones de funcionamiento.

El objetivo de esta fase es establecer una base técnica y segura para el desarrollo del laboratorio.

## 2. Requerimientos

- Identificar los equipos físicos disponibles.
- Verificar sus características de hardware y software.
- Comprobar el acceso administrativo.
- Identificar las interfaces de red.
- Detectar posibles limitaciones técnicas.
- Verificar el aislamiento del laboratorio.

## 3. Herramientas utilizadas

- Router MikroTik hAP ac².
- RouterOS 6.49.19.
- WinBox.
- Terminal de RouterOS.
- Computadora personal.

## 4. Enfoque técnico

Realizar un levantamiento de información mediante inspección física y comandos de consulta, evitando modificaciones que puedan afectar el funcionamiento de la red doméstica.

## 5. Implementación

### Inventario técnico del MikroTik

Se realizaron las siguientes actividades:

- Identificación del modelo y fabricante.
- Inspección del estado físico.
- Verificación del acceso mediante WinBox.
- Identificación de recursos de hardware.
- Consulta de versiones de software y firmware.
- Identificación de paquetes instalados.
- Inspección de interfaces físicas y lógicas.
- Verificación del nivel de licencia.

**Documentación técnica:** [RTR-01 — MikroTik hAP ac²](./RTR-01-MikroTik.md)

## 6. Hallazgos técnicos

- El router dispone de cinco puertos Gigabit Ethernet.
- Cuenta con 128 MB de RAM.
- Ejecuta RouterOS 6.49.19.
- Se detectó espacio de almacenamiento disponible reducido.
- El router se encuentra conectado a la red doméstica.
- El aislamiento y las políticas de seguridad aún requieren validación.

## 7. Evidencias

Las capturas y los documentos técnicos se incorporarán progresivamente después de revisar y ocultar cualquier información sensible.

## 8. Validación y progreso

- [x] Identificación del MikroTik.
- [x] Inspección física del router.
- [x] Verificación de acceso mediante WinBox.
- [x] Inventario de hardware y software del router.
- [x] Identificación de interfaces.
- [ ] Inventario de los demás equipos.
- [ ] Validación de la configuración inicial.
- [ ] Verificación del aislamiento.
- [ ] Validación final de la fase.

## 9. Conocimientos adquiridos

- Levantamiento de inventarios técnicos.
- Consulta de recursos mediante RouterOS.
- Identificación de interfaces físicas y lógicas.
- Diferencias entre sistema operativo y firmware.
- Identificación de limitaciones de hardware.

## 10. Estado

En progreso.
