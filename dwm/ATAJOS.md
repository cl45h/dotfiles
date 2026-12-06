# Atajos de dwm (Super = tecla Windows)

Sacado de `~/.local/src/dwm/config.h` el 2026-10-29.

## Lanzar cosas
| Atajo | Qué hace |
|---|---|
| Super+Enter | terminal (st) |
| Super+Espacio | dmenu (`~/scripts/dmenu.sh`) |
| Super+' | scratchpad: terminal flotante 120x34 que aparece y se esconde |
| Super+Shift+S | captura con selección (flameshot) |
| Super+Ctrl+S | captura de pantalla completa a `~/pix/screenshots/` |
| Super+Shift+I | bloquear pantalla (asciilock) |
| Super+X | menú de energía: bloquear, cerrar sesión, suspender, reiniciar, apagar |
| Super+P | menú de acciones rápidas (capturas, fondo, tema, zoom, no molestar, mixer...) |
| Super+V | portapapeles: elegir de los últimos 200 textos copiados |
| Super+Z | lupa sobre la pantalla (rueda = zoom, Esc = salir) |
| Super+Shift+W | elegir fondo de pantalla (con miniaturas) |
| Super+Shift+T | elegir tema de colores (27 presets o colores del fondo) |
| Super+N | mostrar la última notificación |
| Super+Shift+N | no molestar (pausar notificaciones) |
| Super+F5 | recargar colores de Xresources sin reiniciar |

## Ventanas
| Atajo | Qué hace |
|---|---|
| Super+J / K | pasar el foco a la siguiente / anterior |
| Super+Shift+J / K | mover la ventana un lugar abajo / arriba en la pila |
| Super+F | mandar la ventana enfocada al master (o al revés si ya es master) |
| Super+Q | cerrar la ventana |
| Super+Shift+R | flotante sí / no (ida y vuelta) |
| Super+Shift+C | flotante centrada al 70 % de la pantalla |
| Super+click izq | mover ventana con el mouse |
| Super+click der | redimensionar con el mouse |
| Super+click medio | flotante sí / no |

## Layouts y tamaños
| Atajo | Qué hace |
|---|---|
| Super+W | tile `[]=` (master a la izquierda) |
| Super+E | flotante `><>` |
| Super+R | monocle `[M]` (una a pantalla completa) |
| Super+Y | dwindle `[\]` (fibonacci) |
| Super+I | centeredmaster `\|M\|` (master al centro) |
| Super+T | volver al layout anterior |
| Super+H / L | achicar / agrandar el master (5 %) |
| Super+S / D | más / menos ventanas en el master |
| Super+Ctrl+K / J | agrandar / achicar la ventana enfocada dentro de su columna (paso chico) |
| Super+Ctrl+O | resetear ese tamaño |
| Super+G | mostrar / ocultar la barra |
| Super+- / = | achicar / agrandar los gaps |
| Super+Shift+= | gaps por defecto |
| click izq en el símbolo del layout | siguiente layout |
| click der en el símbolo del layout | monocle |

## Tags (escritorios)
| Atajo | Qué hace |
|---|---|
| Super+1..9 | ir a la tag |
| Super+Shift+1..9 | mandar la ventana a esa tag |
| Super+Ctrl+1..9 | ver esa tag junto con la actual |
| Super+Ctrl+Shift+1..9 | la ventana en esa tag además de la actual |
| Super+Tab | volver a la tag anterior |
| Super+0 | ver todas las tags juntas |
| Super+Shift+0 | la ventana en todas las tags |
| click izq / der en una tag | ir / sumar esa tag |
| Super+click izq / der en una tag | mandar / sumar la ventana a esa tag |

## Monitores
| Atajo | Qué hace |
|---|---|
| Super+, / . | foco al monitor izquierdo / derecho |
| Super+Shift+, / . | mandar la ventana al monitor izquierdo / derecho |

## Sesión
| Atajo | Qué hace |
|---|---|
| Super+Ctrl+Q | reiniciar dwm en caliente (mismo PID, no cierra ventanas, las reagrupa en la tag actual) |
| Super+Shift+Q | salir de dwm (cierra la sesión X) |

## Barra de estado (clicks por bloque)
| Bloque | Izquierdo | Medio | Derecho | Rueda |
|---|---|---|---|---|
| clima | TUI del tiempo | refrescar | notificación | |
| volumen | slider | mute | pavucontrol | ±5 % |
| reloj | calendario (yad) | calcurse (no anda: falta `$TERMINAL`) | ayuda | |
| internet | nmtui (no anda: falta `$TERMINAL`) | | ayuda | |
| temperatura / batería mouse | sin acción | | | |

## Teclas multimedia
XF86AudioRaiseVolume / LowerVolume / Mute: volumen ±5 % y silencio.
