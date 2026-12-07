<div align="center">

<img src="docs/img/logo_unlz.png" alt="UNLZ" height="80">&nbsp;&nbsp;&nbsp;&nbsp;<img src="docs/img/logo_fi.png" alt="Facultad de Ingeniería" height="80">

# Bicicletero Inteligente Modular (BIM)

**Guardá tu vehículo con solo mostrar tu rostro.**

Tesina · Licenciatura en Gestión de Sistemas de Automatización y Robótica<br>
Facultad de Ingeniería — Universidad Nacional de Lomas de Zamora · Sede Don Bosco

![Estado](https://img.shields.io/badge/estado-prototipo%20funcional-1D6B47)
![Raspberry Pi 4](https://img.shields.io/badge/Raspberry%20Pi%204-tótem-C51A4A?logo=raspberrypi&logoColor=white)
![Pi Pico](https://img.shields.io/badge/Raspberry%20Pi%20Pico-módulos-C51A4A?logo=raspberrypi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-visión%20artificial-5C3EE8?logo=opencv&logoColor=white)
![RS-485](https://img.shields.io/badge/bus-RS--485%20·%209600%20bps-555)

<img src="docs/img/render.jpg" alt="Render 3D del Tótem Maestro y los módulos de estacionamiento" width="520">

### [📄 Informe](docs/Informe_BIM.pdf) &nbsp;·&nbsp; [🎞️ Presentación](docs/Presentacion_BIM.pdf) &nbsp;·&nbsp; [📰 Folleto](docs/Folleto_BIM.pdf) &nbsp;·&nbsp; [📎 Anexos](anexos/README.md) &nbsp;·&nbsp; [🌐 Sitio web](https://bicicleteromodularinteligente.free.nf/?i=1)

</div>

---

## Índice

- [Sobre el proyecto](#sobre-el-proyecto)
- [Cómo funciona](#cómo-funciona)
- [Arquitectura](#arquitectura)
- [Rentabilidad](#rentabilidad)
- [Opcionales y continuidad](#opcionales-y-continuidad)
- [Documentación](#documentación)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Enlaces y códigos QR](#enlaces-y-códigos-qr)
- [Equipo](#equipo)

## Sobre el proyecto

El **BIM** es un sistema de estacionamiento para bicicletas formado por un **Tótem Maestro** y **módulos individuales** que se agregan a demanda. Cada módulo trae integrados su linga de acero, perno y cerrojo, así que el usuario no necesita llevar candado. El acceso se resuelve con **reconocimiento facial**: el rostro es la llave.

| 🔒 Seguridad | 🙂 Identificación | 🖥️ Gestión | 🧩 Modularidad |
|:--:|:--:|:--:|:--:|
| Cierre confirmado por sensores | Sin claves, tarjetas ni candados | Estado de cada módulo desde el tótem | 1 → 2 → 4 → 8 → n módulos |

**Pensado para** universidades, empresas, clubes, gimnasios y organismos públicos.

## Cómo funciona

| Guardar | Retirar |
|---|---|
| 1. Elegís **Guardar** en la pantalla del tótem y mirás a la cámara. | 1. Elegís **Retirar** y te identificás de nuevo. |
| 2. El sistema toma 3 muestras del rostro y asigna un módulo libre. | 2. El tótem compara el rostro con el registro y ubica tu módulo. |
| 3. Apoyás el vehículo: el pedal y un final de carrera detectan su presencia. | 3. El cerrojo se abre: dejás la linga en el gancho y sacás el vehículo. |
| 4. Pasás la linga e insertás el perno en el cerrojo. | 4. Al liberarse el pedal, el módulo vuelve a quedar disponible. |
| 5. El servo cierra y lo confirma: el módulo queda ocupado. | |

<details>
<summary><b>Ver diagramas de flujo</b></summary>
<br>
<img src="anexos/diagramas/flujo_guardado.png" alt="Flujo de guardado" width="48%"> <img src="anexos/diagramas/flujo_retiro.png" alt="Flujo de retiro" width="48%">
</details>

## Arquitectura

```
┌────────────────────────────────────┐
│           TÓTEM MAESTRO            │
│  Raspberry Pi 4 (1 GB)             │
│  Pantalla táctil 3,2" ILI9341      │
│  Cámara USB · Haar + MobileFaceNet │
└─────────────────┬──────────────────┘
                  │  Bus RS-485 semidúplex · 9600 baudios · 8N1
         ┌────────┴─────────┐
┌────────┴───────┐  ┌───────┴────────┐
│   Módulo 1     │  │   Módulo n     │
│ Raspberry Pico │  │ Raspberry Pico │
│ 4 sensores     │  │ 4 sensores     │
│ cerrojo servo  │  │ cerrojo servo  │
│ LCD 16×2 I²C   │  │ LCD 16×2 I²C   │
└────────────────┘  └────────────────┘
```

| Parámetro | Valor |
|---|---|
| Muestras por registro | 3, en un máximo de 12 s |
| Comparación | Similitud coseno, umbral 0,65 |
| Datos biométricos | Locales, se borran al confirmar el retiro |
| Respaldo eléctrico | Baterías Li-ion 3S2P + llave de administración por módulo |

## Rentabilidad

**Para el comercio que invierte** (canon de $200 por hora, 8 h ocupadas por día y módulo, 26 días por mes; inversión de $2.200.000 por tótem + 1 módulo y $750.000 por módulo adicional; tasa del 20 % a 5 años):

| Módulos | Inversión | Recupero | TIR |
|:--:|--:|--:|--:|
| 1 | $2.200.000 | 72,8 meses | −6,1 % |
| 2 | $2.950.000 | 43,2 meses | 12,1 % |
| **3** | **$3.700.000** | **34,8 meses** | **21,5 %** |
| **4** | **$4.450.000** | **30,8 meses** | **27,3 %** |
| **5** | **$5.200.000** | **28,5 meses** | **31,4 %** |
| **6** | **$5.950.000** | **26,9 meses** | **34,4 %** |

La inversión es rentable desde **3 módulos**: el tótem se paga una sola vez y cada módulo que se suma mejora el retorno.

**Para el proyecto (fabricante):** con un costo de $1.837.729 y un precio de $2.200.000 por conjunto, el punto de equilibrio es de **5,07 conjuntos** (se alcanza con la 6.ª venta). Vendiendo 12 conjuntos por año, el VAN a 5 años es de **$11,2 M** y la TIR de **236 %**.

<details>
<summary><b>Ver gráfico del punto de equilibrio</b></summary>
<br>
<img src="anexos/diagramas/punto_equilibrio.png" alt="Punto de equilibrio" width="640">
</details>

> Detalle completo en el capítulo 14 del [informe](docs/Informe_BIM.pdf): costo por módulo (14.7), retorno para el comercio (14.8), ampliación de seguridad (14.9) y mantenimiento programado (14.10).

## Opcionales y continuidad

| Opcional | Detalle |
|---|---|
| 🎥 Seguridad ampliada | Cámara IP de supervisión y alarma por corte de linga: $184.000 por instalación + $23.000 por módulo |
| 🛠️ Mantenimiento programado | Dos visitas preventivas por año: $13.900/mes por instalación + $3.700/mes por módulo. Es opcional y conserva la garantía; los repuestos quedan a cargo del cliente |

**Continuidad del código:** el código fuente se mantiene privado mientras la empresa esté en actividad. Si la empresa quiebra, se disuelve o deja de dar soporte, se liberará como código abierto, con un depósito previo ante un tercero de confianza (inciso 8.9 del informe).

## Documentación

| Documento | Contenido |
|---|---|
| [Informe final](docs/Informe_BIM.pdf) | Escrito completo de la tesina (152 páginas): mercado, diseño, control, visión artificial, software, seguridad, presupuesto, evaluación económica, riesgos e impacto |
| [Presentación (PDF)](docs/Presentacion_BIM.pdf) · [PPTX](docs/Presentacion_BIM.pptx) | Diapositivas de la defensa (15) |
| [Folleto](docs/Folleto_BIM.pdf) | Tríptico A4 doble faz entregado al jurado y al público |
| [Planos](anexos/README.md#planos) | Tótem y módulo |
| [Esquemas eléctricos](anexos/README.md#esquemas-eléctricos) | Tótem y módulo |
| [Diagramas](anexos/README.md#diagramas) | Arquitectura de software, flujos, alimentación, punto de equilibrio |

## Estructura del repositorio

```
Bicicletero-Inteligente-Modular-BIM-/
├── docs/
│   ├── Informe_BIM.pdf          # Informe final (152 páginas, 17 capítulos)
│   ├── Presentacion_BIM.pdf     # Diapositivas de la defensa (15)
│   ├── Presentacion_BIM.pptx    # Presentación editable
│   ├── Folleto_BIM.pdf          # Tríptico A4 doble faz
│   └── img/                     # Logos, render y códigos QR
└── anexos/                      # Planos, esquemas eléctricos y diagramas
```

> El código fuente del sistema no se publica en este repositorio.

## Enlaces y códigos QR

| Sitio web del proyecto | Este repositorio |
|:--:|:--:|
| <img src="docs/img/qr_sitio.png" alt="QR al sitio web" width="200"> | <img src="docs/img/qr_repositorio.png" alt="QR a este repositorio" width="200"> |
| [bicicleteromodularinteligente.free.nf](https://bicicleteromodularinteligente.free.nf/?i=1) | [github.com/Juli130/Bicicletero-Inteligente-Modular-BIM-](https://github.com/Juli130/Bicicletero-Inteligente-Modular-BIM-) |

## Equipo

| | |
|---|---|
| **Autores** | Diego H. de la Rosa · Julián Cuello |
| **Tutor** | Ing. Mario Bugallo |

<div align="center">
<br>
<sub>Facultad de Ingeniería · Universidad Nacional de Lomas de Zamora · Noviembre 2026</sub>
</div>
