# Resumen examen Entornos (1.1 a 3.4)

Si vas justo de tiempo, repasa primero las tablas y la sección de trampas del final.

## Bloque 1: desarrollo de software

### La máquina

Piensa en una cocina: el programa es la receta guardada en un cajón y el proceso es esa receta cocinándose ahora mismo.

- **Programa**: instrucciones guardadas en disco, sin hacer nada.
- **Proceso**: ese programa cargado en memoria y ejecutándose. Si abres dos veces el Bloc de notas, hay un programa y dos procesos.
- **Aplicación**: uno o varios programas pensados para el usuario (un navegador).
- **Algoritmo**: los pasos para resolver algo, sin lenguaje. Cuando los escribes en VB.NET o Java, ya es un programa.
- **Al hacer doble clic**: el sistema operativo busca el ejecutable, lo copia a la RAM, reserva la pila (variables locales) y el montón (objetos), pone en el PC la primera instrucción y la CPU empieza.
- **CPU** (el cocinero): la unidad de control lee cada orden y manda; la ALU suma y compara; el reloj marca el ritmo; los registros son lo que tiene en la mano (PC = siguiente instrucción, IR = la actual).
- **Buses** (los cables): el de direcciones dice **dónde**, el de datos lleva **qué** (va en los dos sentidos) y el de control dice **qué hacer** (leer o escribir).
- **Ciclo de instrucción**: primero se **busca** la instrucción en memoria y luego se **ejecuta**. Se repite hasta el final del programa.

### Del código al programa

| Código | Qué es | Extensión | ¿Se ejecuta? |
| --- | --- | --- | --- |
| Fuente | Lo que escribes | .vb, .java, .c, .py | No |
| Objeto | Traducido pero incompleto | .obj, .o | No |
| Ejecutable | Programa terminado | .exe | Sí |

El **compilador** revisa tu código y lo traduce. El **enlazador** junta tus trozos con las bibliotecas. Ejemplo: tú usas `printf` pero no escribes su código; el compilador deja el hueco y el enlazador lo rellena.

- **Léxico**: ¿las palabras son válidas?
- **Sintáctico**: ¿la frase está bien construida? (falta un `;`)
- **Semántico**: ¿tiene sentido? (usas una variable que no has declarado)

Biblioteca **estática**: se copia dentro del ejecutable. **Dinámica** (.dll, .so): va aparte y se carga al ejecutar.

|  | Compilado | Interpretado |
| --- | --- | --- |
| Traduce | Una vez, antes | Cada vez que se ejecuta |
| Se entrega | Ejecutable | Código fuente |
| Errores de escritura | Todos al compilar | Al llegar a la línea |
| Velocidad | Más rápido | Más lento |
| Ejemplos | C, C++, Go, Rust | Python, JavaScript, PHP |

**Máquina virtual de sistema**: un ordenador completo simulado (VirtualBox, VMware, Hyper-V); anfitrión, invitado e hipervisor. **De proceso**: ejecuta programas de un lenguaje en cualquier sistema (JVM, .NET).

### Lenguajes

- **Nivel**: máquina y ensamblador son bajo nivel (dependen del procesador); el resto, alto nivel.
- **Generación**: 1.ª binario, 2.ª ensamblador, 3.ª Java/C/VB.NET (dices cómo), 4.ª SQL (dices qué), 5.ª Prolog (hechos y reglas).
- **Paradigma**: imperativo/estructurado (secuencia, selección, iteración; C, Pascal), orientado a objetos (Java, C#, VB.NET), declarativo (SQL, Prolog).

### Fases del desarrollo

| Fase | Se obtiene |
| --- | --- |
| 1. Análisis | Documento de requisitos |
| 2. Diseño | Esquemas de partes, datos y pantallas |
| 3. Codificación | Código fuente y ejecutable |
| 4. Pruebas | Errores encontrados y corregidos |
| 5. Documentación | Manuales (se escribe en todas las fases) |
| 6. Explotación | Programa funcionando en el cliente |
| 7. Mantenimiento | Nuevas versiones (la fase más larga) |

- **Requisito funcional** = qué hace. **No funcional** = cómo o en qué condiciones (rapidez, seguridad). Debe ser claro y comprobable.
- **Mantenimiento**: correctivo (arregla fallos), adaptativo (cambia el entorno), perfectivo (mejora o añade), preventivo (ordena código para evitar fallos).

### Modelos

| Modelo | Idea | Cuándo |
| --- | --- | --- |
| Cascada | Fases en orden, una vez | Todo claro desde el principio |
| Iterativo e incremental | Por vueltas: mejora y añade | Cliente con dudas |
| Espiral | Vueltas analizando riesgos | Proyectos grandes y caros |
| Ágil | Ciclos muy cortos con el cliente | Equipo pequeño, cliente accesible |

**Scrum**: sprints de 1 a 4 semanas, product backlog, reunión diaria; roles Product Owner, Scrum Master y equipo. **Kanban**: tablero con columnas y límite de tareas en curso.

![Diagrama interno de un computador](Entornos_diagrama_computador.png)

### Ampliación: cómo ejecuta la CPU un programa

| Registro | Para qué |
| --- | --- |
| PC | Dirección de la siguiente instrucción |
| IR / RI | Instrucción que se está ejecutando |
| MAR / DM | Dirección de memoria a la que se accede |
| MDR / RM | Dato o instrucción que entra o sale de memoria |
| ACC | Acumulador: guarda resultados |
| SP | Puntero de pila |
| FLAGS | Estado: Z = es cero, N = es negativo |

Cada instrucción se hace en dos mitades.

**Búsqueda (traer la orden):**

1. El PC dice en qué casilla está.
2. Esa dirección pasa al MAR y sale por el bus de direcciones, con la orden LEER.
3. La RAM devuelve la instrucción por el bus de datos, y llega al MDR.
4. Se copia al IR y el PC suma 1, para apuntar a la siguiente.

**Ejecución (hacer la orden):**

1. La unidad de control la decodifica: entiende qué pide.
2. Se traen los datos que necesita.
3. Se hace: la ALU calcula, o se lee o escribe en memoria, o se usa un periférico.
4. Se guarda el resultado y se actualizan los flags.

**Ejemplo (7 + 5):**

1. `CARGAR 5`: el 7 de la casilla 5 va al ACC.
2. `SUMAR 6`: la ALU suma el 5 de la casilla 6; ACC = 12.
3. `GUARDAR 7`: el 12 se escribe en la casilla 7.
4. `MOSTRAR 7`: el 12 sale al monitor.
5. `FIN`: el sistema operativo libera la memoria.

Ojo: los apuntes dicen que cada casilla de RAM guarda **un byte**; la animación y el dibujo lo simplifican a "una palabra".

### Ampliación: compilador frente a intérprete

**Compilador (C):** `suma.c` → compilador → `suma.o` → enlazador + bibliotecas → `suma.exe`.

1. Preprocesador: pega los `#include`.
2. Análisis léxico: corta el texto en tokens.
3. Análisis sintáctico: gramática y árbol (falta un `;`).
4. Análisis semántico: tiene sentido (variable sin declarar).
5. Código intermedio y optimización.
6. Generación de código: el fichero objeto, con huecos.
7. Enlazador: rellena los huecos con las bibliotecas.

El fichero objeto es `.o` en Linux y `.obj` en Windows.

**Intérprete (JavaScript en el navegador):** el navegador descarga el código fuente y su motor (V8, SpiderMonkey) va leyendo, traduciendo y ejecutando línea a línea. No crea ningún ejecutable, así que al recargar la página vuelve a traducir.

Ejemplo: si la línea 10 usa una variable que no existe, lo anterior se ejecuta y el fallo sale al llegar a la 10, en la consola (F12). La compilación **JIT** traduce las partes que más se repiten para ir más rápido.

## Bloque 2: clases y objetos

**Clase** = molde. **Objeto** = cada pieza creada con `New`. Una variable solo apunta al objeto: dos variables pueden apuntar al mismo.

- **Encapsulación**: el atributo es privado y solo se toca por una puerta que comprueba. Ejemplo: `libro.Paginas = -5` debe dar error porque la propiedad (o el setter) lo valida. El constructor asigna por la propiedad para que también valide.
- **Constructor**: si escribes uno, desaparece el vacío por defecto y `New Libro()` sin datos deja de funcionar.
- **Composición en código** ("tiene un"): el todo crea la parte y no la deja salir, como la biblioteca con sus préstamos.
- **Memoria**: en `Dim l As New Libro()`, la variable `l` está en la pila y el libro en el montón. Si nadie apunta al libro, el recolector lo borra.
- **Herencia** ("es un"): un Libro **es un** Material, así que recibe lo que tiene Material y añade lo suyo.

| VB.NET | Java | Para qué |
| --- | --- | --- |
| Inherits | extends | Heredar |
| Implements | implements | Cumplir una interfaz |
| MustInherit | abstract class | No se crean objetos de ella |
| MustOverride | abstract (método) | La hija está obligada a escribirlo |
| Overridable | (por defecto) | Se puede redefinir |
| Overrides | @Override | Redefinir |
| MyBase | super | Llamar a la madre |
| Me | this | El objeto actual |
| Shared | static | De la clase, no del objeto |

**Polimorfismo**: la misma llamada hace cosas distintas según el objeto real.

```vbnet
Dim m As Material = New Libro()
m.MostrarFicha()   ' se ejecuta la versión de Libro
```

- El tipo **declarado** (Material) decide qué puedes llamar. Se comprueba al compilar.
- El tipo **real** (Libro) decide qué versión se ejecuta. Se decide al ejecutar.

|  | Clase abstracta | Interfaz |
| --- | --- | --- |
| Atributos y código | Sí | No (solo firmas) |
| Cuántas puede usar una clase | Una | Varias |
| Expresa | "Es un" | "Sabe hacer" |

## Bloque 2: diagramas de clases

La caja tiene tres partes: **nombre**, **atributos** y **operaciones**. Visibilidad: `+` public, `-` private, `#` protected. Formato: `- titulo : String`, `+ Prestar(p : Persona) : Boolean`. Cursiva = abstracta; subrayado = Shared/static; «interface» = interfaz.

| Relación | Dibujo | En el código |
| --- | --- | --- |
| Asociación | Línea continua | Atributo |
| Agregación | Rombo hueco en el todo | Las partes llegan de fuera y sobreviven |
| Composición | Rombo relleno en el todo | El todo las crea y mueren con él |
| Dependencia | Discontinua, flecha abierta | Parámetro o variable local |
| Herencia | Continua, triángulo hueco hacia la madre | Inherits / extends |
| Realización | Discontinua, triángulo hueco hacia la interfaz | Implements |

Cómo distinguirlas, un ejemplo de cada una:

- **Asociación**: un Préstamo conoce a una Persona.
- **Agregación**: la Biblioteca tiene Libros. Si cierra, los libros siguen existiendo.
- **Composición**: la Biblioteca tiene Préstamos. Si desaparece, desaparecen con ella.
- **Dependencia**: un método recibe una Impresora, la usa y la olvida.
- **Herencia**: un Libro es un Material.
- **Realización**: un Libro cumple la interfaz Prestable.

* **Multiplicidad**: `1` exactamente uno, `0..1` opcional, `*` o `0..*` cualquiera, `1..*` al menos uno. Se lee en dos frases, una por sentido.
* **Navegabilidad** (flecha): desde qué lado se llega al otro. Extremo `1` = un atributo; extremo `*` = una lista.
* **Del enunciado al diagrama**: sustantivos = clases o atributos; verbos = métodos; lo que se puede calcular no se guarda.
* Del diagrama sale solo el esqueleto. La **ingeniería inversa** no distingue agregación de composición ni saca multiplicidades exactas.
* **Biblioteca**: agrega libros y personas, compone préstamos. Préstamo se asocia con un Libro y una Persona.

## Bloque 3: diagramas de comportamiento (hasta 3.4)

### Qué diagrama responde a qué (3.1)

| Pregunta | Diagrama | Sujeto |
| --- | --- | --- |
| ¿Qué puede hacer cada usuario? | Casos de uso | El sistema visto desde fuera |
| ¿En qué orden se llaman los objetos? | Secuencia | Un escenario concreto |
| ¿Quién está conectado con quién? | Comunicación | Los objetos de un escenario |
| ¿Cómo fluye un proceso? | Actividad | Un proceso |
| ¿Por qué situaciones pasa un objeto? | Estados | Un solo objeto |

### Casos de uso (3.2 y 3.3)

- **Actor** = un papel externo (Bibliotecaria, no "Ana"). Puede ser otro sistema o un reloj. Tu propia base de datos no es actor.
- **Principal** inicia (izquierda); **secundario** responde (derecha).
- **Caso de uso** = objetivo completo, verbo en infinitivo + complemento (Prestar libro). El diagrama no indica orden.
- La línea actor–caso es de **comunicación**, sin punta.

| Relación | ¿Siempre? | Línea | Flecha |
| --- | --- | --- | --- |
| include | Sí | Discontinua | Del base al incluido |
| extend | Solo si hay condición | Discontinua | Del que extiende al base |
| Generalización | Es una variante | Continua, triángulo hueco | Del específico al general |

Para elegir, pregúntate: **¿pasa siempre?**

- Sí → **include**. Prestar libro **siempre** comprueba el socio. Flecha: de Prestar libro a Comprobar socio.
- Solo a veces → **extend**. Reservar libro aparece solo **si** ya está prestado. Flecha: de Reservar libro a Prestar libro.
- Es una forma concreta de otro → **generalización**. Pagar con tarjeta es una forma de Pagar.

**Descripción textual**, seis apartados: nombre, actor principal, precondiciones, escenario principal, escenarios alternativos y postcondiciones. El alternativo del paso 3 se numera 3a.

### Diagramas de secuencia (3.4)

El tiempo va **hacia abajo** y los objetos van a lo ancho. Cada línea de vida se nombra `nombre:Clase` o `:Clase`.

| Elemento | Cómo se dibuja |
| --- | --- |
| Línea de vida | Caja con línea vertical discontinua |
| Activación | Rectángulo estrecho: el objeto está ejecutando |
| Mensaje síncrono | Continua, punta rellena: el emisor espera |
| Mensaje asíncrono | Continua, punta abierta: no espera |
| Respuesta | Discontinua, punta abierta, de vuelta |

- La activación va en el que **recibe** y acaba cuando devuelve el control.
- En una llamada asíncrona no hay respuesta: el aviso de fin es otro mensaje asíncrono.
- Los mensajes deben ser operaciones que existan en las clases.

**Fragmentos**: `alt` = caminos excluyentes (If/Else); `opt` = solo si se cumple (If sin Else); `loop` = repetición. La condición va entre corchetes.

Ejemplos de fragmentos: `alt` = si el libro está libre se presta, **si no** se avisa; `opt` = **si** hay retraso se pone multa; `loop` = **por cada** libro de la lista.

## Los diagramas, dibujados

### Relaciones entre clases

```mermaid
classDiagram
direction LR
Prestamo -- Persona : asociación
Biblioteca o-- Libro : agregación
Biblioteca *-- Prestamo : composición
Impresora ..> Libro : dependencia
Material <|-- Revista : herencia
IPrestable <|.. Libro : realización
```

**Cómo saber cuál es, preguntando en orden:**

1. ¿Se puede decir "A **es un** B"? → **herencia** (triángulo hacia B). Si B es una interfaz → **realización** (igual, pero discontinua).
2. ¿A **tiene** B como parte? Si B muere con A → **composición** (rombo relleno). Si B sobrevive → **agregación** (rombo hueco).
3. ¿A solo **guarda una referencia** a B? → **asociación** (línea simple).
4. ¿A solo **usa** B un momento, sin guardarlo? → **dependencia** (discontinua con flecha).

## Ejercicio tipo examen: la biblioteca

**Enunciado (resumido):** una biblioteca pequeña quiere guardar sus libros y las personas registradas. Cada préstamo es de un libro y una persona, y dura 15 días. No se presta si el libro no está en el catálogo, la persona no está registrada o el libro ya está prestado.

**Cómo resolverlo:**

1. Subraya los sustantivos: libro, persona, préstamo y biblioteca son clases. Título o teléfono son atributos.
2. Subraya los verbos: prestar, devolver y dar de alta son métodos.
3. Une las clases y pregunta: ¿la parte existe sin el todo? Libros y personas sí (agregación); préstamos no (composición).
4. Pon la multiplicidad en los dos extremos.
5. Las reglas ("no se presta si…") van dentro de `Biblioteca.Prestar`.

```mermaid
classDiagram
class Biblioteca {
  +DiasDePrestamo : Integer = 15
  +AltaLibro(l Libro)
  +AltaPersona(p Persona)
  +Prestar(l, p) Prestamo
  +Devolver(pr Prestamo)
  +LibrosDisponibles() List
  +PrestamosVencidos(hoy) List
}
class Libro {
  -titulo : String
  -autor : String
  -anio : Integer
  -prestado : Boolean
  +Prestar()
  +Devolver()
  +EstaDisponible() Boolean
}
class Prestamo {
  -fechaInicio : Date
  -fechaFin : Date
  -devuelto : Boolean
  +MarcarDevuelto()
  +Dias() Integer
  +EstaVencido(hoy) Boolean
}
class Persona {
  -nombre : String
  -direccion : String
  -telefono : String
  +ToString() String
}
Biblioteca "1" o-- "0..*" Libro
Biblioteca "1" o-- "0..*" Persona
Biblioteca "1" *-- "0..*" Prestamo
Prestamo "0..*" --> "1" Libro
Prestamo "0..*" --> "1" Persona
```

**Cómo leer este diagrama, línea por línea:**

- **Rombo hueco hacia Libro:** una biblioteca tiene de 0 a muchos libros, y los libros pueden existir sin ella.
- **Rombo hueco hacia Persona:** lo mismo con las personas registradas.
- **Rombo relleno hacia Prestamo:** la biblioteca crea los préstamos, y desaparecen con ella.
- **Flecha de Prestamo a Libro:** cada préstamo es de **1** libro; un libro puede tener **0..\*** préstamos a lo largo del tiempo.
- **Flecha de Prestamo a Persona:** cada préstamo es de **1** persona; una persona puede tener **0..\*** préstamos.

La flecha indica quién conoce a quién: el préstamo sabe su libro, pero el libro no guarda sus préstamos.

**Dentro de cada caja:** arriba el nombre, en medio los datos (`-`, privados) y abajo lo que sabe hacer (`+`, público).

### Casos de uso

```mermaid
flowchart LR
A["👤 Bibliotecaria"]
subgraph S["Sistema Biblioteca"]
  U1(["Dar de alta socio"])
  U2(["Prestar libro"])
  U3(["Devolver libro"])
  U4(["Buscar libro"])
  U5(["Comprobar socio"])
  U6(["Registrar reserva"])
  U7(["Buscar por autor"])
end
A --- U1
A --- U2
A --- U3
A --- U4
U2 -. "«include»" .-> U5
U6 -. "«extend»" .-> U2
U7 -- "generalización (es una variante)" --> U4
```

**Cómo leerlo:**

- El **muñeco** es el papel de quien usa el sistema; el **rectángulo** es el sistema; cada **óvalo** es algo que se puede hacer.
- Las líneas continuas del muñeco dicen: la bibliotecaria participa en esto.
- **include:** cada vez que presta un libro, se comprueba el socio. La flecha sale de Prestar libro.
- **extend:** al prestar, **a veces** se registra una reserva (si ya está prestado). La flecha sale de Registrar reserva.
- **Triángulo:** Buscar por autor es una forma concreta de Buscar libro.

**Para hacerlo tú:** 1) quién usa el sistema; 2) qué quiere conseguir, con verbos; 3) qué pasa siempre (include) y qué a veces (extend).

### Secuencia

```mermaid
sequenceDiagram
participant V as :Ventana
participant B as :Biblioteca
participant L as :Libro
participant P as :Prestamo
V->>+B: 1: Prestar(l, p)
B->>+L: 2: EstaDisponible()
L-->>-B: true o false
alt disponible
  B->>+P: 3: New(l, p, inicio, fin)
  P-->>-B: 
  B->>+L: 4: Prestar()
  L-->>-B: 
  B-->>V: préstamo
else si no
  B-->>V: error: ya prestado
end
deactivate B
```

**Cómo leerlo, de arriba abajo:**

1. La ventana le pide a la biblioteca: `Prestar(l, p)`.
2. La biblioteca pregunta al libro si está disponible, y el libro responde true o false.
3. **Si está disponible:** la biblioteca crea un préstamo nuevo.
4. Después marca el libro como prestado con `Prestar()` y devuelve el préstamo a la ventana.
5. **Si no:** devuelve el error "ya prestado", sin crear nada.

Línea continua = "haz esto"; discontinua = "aquí tienes la respuesta". El rectángulo estrecho marca cuánto tiempo está trabajando cada objeto. En el `alt` solo ocurre uno de los dos caminos. Las comprobaciones de catálogo y persona se omiten para simplificar.

**Para hacerlo tú:** pon los objetos arriba, escribe las llamadas en orden y comprueba que cada mensaje sea un método de la clase que lo **recibe**.

### De diagrama a código

```vbnet
Public Function Prestar(l As Libro, p As Persona) As Prestamo
    If Not l.EstaDisponible() Then
        Throw New InvalidOperationException("Ya está prestado")
    End If
    Dim pr As New Prestamo(l, p, Date.Today, Date.Today.AddDays(15))
    l.Prestar()
    _prestamos.Add(pr)   ' composición: lo crea y lo guarda
    Return pr
End Function
```

## Practica tú: un gimnasio

Un gimnasio guarda socios y actividades. Un socio se inscribe en actividades; cada inscripción guarda la fecha. No se puede inscribir si la actividad está llena. Haz las clases, las relaciones y el caso de uso antes de mirar la solución.

**Solución:** clases Gimnasio, Socio, Actividad e Inscripcion. Gimnasio agrega socios y actividades y compone inscripciones. Cada Inscripcion conoce 1 Socio y 1 Actividad. Caso de uso "Inscribir socio" con include de "Comprobar plazas".

## Trampas típicas

- Que compile no significa que funcione.
- "No declarado" lo avisa el compilador; "no se encuentra la función" al montar, el enlazador.
- Compilar o interpretar depende de la herramienta: Python *normalmente* se interpreta.
- Incremental añade partes; iterativo mejora lo que hay.
- El rombo va en el todo, nunca en la parte.
- include apunta al incluido; extend apunta al base.
- `alt` es excluyente: si pasan las dos cosas, no es un alt.

## Autotest

Tapa las respuestas y contesta.

1. ¿Se puede ejecutar un .obj?
2. Sale un Windows nuevo y hay que tocar el programa: ¿qué mantenimiento es?
3. "Solo la bibliotecaria da de alta socios": ¿funcional o no funcional?
4. Una biblioteca crea sus préstamos y no existen sin ella: ¿qué relación es?
5. `Dim m As Material = New Libro()`: ¿qué método se ejecuta si es Overridable?
6. "Prestar libro" siempre comprueba el socio: ¿include o extend?
7. ¿Qué línea y punta tiene una respuesta en secuencia?

**Respuestas y por qué:**

1. **No.** El .obj está traducido pero incompleto: falta que el enlazador añada lo de las bibliotecas.
2. **Adaptativo.** El programa no fallaba; ha cambiado su entorno.
3. **No funcional**, porque pone una condición de seguridad sobre quién puede hacerlo. Lo funcional sería "dar de alta socios".
4. **Composición.** El todo crea las partes y no viven sin él: rombo relleno.
5. **El de Libro** (si lo redefine con Overrides). Manda el objeto real, no el tipo de la variable.
6. **include**, porque pasa siempre.
7. **Discontinua con punta abierta**, del que responde al que llamó.
