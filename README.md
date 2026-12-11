# Crucible

> Un **estándar abierto para describir y simular bancos de test** — el
> gemelo digital del banco.

Crucible nace para una idea simple: **poder probar software de test sin
el hardware**. En vez de depender de un multímetro, una fuente, un
osciloscopio, una cámara térmica y un DAQ físicos para desarrollar y
validar tu secuenciador, describes **el comportamiento** de esos
dispositivos en un fichero y un *runtime* los simula, hablando el
protocolo correcto por el transporte correcto, como un banco real.

La analogía es Simulink: ahí describes *cómo se comporta un motor* y un
runtime lo simula. Aquí describes *cómo se comporta un Keithley 2400* — o
una cámara térmica, o un fixture custom — y el runtime lo sirve. La
diferencia: un dispositivo de test es, en el 90 % de los casos, una
**máquina de estado con respuestas** (recibe un comando o una escritura a
un registro, muta su estado, devuelve algo) — no física continua.
Empezamos por ahí.

Un dispositivo real no soporta clientes: expone protocolos. Crucible hace
lo mismo, así que funciona con pyvisa, LabVIEW, MATLAB, C# o un simple
`netcat` sin código específico para ninguno:

```
cliente ──VISA──► TCPIP0::127.0.0.1::5025::SOCKET
                  *IDN?              → Keithley,2400,0,1.0
                  MEAS:VOLT:DC?      → +5.000018E+00
```

## Tres capas, no una

Un banco de test no es solo instrumentos SCPI por TCP. Es una mezcla
heterogénea de dispositivos, protocolos y transportes. Crucible separa
las tres capas que el diseño inicial confundía:

- **Dispositivo** (perfil): QUÉ hace — comportamiento, estado, modelos.
- **Protocolo**: CÓMO se habla — SCPI, Modbus, serial custom, etc.
- **Transporte**: POR DÓNDE — TCP, GPIB, USB, serial, PXI.

Un Keithley 2400 es el mismo dispositivo hable SCPI por GPIB, TCP o
USB-TMC. Una cámara térmica habla Modbus, no SCPI. Un fixture custom
habla un protocolo serial ad-hoc. El formato los describe a todos; el
runtime de referencia los sirve.

## El banco entero, no el instrumento aislado

Los nodos del banco no guardan números sino **señales evaluables en el
tiempo**: el motor corre a 1 kHz y aun así un osciloscopio puede muestrear
a 1 GS/s. Eso permite modelar dispositivos acoplados por señales reales y
disparados entre sí — un banco, no una colección de simuladores
independientes. Es el hueco que PyVISA-sim no cubre.

## Qué es y qué no es

- **Es un estándar**: un **formato declarativo** (perfil de dispositivo +
  topología de banco) + un **contrato** (protocolo sobre transporte) + un
  **runtime de referencia** que lo ejecuta. Cualquier herramienta de test
  —Anvil, TestStand, OpenTAP— lo consume sin saber que es simulado.
- **No es un driver ni un VISA**: no reemplaza la capa de transporte; se
  alinea con VISA (mismos transportes, resource strings) pero va más
  allá: simula el comportamiento del dispositivo, no solo lo transporta.
- **No es Simulink**: no simula física continua compleja. Modela
  dispositivos como máquinas de estado con respuestas y un modelo de
  comportamiento (al principio tablas/fórmulas; después, si hace falta,
  código).
- **No es un adorno de Anvil**: es un proyecto aparte, licencia
  Apache-2.0, consumible por cualquier secuenciador. Anvil será su primer
  cliente, no su dueño.

## Un secuenciador real midiendo contra un instrumento que no existe

Verificado el 2026-08-12. [Anvil](https://github.com/anlaco/anvil) corre su
secuencia de smoke SCPI sin saber que al otro lado no hay un Keithley:

```
=== scpi_demo: paso ===
  [paso] medir_voltaje_scpi: SCPI medido: 4.501385029307777 V
```

Tres terminales. En este repo:

```sh
cargo build
./target/debug/crucible perfiles/keithley_2400_demo.yaml
```

Y en el de Anvil, con los guests ya compilados
(`cargo build --target wasm32-wasip2 -p ejecutor_pasos -p motor`):

```sh
wasmtime -S cli -S tcp=y -S inherit-network=y \
  target/wasm32-wasip2/debug/ejecutor_pasos.wasm

wasmtime -S cli -S tcp=y -S inherit-network=y --dir=. \
  target/wasm32-wasip2/debug/anvil-guest.wasm ejemplos/scpi.yaml
```

El perfil de la demo es
[`perfiles/keithley_2400_demo.yaml`](perfiles/keithley_2400_demo.yaml): el
Keithley de referencia con el estado inicial ya configurado, porque el paso de
Anvil mide sin configurar nada antes. El fichero explica por qué.

Nadie escribió código para que estas dos piezas se entendieran: Anvil manda
`MEASURE:VOLTAGE?` porque es SCPI, y Crucible responde porque es SCPI.

## Estado

**En desarrollo, y con dos linajes recién unidos.** El 2026-08-11 se
absorbió **InstruSim**, un proyecto hermano con la misma tesis: aportó el
motor (señales en el tiempo, SCPI a fondo con IEEE 488.2, modelos de DMM y
fuente, capa de red y CLI). Crucible aportaba el formato, el marco de tres
capas y el posicionamiento como estándar.

**El SCPI ya está unificado**: hay uno solo, en `instrusim-scpi`, y lo comparten
los dispositivos descritos en YAML y los instrumentos escritos en Rust. Siguen
conviviendo dos runtimes, que es el siguiente paso. Ver
[ADR-0003](docs/adr/0003-absorcion-de-instrusim.md) para el plan de
consolidación y qué queda por hacer.

- **Manual de uso**: <https://anlaco.github.io/Crucible/> — instalar, arrancar
  un banco, conectar tu software y describir instrumentos. Fuente en
  [`docs/manual/`](docs/manual/).
- Formato: [`docs/diseno/`](docs/diseno/) — [arquitectura](docs/diseno/arquitectura.md),
  [perfil de dispositivo](docs/diseno/formato-de-perfil.md) (ejemplos SCPI,
  Modbus y serial custom), [topología de banco](docs/diseno/topologia-de-banco.md).
- Motor: [`docs/PLAN.md`](docs/PLAN.md) — arquitectura y fases del linaje InstruSim.
- Roadmap: [`docs/roadmap.md`](docs/roadmap.md).

Decisiones de fondo en [`docs/adr/`](docs/adr/):
- [`0001`](docs/adr/0001-estandar-declarativo-apache-separado-de-anvil.md)
  — estándar declarativo, Apache, separado de Anvil.
- [`0002`](docs/adr/0002-separacion-de-capas-transporte-protocolo-dispositivo.md)
  — separación de capas transporte / protocolo / dispositivo.
- [`0003`](docs/adr/0003-absorcion-de-instrusim.md)
  — absorción de InstruSim y plan de consolidación.

## Requisitos

- Rust estable (1.90 o superior)
- Python con `pyvisa` para la suite de integración

## Licencia

Copyright (C) 2026 Angel Laforga Olabarria (ANLACO). Ver [NOTICE](NOTICE).

Apache-2.0. Elegida a propósito: que se linken y adopten como referencia
(sin el copyleft del AGPL del producto Anvil). Ver
[`docs/adr/0001-estandar-declarativo-apache-separado-de-anvil.md`](docs/adr/0001-estandar-declarativo-apache-separado-de-anvil.md).

"ANLACO" y "Solder" son marcas: ver [TRADEMARKS.md](TRADEMARKS.md). Los textos de licencia están pendientes
de revisión por un abogado de propiedad intelectual.
