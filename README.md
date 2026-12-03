# Cafetera interactiva ESPRESSO-FPGA

Representación didáctica de un controlador de espresso de siete estados.
Muestra la bomba, la humectación, el remojo, la dosificación y el nivel relativo
de la taza. Incluye un banco secuenciador con estado, tiempo y selección capturada.

La web ejecuta un modelo JavaScript del contrato del proyecto. No simula VHDL
ni recibe datos en vivo de la FPGA. El estudiante confirmó el funcionamiento
del proyecto físico en una Nexys 4 DDR el 3 de diciembre de 2026.

## Abrir

La dirección pública se indica en la descripción del repositorio y en su sección
Deployments / github-pages. También se puede abrir index.html sin instalar paquetes.
oscuro.html ofrece el tema oscuro. Todo funciona en el navegador, sin servidor propio.

## Usar

- Inicio (I): comenzar la preparación.
- Confirmar (C): volver a ESPERA desde FINALIZADO o recuperar ERROR con sensores válidos.
- Reset (R): reiniciar y pausar.
- +1 s (N): avanzar un segundo del sistema.
- Pausar/Reanudar y velocidad: controlar la demostración.
- Agua, temperatura lista, dosis larga y modo real: cambiar las entradas.

Los siete estados son ESPERA, VERIFICAR, PREINFUSION, REMOJO, DOSIFICAR,
FINALIZADO y ERROR. La dosis y el modo se capturan juntos al salir de VERIFICAR.
Cambiar esos interruptores durante las etapas activas conserva sus duraciones.
La falta de agua durante la preparación lleva a ERROR y apaga la bomba.

La taza indica progreso relativo. No mide mililitros, presión ni temperatura
analógica y no controla una cafetera real. La simulación del RTL se verifica
por separado con Vivado/XSIM.

## Créditos

Biblioteca gráfica [Anatomy](https://github.com/wheresryan22/anatomy), de Ryan,
licencia MIT incluida en LICENSE-anatomy.txt. La aplicación incluye la atribución
en su pie. Asistencia de OpenAI Codex en la construcción del modelo y de la vista.

Publicación estática mediante GitHub Pages, desde la raíz de la rama main.
