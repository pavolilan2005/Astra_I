# Astra I

Astra I es un proyecto universitario de desarrollo espacial: un CubeSat experimental, modular y de bajo costo. Su computadora de a bordo (OBC) está basada en el STM32F411CEU6. El diseño contempla placas hijas conectadas en paralelo mediante un bus de expansión propio.

## Estructura del repositorio

| Carpeta | Contenido |
| --- | --- |
| `Docs/` | Documentación técnica, reportes, listas de componentes, planos y referencias de componentes. |
| `Anexos/` | Evidencia gráfica y material de apoyo, organizado por subsistema o placa. |
| `PCBs/` | Proyectos editables de diseño electrónico, organizados por placa (por ejemplo, `OBC/`). |
| `Gerbers/` | Paquetes de fabricación exportados, en carpetas y/o archivos comprimidos por placa. |
| `Firmware/` | Código de la OBC y de cada placa hija, en subcarpetas independientes. |
| `Modelos3D/` | Archivos STL y otros modelos de la estructura mecánica del CubeSat. |

## Documentos principales

- [Estándar mecánico y bus de expansión](Docs/ESTANDAR_PLACAS_Y_BUS.md)
- [Plano de estándar de placas (DWG)](Docs/planoEstandarPlacas.dwg)
- [Esquemático de referencia STM32F411CEU6 (PDF)](Docs/STM32F411CEU6_schematicV3.0.pdf)
- [Lista de componentes OBC (CSV)](Docs/ListaComponentesAstra1.csv)

## Convenciones de organización

- Mantener una carpeta por placa dentro de `PCBs/`, `Firmware/` y `Gerbers/`.
- En `Anexos/`, usar subcarpetas descriptivas, por ejemplo `ImagenesOBC/`, y nombres que indiquen el contenido.
- Documentar en `Docs/` las interfaces, decisiones de diseño, revisiones y procedimientos; enlazar los archivos fuente en lugar de duplicarlos.
- Registrar en cada entrega de fabricación la revisión de PCB y conservar juntos Gerbers, taladros y archivo de trabajo del fabricante.

## Estado de la documentación

La documentación se encuentra en construcción. Las dimensiones e interfaces descritas como estándar deben cotejarse con el plano y los archivos fuente de KiCad antes de fabricar nuevas placas.
