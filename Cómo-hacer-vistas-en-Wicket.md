Todas las vistas comparten un layout, que está definido en `LayoutPage` y básicamente tiene esta forma:

```html
<!DOCTYPE html>
<html>
  <head>
      <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
      <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous">
      <link rel="stylesheet" href="css/main.css" type="text/css" />
      <link rel="icon" href="images/favicon.ico" type="image/x-icon" />
      <title>Libro Matriz Digital</title>
  </head>
  <body>
    <div class="container principal">
      <wicket:child />
    </div>
  </body>
</html>
```

Las vistas que hagamos van a aparecer donde está el tag `<wicket:child />`. Para que eso pase hay que hacer lo siguiente:
* Crear una clase Java que herede de `LayoutPage` y no de `WebPage`.
* Escribir solo el HTML que corresponda a nuestra vista, encerrado por los tags `<wicket:extend>`. Por ejemplo:
```html
<wicket:extend>
  <div class="row">
    <p>Acá está mi HTML que va a ir adentro del layout.</p>
  </div>
<wicket:extend>
```