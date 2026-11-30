# 🐕 Gran Derby de Galgos — Canódromo Virtual

Simulador web interactivo de carreras de galgos con sistema de apuestas a **3 lugares**, pista ovalada con **vallas**, **público animado** en las gradas y **efectos de sonido** generados con Web Audio API.

**Juego creado por Juan Ernesto Pilier Rijo**

---

## Características principales

* **Pista ovalada con vallas:** Recorrido en HTML5 Canvas con animación procedural de galgos, salto sobre vallas, sombras dinámicas, partículas de polvo y posiciones en vivo.
* **Apuestas a 3 lugares:** Selecciona tu galgo, define el monto de tu apuesta y compite por entrar en el podio.
* **Público y audio dinámico:** Gradas con espectadores animados y motor de audio integrado (campana de salida, pasos, salto, aplausos y fanfarria de victoria) con botón para activar o silenciar.
* **Historial de partidas:** Registro de tus últimas jugadas y resultados en pantalla.

---

## Tabla de pagos

| Posición final | Multiplicador | Resultado |
| :--- | :---: | :--- |
| 🥇 **1er Lugar** | **x2.8** | Premio mayor |
| 🥈 **2do Lugar** | **x1.4** | Recupera lo apostado + extra |
| 🥉 **3er Lugar** | **x0.6** | Recupera parte de la apuesta |
| ❌ **4to Lugar** | **x0** | Pierdes la apuesta |

---

## Cómo jugar

1. Abre el archivo `index.html` en tu navegador o accede a la versión desplegada en la web.
2. Elige un galgo y el monto a apostar.
3. Pulsa **¡Apostar y Correr!** para iniciar la carrera.
4. Observa la carrera, revisa el podio oficial de los 3 primeros lugares y consulta tu saldo e historial.

---

## Tecnologías utilizadas

* **HTML5** (estructura y `<canvas>`)
* **CSS3** (diseño adaptable y estilizado del panel)
* **JavaScript** (lógica de simulación, física de salto, sistema de apuestas y Web Audio API)
