### Backlog

Trabajaremos con _Projects_ de GitHub, utilizando las columnas por defecto. Las nuevas issues irán a **To do**, y por cada iteración moveremos a la columna **Planificado** las tareas que nos comprometamos a afrontar durante la iteración.

En la columna **In progress** deberá estar siempre lo que estemos haciendo en el momento. Nadie debería tener más de una issue en esta columna.

Cada usuario deberá tener una imagen de perfil que lo identifique.

### Iteraciones

Tendrán una duración de 2 semanas, tomando como inicio los días jueves. Al principio de la iteración tendremos una reunión de planificación y al final una de retrospectiva. En la semana del medio y en el día de tutorías haremos una _standup meeting_.

### Issues

En la descripción de la issue tienen que estar claramente especificados los criterios de aceptación.

### Compromiso de tiempo

Semanalmente, nos comprometemos a destinarle esta cantidad de horas al proyecto:

* **Fede:** 6 horas.
* **Juan:** 10 horas.
* **Vale:** 14 horas.
* **Nati:** 5 horas.
* **Nahuel: ** 5 horas.

### Flujo de trabajo

Seguiremos el flujo conocido como _feature branch flow_, explicado en detalle [aquí](https://ingsw-sarmiento.github.io/2018/09/20/trabajando-en-equipo-con-git.html).

Para nombrar las ramas utilizaremos una versión reducida del nombre de la issue, en minúsculas y separando las palabras con guiones. Como prefijo deberá estar el número de issue. Por ejemplo si se llama `Crear una carrera` y es la issue número 8, el nombre de la rama podría ser `8-crear-carrera`.

Al crear el _pull request_ pondremos como primera línea de la descripción `Closes #8`, siendo 8 el número de la issue que estemos cerrando. Una vez aprobado el _pull request_, cerraremos la rama.

### Proceso de revisión

Al finalizar una tarea crearemos un _pull request_ en el repositorio, proponiendo dos revisores al momento de subirlo. Los criterios de aprobación pueden verse en el archivo [CONTRIBUTING.md](https://github.com/ingsw-sarmiento/libro-matriz-digital/blob/master/.github/CONTRIBUTING.md) que está en la raíz del repositorio.

## Pasos para usar Spring
    
    - La clase que vayamos a querer inyectar debe tener una anotations que la identifique, como por ejemplo vemos en la siguiente imagen con @Component
    [@Component](https://drive.google.com/open?id=10LopaKfwTi_XtLDQ99wD-7aPmMfUcUY1)
    
    - La clase en la que vamos a inyectar otra, la haremos con la anotation @Autowire, el atributo tiene que tener el mismo nombre que la clase pero la primera letra con minuscula, como vemos a continuación
    [@Autowire](https://drive.google.com/open?id=1pf-jTqMCB-XNUgoMmjDj3nOXDfXFILk1)
    
    - Cuando queramos que una clase maneje transacciones la anotaremos con @Transactional además de tener la anotation @Component
    [@Transactional](https://drive.google.com/open?id=1yT5f6vGJp785IjaJ1V8s-2rXoOJwkGGS)
    
    
### Spring con Wicket

    - Para inyectar en una clase que use wicket, como por ejemplo las paginas que extienden de WebPage, se tiene que usar @SpringBean(name="nombre") el name tiene que ser el nombre de la clase pero la primera letra con minuscula, como vemos en la siguiente imagen
    [@SpringBean(name="nomre")](https://drive.google.com/open?id=1c1Bj5ddamayiE2ARn2bE_unWxu5BZD9K)
    
    - En la clase HibernateConfig no debe estar la siguiente linea hibernateProperties.setProperty("hibernate.current_session_context_class", "thread"); o en su defecto comentada.
    [Linea comentada](https://drive.google.com/open?id=1ZkxkjWqgZ3OUGHVdLowlvmb8Wj_XP0iz)
    
### Spring para ejecutar el DataGenerator

    - Primero tendremos ir al HibernateConfig y descomentar la linea anteriormente mencionada o agregarla si no estuviese
    [Linea comentada](https://drive.google.com/open?id=1ZkxkjWqgZ3OUGHVdLowlvmb8Wj_XP0iz)
    
    - Para ejecutar el DataGenerator tendremos que hacer clic derecho en la clase GenerateDataMain, luego ir a "Ran As" y precionamos en "Java Aplicattions"
