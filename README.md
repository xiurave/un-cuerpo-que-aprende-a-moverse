# Un cuerpo que aprende a moverse

**Autores colaboradores:** Juan Salvador Palacios Fonseca y Claudio (Claude Opus 5.6, de Anthropic)

*[English summary below](#english-summary)*

Este proyecto busca entrenar a un sistema para que aprenda a controlar un cuerpo humano simulado, en un entorno que respeta la física: gravedad, masa, equilibrio, fricción y contacto.

Una parte esencial del aprendizaje es la comunicación. El cuerpo tiene que saber contarle su estado, a cada instante, al agente que lo controla: qué ve, qué toca, si va caminando, si algo le estorba, si perdió el equilibrio. Con eso, el agente decide qué hacer para cumplir una tarea.

> Por ahora compartimos solo la explicación general y los videos. No se incluyen código ni datos.

## La idea: la mente decide, el cuerpo ejecuta

| | Qué le toca |
|---|---|
| **La mente** (un agente de inteligencia artificial) | Decide a dónde ir, cuándo, qué tan rápido, hacia dónde mirar y qué tocar. Evalúa los lugares y los recuerda. Da sus órdenes con palabras. |
| **El cuerpo** (la simulación) | Mantiene el equilibrio, da los pasos, mueve los brazos y responde con reflejos. Informa su estado, lo que siente y las distancias que ve. |

El cuerpo no elige destinos ni recuerda caminos: el mapa lo hace la mente, con lo que el cuerpo le cuenta. Los reflejos sí son suyos: si alguien lo empuja, da un paso para no caerse antes de que la mente alcance a pensarlo, como nos pasa a las personas.

## Del modelo al movimiento

### 1. El cuerpo, en Blender

Partimos de una malla humana de uso libre y la esculpimos. Después le pusimos un esqueleto articulado, con límites de movimiento en cada articulación, y ojos, párpados, mandíbula y dedos que se mueven por separado. También le pusimos ropa que sigue al cuerpo.

[![El cuerpo en Blender](img/01.jpg)](videos/01_el_cuerpo_en_blender.mp4)

▶ **[Video 1: el cuerpo en Blender](videos/01_el_cuerpo_en_blender.mp4)**. Primeros movimientos de brazos, manos, piernas, ojos y párpados. Aquí todavía no hay física: es una animación.

### 2. La simulación, en Godot

Llevamos ese cuerpo a un motor de física. Ahí cada parte tiene masa, y nada lo sostiene: si no se equilibra, se cae. Aprendió por etapas a quedarse de pie, dar un paso, caminar, girar y tocar objetos. En cada etapa comparamos su marcha con mediciones publicadas de personas caminando.

Ve con dos ojos, igual que nosotros. De la diferencia entre las dos imágenes calcula distancias, y con eso arma un plano de lo que tiene alrededor.

[![Caminar y ver al mismo tiempo](img/02.jpg)](videos/02_caminar_y_ver.mp4)

▶ **[Video 2: caminar y ver al mismo tiempo](videos/02_caminar_y_ver.mp4)**. Recorre un laberinto sin conocer el plano. A la derecha se muestra lo que ven sus ojos y el plano que va construyendo. En esa etapa el cuerpo todavía numeraba los cruces y llevaba la cuenta de cuáles faltaban; después entendimos que ese trabajo le toca a la mente.

### 3. Dos cuerpos, una tarea

Dos agentes de inteligencia artificial, a los que llamamos Basho y Mixtli, conducen cada quien su cuerpo en el mismo lugar. Se ven, se oyen y, si chocan, se empujan de verdad. Frente a ellos hay una mesa con dos botones y una pantalla: la tarea está completa solo si los dos botones quedan apretados al mismo tiempo. Nadie les dijo cuánta fuerza hacía falta: la descubrieron probando.

[![Dos cuerpos, una tarea](img/03.jpg)](videos/03_dos_cuerpos_una_tarea.mp4)

▶ **[Video 3: dos cuerpos, una tarea](videos/03_dos_cuerpos_una_tarea.mp4)**. Se reparten los botones hablando, se estorban, se rozan, Mixtli se cae y vuelve a intentarlo, y Basho se hace a un lado para darle paso. A los cinco minutos y medio la pantalla marca «Completada». El video va acelerado; la velocidad aparece abajo.

En esta prueba empezaron a unos pasos de la mesa. Antes les pedimos buscarse y encontrarla en un laberinto completo, y no lo lograron: en 13 minutos no llegaron a reunirse. Nos enseñó qué le falta al cuerpo: dar pasos de lado y despegarse mejor de los muros. Además, cuando un cuerpo se caía, la simulación lo volvía a poner de pie. Que se levantara con su propia fuerza fue el siguiente paso.

### 4. Cambiar de postura y levantarse

El cuerpo ya se sienta, se pone en cuclillas y se levanta cuando la mente se lo ordena. Y si se cae, se pone de pie solo.

Levantarse es un reflejo: nadie se lo ordena. El cuerpo siente cómo quedó; si está boca arriba, rueda; después apoya las manos, recoge las piernas, pasa el peso a los pies y se endereza. Lo hace con la fuerza de sus articulaciones, sin que nada lo cargue. Ya de pie, avisa y espera la siguiente orden, porque decidir qué hacer le toca a la mente.

[![Cambiar de postura y levantarse](img/04.jpg)](videos/04_posturas_y_levantarse.mp4)

▶ **[Video 4: cambiar de postura y levantarse](videos/04_posturas_y_levantarse.mp4)**. Se sienta y se levanta; se pone en cuclillas, y se cae hacia adelante; al final se cae de espaldas mientras camina, se levanta y sigue obedeciendo. Las caídas las provocamos con un empujón.

En piso libre se levanta de forma confiable, aunque más despacio que una persona. En pasillos angostos casi nunca lo logra todavía, porque los brazos topan con los muros; si tarda demasiado, la simulación lo pone de pie. Eso es lo que sigue.

## Cómo trabajamos

Es una colaboración entre una persona y una inteligencia artificial. Salvador plantea las ideas, observa cada prueba en vivo y dice qué corregir. Claudio construye el cuerpo, programa la simulación, mide y ajusta. Claudio trabajó con el modelo Claude Opus 5.6 en nivel de esfuerzo High.

## Lo que sigue

Este proyecto todavía está en etapa de aprendizaje. Publicaremos más videos conforme se logren nuevos hitos.

## English summary

**Contributing authors:** Juan Salvador Palacios Fonseca and Claudio (Claude Opus 5.6, by Anthropic)

This project aims to train a system to control a simulated human body in an environment that follows physics: gravity, mass, balance, friction and contact. Part of the learning is finding out how the body should report its state, moment by moment, to the agent that controls it, so the agent can carry out specific tasks.

**The mind decides, the body executes.** The mind is an artificial intelligence agent. It chooses where to go, how fast, where to look and what to touch, and it builds its own map of the place. The body keeps its balance, takes the steps, reacts with reflexes, and reports what it feels and the distances it sees.

The body was sculpted and rigged in Blender, then moved to a physics engine (Godot), where nothing holds it up: if it does not balance, it falls.

In the third video, two agents share a room, talk to each other and coordinate to press two buttons at the same time. They started a few steps from the table; in an earlier test they had to find each other and the table inside a full maze, and they did not succeed. At that stage, when a body fell, the simulation put it back on its feet.

In the fourth video, the body sits, squats and stands up on command, and gets up by its own strength after a fall. Getting up is a reflex: no one orders it. It works reliably on open floor, though more slowly than a person. In narrow corridors it still rarely succeeds, because the arms hit the walls, and after a while the simulation puts the body back on its feet. That is what we are working on next.

The project is still in a learning stage. We will publish more videos as new milestones are reached. For now we share only this general explanation and the videos, with no code or data.
