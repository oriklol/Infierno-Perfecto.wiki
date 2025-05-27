# 🎮 Propuesta del Videojuego – *Infierno Perfecto*

**Fecha de presentación original:** 21/04/2024  
**Integrantes:**  
- Matías Lamensa  
- Ciro Maratea  

---

## 📘 Índice

1. [Introducción](#introducción)  
2. [Temas a Investigar](#temas-a-investigar)  
3. [Descripción del Juego](#descripción-del-juego)  
   - [Trama y Concepto](#trama-y-concepto)  
   - [Aspecto Visual](#aspecto-visual)  
   - [Controles del Juego](#controles-del-juego)  
   - [Mecánicas](#mecánicas)  
   - [Reglas y Objetivos](#reglas-y-objetivos)  
   - [Diseño de Niveles](#diseño-de-niveles)  
   - [Personajes Jugables y PNJs](#personajes-jugables-y-pnjs)  
   - [Bendiciones](#bendiciones)  
4. [Multijugador](#multijugador)  
5. [Inspiraciones y Aportes](#inspiraciones-y-aportes) 

---

## 🧭 Introducción

**Objetivo:**  
Desarrollar un RPG cooperativo en 2D para PC con historia, inspirado en obras como *La Divina Comedia*, *la geometría sagrada* y el videojuego *Hylics*. Se usará Java 8 (update 241) y el framework **LibGDX (v1.12.1)**.

**Alcance del Proyecto:**  
- **Deseable:** 9 niveles (los círculos del infierno), 4 personajes jugables, tiendas entre niveles, mini-jefes y un jefe final (Caos). Incluye sistema de decisiones con consecuencias morales (pecados y bendiciones).
- **Mínimo:** 5 niveles, 4 personajes, sistema básico de bendiciones y pecados, jefes y finales múltiples.

---

## 🔍 Temas a Investigar

- **Frameworks:** Uso avanzado de LibGDX  
- **Mapeo de niveles:** Uso de Tiled  
- **Assets:** Sprites, tilesets, animaciones  
- **Audio:** Bancos de sonidos libres, integración de audio en LibGDX  
- **Control de versiones:** Git y GitHub

---

## 🎭 Descripción del Juego

### Trama y Concepto

*Infierno Perfecto* sigue a dos elegidos por Dios que deben descender a través de los círculos del infierno para derrotar al Caos. A lo largo del juego, enfrentan enemigos, toman decisiones morales (pecados vs bendiciones) y se acercan a uno de dos finales posibles, según su camino espiritual.

### Aspecto Visual

- Estilo 2D en tercera persona (solo se ven manos de los jugadores).  
- Arte dividido entre el orden (clases iniciales, estética divina) y el caos (estética psicodélica y macabra).  
- Dibujos y animaciones hechos a mano para representar el caos.

![image](https://github.com/user-attachments/assets/25ddb03f-63fa-48c0-8b9a-8b361f080072)
- Ejemplo de estilo grafico a seguir.

![image](https://github.com/user-attachments/assets/90be850c-1bf3-4540-b286-fc41e8020ff0)
- Ejemplo de concepto visual que queremos que el juego tenga

![image](https://github.com/user-attachments/assets/eaaa9cd0-7f9f-4ccd-b8a6-f60dbcf69e02)
- UI que usamos como ejemplo

![image](https://github.com/user-attachments/assets/e830ed41-3825-4b8f-a833-0743b3adc616)
- UI que diseñamos nosotros para el proyecto

### Controles del Juego

- **Mouse:** Interacción con menús, combate, tienda.  
- **Teclado:**  
  - Flechas: Navegar acciones de combate.  
  - Espacio: Seleccionar / continuar.  
  - Esc: Menú de pausa.  
  - M: Ver mapa del piso.

### Mecánicas

- **Combate por turnos:** Jugadores primero, luego enemigos.  
- **Fé:** Se gasta al usar bendiciones, se regenera tras combates.  
- **Sistema de mejoras:** Manzana (cura), Pecado (más poder, menos vida), Bendición (ataque especial, gasta fé).  
- **Decisiones:** Impactan el final del juego.

### Reglas y Objetivos

- Derrotar enemigos en cada nivel.  
- Tomar decisiones morales estratégicas.  
- Derrotar al jefe final (Caos) y desbloquear uno de los dos finales.

### Diseño de Niveles

Los niveles representan los 9 círculos del Infierno de Dante:  
1. Limbo (tutorial)  
2. Lujuria  
3. Gula  
4. Codicia  
5. Ira  
6. Herejía  
7. Violencia  
8. Fraude  
9. Traición  

Cada uno incluye enemigos únicos, un mini-jefe y una tienda de decisiones.

### Personajes Jugables y PNJs

**Clases Jugables:**  
- **Peleador:** Ataque cuerpo a cuerpo.  
- **Mágico:** Alto daño con bendiciones.  
- **Escudador:** Defensa y vida alta.  
- **Soporte:** Bendiciones defensivas, ayuda al equipo.

**PNJs:**  
- Comerciante (en tiendas)  
- Demonios/Pecadores (enemigos comunes)  
- Jefes (cada piso)  
- Dios (aparece esporádicamente)

### Bendiciones

## ✨ Bendiciones (Habilidades Especiales)

Las **bendiciones** son habilidades especiales que los jugadores pueden obtener una vez por nivel. Se utilizan durante el combate y consumen **Fé**. La selección es aleatoria y única para cada jugador.

### Lista de Bendiciones Disponibles

- **🪽 Beso de ángel:**  
  Cura 10 puntos de salud al aliado seleccionado.

- **🍎 Peso de la gula:**  
  Envenena el sistema digestivo del enemigo durante 3 turnos, causando una pérdida del 16% de su salud por turno.

- **🧪 Desgarro contagioso:**  
  Ataca a todos los enemigos quitando 10 PS a cada uno. Tiene un 33% de probabilidad de envenenarlos por 1 turno, causando 20% de daño adicional.

- **✝️ Perdona mis pecados:**  
  El enemigo queda inmovilizado durante un turno al cargar con el peso simbólico de la cruz.

- **🛡️ Castigo al bárbaro:**  
  Obliga a los próximos ataques enemigos a dirigirse al jugador que la utilizó.

- **💨 Último aliento:**  
  Golpea 4 veces al enemigo seleccionado, infligiendo 15 PS por cada impacto (total de 60 PS si acierta todos).

- **🛡️ Sálveme, perdóneme:**  
  Crea un escudo para un aliado, anulando el próximo ataque recibido.

- **🔥 Siente mi dolor, sufre mis penas:**  
  Causa al enemigo una cantidad de daño igual al último daño recibido por el jugador que la activa.

- **🔄 Rotación mediana:**  
  Intercambia la posición del jugador con su compañero. El siguiente ataque afectará la posición original.

- **💘 Líbrame de amor:**  
  Elimina todos los efectos adversos en el aliado seleccionado.

- **💃 Danza con el Diablo:**  
  Aumenta un 20% el daño del próximo ataque del jugador a cambio de sacrificar 40 PS.

- **🔔 En el nombre del padre, del hijo y del espíritu santo:**  
  Ataque devastador que inflige 77 PS a un enemigo. Requiere un turno de carga y otro de recuperación.

- **🌀 Reorientación áurea:**  
  Reduce en un 15% la potencia del próximo ataque enemigo.

- **🎲 Todo o nada:**  
  Obliga al enemigo seleccionado a usar una acción de ataque en su siguiente turno.

- **🩸 Sacrificio digno:**  
  Ataque potente que inflige 50 PS. Tiene un 25% de probabilidad de envenenar al enemigo. Si lo logra, el usuario también recibe el efecto de veneno como castigo divino.

---

> ⚠️ Las bendiciones se seleccionan al final de cada nivel, durante la visita a la tienda. El jugador puede optar por una bendición, un pecado (mejora ofensiva que sacrifica salud) o una manzana (cura total).

---

## 🤝 Multijugador

El juego se juega en modo cooperativo, con dos jugadores conectados en red, cumpliendo roles complementarios y decidiendo juntos las estrategias y caminos morales.

---

## 💡 Inspiraciones y Aportes

- **Hylics:** Estilo gráfico, combate por turnos, sistema de habilidades especiales.  
- **Slay the Spire:** Estructura de mapa, decisiones estratégicas.  
- **Hades:** Progresión por pisos del inframundo, mecánicas de tienda.  
- **Inscryption:** Selección de caminos y consecuencias.
- **JOJO's Bizarre Adventure:** Estilo de arte conceptual.

