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
