### Backlog

Trabajaremos con _Projects_ de GitHub, utilizando las columnas por defecto. Las nuevas issues irán a **To do**, y por cada iteración moveremos a la columna **Planificado** las tareas que nos comprometamos a afrontar durante la iteración.

En la columna **In progress** deberá estar siempre lo que estemos haciendo en el momento. Nadie debería tener más de una issue en esta columna.

Cada usuario deberá tener una imagen de perfil que lo identifique.

### Iteraciones

Tendrán una duración de 2 semanas, tomando como inicio los días jueves. Al principio de la iteración tendremos una reunión de planificación y al final una de retrospectiva. En la semana del medio y en el día de tutorías haremos una _standup meeting_.

### Compromiso de tiempo

Semanalmente, nos comprometemos a destinarle esta cantidad de horas al proyecto:

* **Fede:** 6 horas.
* **Juan:** 10 horas.
* **Vale:** 14 horas.
* **Nati:** 5 horas.

### Flujo de trabajo

Seguiremos el flujo conocido como _feature branch flow_, explicado en detalle [aquí](https://ingsw-sarmiento.github.io/2018/09/20/trabajando-en-equipo-con-git.html).

Para nombrar las ramas utilizaremos una versión reducida del nombre de la issue, en minúsculas y separando las palabras con guiones. Como prefijo deberá estar el número de issue. Por ejemplo si se llama `Crear una carrera` y es la issue número 8, el nombre de la rama podría ser `8-crear-carrera`.

Al crear el _pull request_ pondremos como primera línea de la descripción `Closes #8`, siendo 8 el número de la issue que estemos cerrando. Una vez aprobado el _pull request_, cerraremos la rama.

### Proceso de revisión

Al finalizar una tarea crearemos un _pull request_ en el repositorio, proponiendo dos revisores al momento de subirlo. 

Criterios mínimos para aprobar una revisión:
* la descripción debe comenzar con `Closes #n`, siendo `n` el número de issue;
* todo código de dominio debe estar acompañado por sus tests;
* si la issue tiene un componente visual, debe incluirse una captura de pantalla que muestre el trabajo realizado;
* no tener faltas de ortografía;
* intentar no mezclar español con inglés, excepto para las cosas "estándar" (_getters_, _setters_, métodos que tengan que ver con la base de datos, objetos de bibliotecas, etc);
* el código debe estar formateado según los parámetros de [EditorConfig](https://editorconfig.org/) que definamos.
