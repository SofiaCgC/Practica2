# Práctica 2 - Unreal Engine 5 | Sofia Cabot gutierrez-Cabello

Proyecto de un juego de **Pinball 3D** desarrollado en Unreal Engine 5 utilizando Blueprints y física realista, ambientado en un escenario Arcade con iluminación dinámica y efectos de *game feel*.

## Tabla de controles

### Controles del Pinball (`IMC_pinball`)
| Input Action | Tecla | Botón Arcade | Mando XInput (Opcional) | Acción |
| :--- | :--- | :--- | :--- | :--- |
| `blipper_izqd` | Flecha Izquierda (`Left`)  | Activar flipper izquierdo |
| `blipper_dcha` | Flecha Derecha (`Right`) | Activar flipper derecho |
| `lanzador` | Flecha Arriba (`Up`)  | Impulsar lanzador |
| `reinicio` | `R` | Reiniciar partida / bola |

### Controles del personaje en el escenario (`FirstPerson`)
| Input Action | Tecla | Acción |
| :--- | :--- | :--- |
| `IA_Move` | `W` / `A` / `S` / `D` | Moverse por el escenario Arcade |
| `IA_Look` / `IA_MouseLook` | Ratón | Mover la cámara |
| `IA_Jump` | `Espacio` | Saltar |

## Valores físicos finales

### Bola (`bola` - Static Mesh / Physics)
* **Mass (Masa):** `0.5kg`
* **Linear Damping:** `0.01`
* **Angular Damping:** `0.0`
* **Gravity Enabled:** `True`

### Material físico (`Physical Material`)
* **Friction (Fricción):** `0.05`
* **Static Friction:** `0.0`
* **Restitution (Rebote):** `0.75`

## Mejoras implementadas (Game Feel y Escenario)
* **Audio de impacto:** Reproducción inmediata del efecto *ding* (`Play Sound 2D`) en cada golpe a un bouncer.
* **Iluminación reactiva:** Destello simultáneo de 5 `Point Lights` configuradas como *Movable* al golpear un bouncer (se encienden durante 0.2 s y vuelven a 0.0).
* **Camera Shake:** Micro-sacudida de cámara (`BP_CameraShakeBouncer` basado en `DefaultCameraShakeBase` con `PerlinNoiseCameraShakePattern`) integrada en la cadena de colisión.
* **Música de fondo:** Pista ambiental en formato `.wav` en bucle continuo (*Looping*) integrada en el nivel *Arcade*.
* **Sistema de puntuación:** Suma automática de puntos (**+50** por impacto) y actualización en tiempo real mediante `Text Render`.
