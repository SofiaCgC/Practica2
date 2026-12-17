PRACTICA 2- UNREAL ENGINE 5 | SOFIA CABOT 
Proyecto de un juego de Pinball 3D desarrollado en Unreal Engine 5 utilizando Blueprints y física realista, ambientado en un escenario Arcade con iluminación dinámica y efectos de game feel.
Características principales;
	- Física y control de la bola: Rebote realista, impulso en bouncers y movimiento de flippers mediante Enhanced Input System.
  - Sistema de puntuación: Suma automática de puntos (+50 por cada impacto en un bouncer) y actualización en tiempo real mediante Text Render
Feedback sensorial (Game Feel):
  - Audio de impacto: Reproducción inmediata del efecto ding (Play Sound 2D) en cada golpe
  - Iluminación reactiva: Destello simultáneo de 5 Point Lights configuradas como Movable al golpear un bouncer (se encienden durante 0.2 s y vuelven a 0.0)
  - Camera Shake: Micro-sacudida de cámara (BP_CameraShakeBouncer basado en DefaultCameraShakeBase con PerlinNoiseCameraShakePattern) integrada en la cadena de colisión
  - Música de fondo: Pista ambiental en formato .wav en bucle continuo (Looping) integrada en el nivel Arcade

CONTROLES
- R : reinicio
- Flechas izq y dcha para los flippers
- Flecha de arriba para el lanzador
- MOVIMIENTO AWSD para andar por el escenario
