### Relaciones
En `@OneToMany`, usaremos `@JoinColumn` con el nombre de la clase y sufijo `_id`. Por ejemplo si la clase es `Carrera` y tiene una lista de `Materia`, quedaría así:

```java
@JoinColumn(name = "carrera_id")
private List<Materia> listadoMaterias = new ArrayList<>();
```

La única excepción sería que nos interese tener una relación bidireccional, en ese caso no usaríamos `@JoinColumn`.
 
### Cascada
Para `@ManyToMany`, nada.
Para el resto: `cascade = CascadeType.ALL, orphanRemoval = true`.

### Tipos de datos
No usaremos ninguna annotation específica, dejaremos todo como viene por defecto. Solo usaremos `@Column` cuando querramos configurar algo.

**Casos especiales**
* Para fechas, utilizaremos siempre `LocalDate`.
* Para enums, utilizaremos la annotation `@Enumerated`.
* Para textos largos, utilizaremos la annotation `@Type(type="text")`.

 ### Getters y setters
* Para atributos booleanos, usaremos `is` y `set`. En este caso, no pondremos `es` como prefijo (para que no quede `isEsNuevo`).
* Para todo lo demás, usaremos `get` y `set`.