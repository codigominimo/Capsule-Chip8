# Capsule-CHIP8

[English](README.md) | **Español**

**Convierte un ROM CHIP-8 en un juego autocontenido que se guarda a sí mismo.**

Capsule-CHIP8 es un emulador de CHIP-8 escrito en Rust que empaqueta un ROM
dentro de su propio ejecutable. El resultado es un solo archivo que puedes copiar
a cualquier sitio: lo abres, juegas, lo cierras y la próxima vez continúas justo
donde lo dejaste. La partida vive dentro del propio ejecutable, sin archivos de
guardado ni de configuración aparte.

| Menú | En juego (`Airplane.ch8`) |
| --- | --- |
| ![Menú con Jugar, Controles, Reiniciar y Salir](docs/menu.png) | ![El ROM Airplane en marcha](docs/game.png) |

## Características

- Un solo ejecutable contiene el emulador, el ROM y la partida.
- Se guarda el estado completo: registros, RAM, stack, timers y pantalla.
- Escritura a prueba de cortes, con dos snapshots alternos validados con CRC32.
- Controles configurables, guardados en el mismo archivo.
- Pitido de 440 Hz para el sound timer del CHIP-8.

## Inicio rápido

Necesitas [Rust](https://rustup.rs). En Linux además hacen falta las cabeceras de
X11/Wayland (`minifb`) y las de ALSA (`rodio`): `libasound2-dev` en
Debian/Ubuntu, `alsa-lib-devel` en Fedora.

```sh
cargo build --release
target/release/capsule-chip8 --pack --rom roms/Airplane.ch8 --out roms/airplane.exe
roms/airplane.exe          # abre el menú
roms/airplane.exe --reset  # reinicia la partida y abre el menú
```

En Windows el juego generado es una aplicación GUI, así que no aparece ninguna
ventana de terminal. `--pack` y la ayuda siguen escribiendo en la consola.

## Controles

| Opción del menú | Acción |
| --- | --- |
| `JUGAR` | Continúa la partida guardada |
| `CONTROLES` | Reasigna las teclas |
| `REINICIAR` | Vuelve al estado de fábrica y entra al juego |
| `SALIR` | Guarda y cierra |

Navega con `Arriba`/`Abajo` y confirma con `Enter`. `F1` abre los controles desde
el menú o desde el juego. `Escape` guarda y cierra.

Las teclas por defecto son `1234 / qwer / asdf / zxcv`. En la pantalla de
controles:

- `Izquierda`/`Derecha` eligen una de las 16 teclas CHIP-8.
- Pulsa la tecla que quieres asignar (`0-9`, `A-Z`, espacio, `Tab`, `Shift`,
  `Ctrl`, `Alt`, `F2`-`F12`, signos y teclado numérico) o recórrelas con
  `Arriba`/`Abajo`. Las flechas solo se asignan recorriéndolas (`UP`, `DN`, `LT`,
  `RT`).
- Si la tecla ya estaba en uso, las dos ranuras se intercambian.
- `F1` o `Enter` guarda y vuelve atrás. `F1`, `Enter` y `Escape` no se pueden
  asignar.

Reiniciar la partida no borra tus controles.

## Cómo funciona

Windows y Linux no permiten que un programa sobrescriba el archivo que está
ejecutando. Por eso el juego arranca como *launcher*: se copia a un temporal,
lanza esa copia con `--inner <ruta original>` y la copia corre el emulador,
dejando el original libre para reescribirse. `capsule-chip8` es esa misma imagen,
así que no hay plantillas ni binarios auxiliares.

El juego generado lleva una sección inyectada, `.capsule`, con la cabecera
`CAPSULE1` (versión 3), el mapa de controles, el ROM y dos snapshots de estado
(A/B). El mapa está en posiciones fijas de la cabecera: 16 bytes en el offset 36
(uno por tecla CHIP-8) y su CRC32 en el offset 52.

Se hace un checkpoint al final de cada frame, al salir y con `--reset`. La
emulación va a unas 600 instrucciones por segundo y los timers a 60 Hz, según el
tiempo transcurrido. Toda escritura va a un temporal que reemplaza al original de
forma atómica, así que matar el proceso a mitad de escritura deja el juego
intacto. Los temporales huérfanos se limpian al arrancar.

## Verificación

```sh
target/release/capsule-chip8 --pack --rom roms/test.ch8 --out roms/test-capsule.exe
cargo run --release --example selftest -- roms/test-capsule.exe
```

Comprueba que registros, RAM, stack, timers y pantalla sobreviven a dos
checkpoints consecutivos y que el ejecutable no cambia de tamaño.

## Limitaciones conocidas

- El patrón de copiar, ejecutar y reescribir puede disparar falsos positivos de
  antivirus. Es inherente a un ejecutable autocontenido que se guarda a sí mismo.
- El patcher PE respeta `VirtualSize` (debe cuadrar con la dirección virtual de
  la siguiente sección) y solo modifica `SizeOfRawData`.
- Un mutex con nombre evita dos instancias del mismo juego a la vez.
- Si no hay dispositivo de audio, el emulador corre sin sonido.

## Licencia

[MIT](LICENSE)
