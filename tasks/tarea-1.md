# Tarea 1 - Levantar una aplicacion Flask desde cero

## Objetivo tecnico

Poner en marcha el proyecto en tu entorno local, entender para que sirve cada pieza minima del setup y verificar que la aplicacion responde en el navegador.

En esta primera clase no alcanza con "hacerlo andar". Tienes que empezar a distinguir que problema resuelve cada paso: aislamiento del entorno, instalacion de dependencias, arranque del servidor y renderizado de una plantilla HTML.

## Preparacion

Para instalar dependencias y ejecutar el proyecto, sigue el `README.md`.

## Consigna

1. Instala las dependencias y levanta la aplicacion siguiendo el `README.md`.

2. Abre la aplicacion en el navegador y comprueba que responde correctamente.

3. Modifica la vista base y verifica el cambio:

   Edita `templates/index.html`, cambia al menos el `<title>` y el `<h1>`, guarda y recarga la pagina.

   Este paso existe para que veas la relacion concreta entre archivo fuente, servidor y resultado en navegador. Codigo que no observas, no lo entendes.

## Preguntas de reflexion tecnica

1. Que problema concreto resuelve el entorno virtual en un proyecto Python?
 R= Evita conflictos de versiones entre diferentes proyectos. Permite que el Proyecto A use Flask 2.0 y el Proyecto B use Flask 3.0 en la misma máquina sin que choquen.

2. Que diferencia hay entre instalar `Flask` globalmente y hacerlo dentro de `.venv`?
R= Globalmente, Flask está disponible para cualquier script del sistema, pero ensucia el entorno raíz. En .venv, Flask solo existe para ese proyecto específico, manteniendo tu sistema limpio y el proyecto portable.

3. Por que `requirements.txt` forma parte del proyecto y no de tu maquina personal?
R= Permite que cualquier otra persona (o un servidor en la nube) pueda recrear exactamente el mismo entorno de ejecución instalado las dependencias necesarias con un solo comando.

4. Cuando ejecutas `python app.py`, que archivo actua como punto de entrada y por que?
R=  Actúa como punto de entrada porque es el script que contiene la instancia de la aplicación Flask (app = Flask(__name__)) y el servidor web que "escucha" las peticiones.

5. Que relacion hay entre la ruta `/`, la funcion `inicio()` y el archivo `templates/index.html`?
 R= La ruta / es la dirección URL que solicita el usuario; Flask la vincula con la función inicio() (el controlador) para que esta procese la lógica y finalmente devuelva el archivo templates/index.html (la vista) al navegador.

6. Que evidencia te da la terminal de que el servidor arranco correctamente?
R= Verás un mensaje que dice Running on http://127.0.0.1:5000 junto con el modo (Debug: on/off). Esto confirma que el proceso está activo y esperando conexiones.

7. Si cambias el HTML y el navegador muestra otra cosa, que te demuestra eso sobre el flujo entre backend y frontend en este proyecto?
R= Demuestra que el backend (Flask) es quien sirve los archivos. Si el navegador no muestra el cambio, puede ser por caché del navegador o porque el servidor no ha recargado el archivo, confirmando que el frontend es solo una representación de lo que el backend envía.

## Entregable

La tarea se considera completa si puedes demostrar estas cuatro cosas:

1. El entorno virtual esta creado y activado.
2. Las dependencias se instalaron desde `requirements.txt`.
3. La aplicacion corre en tu maquina y responde en el navegador.
4. Modificaste `templates/index.html` y podes señalar exactamente donde se refleja ese cambio.

## Cierre

No estas aprendiendo a tipear comandos. Estas empezando a construir criterio tecnico. Si hoy entiendes que levanta el servidor, de donde salen las dependencias y por que Flask encuentra esa plantilla, entonces arrancaste bien. Simple no significa superficial.
