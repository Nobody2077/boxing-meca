<div align="center">

# 🥊🤖 Boxing Meca

**Boxeo de robots en primera persona, controlado con tu propio cuerpo.**
Tus dos brazos reales mueven los brazos de tu robot 3D: la webcam los sigue con visión por computadora.

![Estado](https://img.shields.io/badge/estado-en_desarrollo-E8A33D?style=for-the-badge)
![Versión](https://img.shields.io/badge/versión-0.6-3D9DB8?style=for-the-badge)
![Plataforma](https://img.shields.io/badge/navegador-100%25_local-74E2F7?style=for-the-badge)

<img src="capturas/01_primera_persona.jpg" width="100%" alt="Vista en primera persona: el rival KR-07 Bruto frente a tus puños, con el HUD holográfico de integridad, energía y daño">

</div>

> **Esta es la vitrina del juego.** Aquí hay capturas y una descripción técnica. El código y el modelo
> 3D del robot no se publican.

---

## Qué es

Un juego de boxeo de robots que se juega **sentado frente a la webcam**. No hay mando: lanzas golpes con tus
brazos de verdad, te cubres con los puños a la cara e inclinas el torso para esquivar y para caminar por el ring.
Todo corre en el navegador y **sin internet**: ni la cámara ni tus movimientos salen de tu PC.

<p align="center">
  <img src="capturas/02_tercera_persona.jpg" width="100%" alt="Vista en tercera persona: los dos robots se golpean en el ring y aparece un COMBO x2">
</p>

## Cómo funciona

- **Visión por computadora:** **MediaPipe Pose** detecta en tiempo real tus hombros, codos y manos. Una
  calibración de 3 s aprende tu postura de guardia.
- **Golpes reconocidos por el movimiento:** recto, gancho de costado y uppercut, según la trayectoria de tu mano.
  Golpes al cuerpo o a la cara, con giro de torso y rotación del puño.
- **Rival con IA:** jab, directo, gancho y uppercut con aviso previo, combos de hasta 3 golpes, fintas y
  contragolpes. **Se adapta a ti**: si te cubres mucho, ataca al cuerpo; si lanzas muchos golpes, se cubre más.
  Tres dificultades.
- **HUD holográfico:** integridad, energía, daño por zona del robot y una vista externa del ring.
- **Física de golpes:** impacto con peso, rebote, y los puños no atraviesan al rival.
- **Modo teclado** para jugar sin cámara (las capturas de esta vitrina se tomaron así).

<p align="center">
  <img src="capturas/03_menu.jpg" width="80%" alt="Menú de inicio: iniciar con cámara, probar con teclado, ver controles y opciones">
</p>

**Tecnologías:** JavaScript · three.js · MediaPipe Pose · WebGL · Python (servidor local)

## Próximos pasos

- Dos jugadores en red local.
- Robot de diseño 100 % propio, modelado en Blender.

---

<sub>Proyecto personal y sin fines de lucro. El diseño del robot está inspirado en un robot de película; por eso
el modelo 3D no se publica. © 2026 Juan Cristian Yujra · ver [AVISO](AVISO.md).</sub>
