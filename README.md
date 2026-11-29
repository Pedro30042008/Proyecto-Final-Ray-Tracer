# Proyecto Final: Ray Tracer

## Descripción

Implementación de un Ray Tracer en Java capaz de generar imágenes de escenas tridimensionales mediante el trazado de rayos.

El programa permitirá cargar escenas desde archivos JSON, calcular intersecciones, iluminación y sombras, y distribuir el renderizado entre múltiples hilos.

## Lenguaje de programación

Java

## Requerimientos

- Versión mínima de JDK: 11
- Versión mínima de Maven: 3.2.5

## Compilacion

```bash
$ mvn compile
```

## Pruebas

```bash
$ mvn test
```

## Compilación, pruebas y empaquetado del programa en .jar

```bash
$ mvn package
```

Nota: Para evitar problemas con archivos obsoletos, en caso ded realizar cambios en el código fuente, se recomienda  utilizar en posteriores ejecuciones:

```bash
$ mvn clean package
```

## Ejecución del programa.

```bash
$ java -jar raytracer.jar <nombre_archivo>.json <nombre_archivo>.ppm [--trabajadores N]
```

Tabla de Argumentos:

| Argumento | Parámetro | Obligatoriedad | Función |
|---|---|---|---|
| `<nombre_archivo>.json` | - | Obligatorio | Archivo con terminación `.json` cuyo contenido indica como se verá la imagen. |
| `<nombre_archivo>.ppm` | - | Obligatorio | Archivo con terminación `.ppm` donde se guarda la imagen. |
| `--trabajadores` | `N` | Opcional | Bandera que indica el número de hilos que trabajaran de manera secuencial `[N = 1]`, o de forma paralela `[N > 1]`. |

Nota:

- Los argumentos del programa pueden colocarse en cualquier orden.
- El número de `--trabajadores` se limita al intervalo `N = [1 - 8]`.
- En caso de no colocar la bandera `--trabajadores` se trabajará por default de manera secuencial con `N = 1`.

## Estructura del proyecto:

```text
Proyecto-Final-Ray-Tracer/
  ├── pom.xml
  ├── escenas/
  │    ├── JSON/
  │    │     ├── cuarto_simple.json
  │    │     ├── diferencia_alturas.json
  │    │     ├── dos_esferas.json
  │    │     ├── esfera.json
  │    │     ├── la_pc_llora.json
  │    │     ├── mirame.json
  │    │     ├── muchas_esferas.json
  │    │     ├── salida_lambert.json
  │    │     └── tres_esferas.json
  │    └── Salidas/
  │          ├── PNG/
  │          │    ├── cuarto_simple_s.png
  │          │    ├── diferencia_alturas_s.png
  │          │    ├── dos_esferas_s.png
  │          │    ├── esfera_s.png
  │          │    ├── la_pc_llora_s.png
  │          │    ├── mirame_s.png
  │          │    ├── muchas_esferas_s.png
  │          │    ├── salida_lambert_s.png
  │          │    └── tres_esferas_s.png
  │          └── PPM/
  │               ├── cuarto_simple_s.ppm
  │               ├── diferencia_alturas_s.ppm
  │               ├── dos_esferas_s.ppm
  │               ├── esfera_s.ppm
  │               ├── la_pc_llora_s.ppm
  │               ├── mirame_s.ppm
  │               ├── muchas_esferas_s.ppm
  │               ├── salida_lambert_s.ppm
  │               └── tres_esferas_s.ppm
  └── src/
       ├── main/
       │    └── java/
       │          ├── Main.java
       │          ├── camara/
       │          │      └── Camara.java
       │          ├── geometria/
       │          │      ├── Interseccion.java
       │          │      ├── Objeto3D.java
       │          │      ├── Esfera.java
       │          │      └── Plano.java
       │          ├── io/
       │          │    ├── LectorArgsTerminal.java
       │          │    ├── LectorEscenaJson.java
       │          │    └── EscritorPPM.java
       │          ├── matematicas/
       │          │      ├── VectorR3.java
       │          │      ├── Rayo.java
       │          │      └── Verificador.java
       │          ├── escena/
       │          │      └── Escena.java
       │          ├── iluminacion/
       │          │      └── LuzPuntual.java
       │          └── renderizado/
       │                 ├── Renderizador.java
       │                 └── RenderizadorConcurrente.java
       └── test/
            ├── java/
            │     ├── io/
            │     │    ├── PruebaVisualPPM.java
            │     │    ├── LectorEscenaJsonTest.java
            │     │    └── EscritorPPMTest.java
            │     ├── geometria/
            │     │      ├── TestEsfera.java
            │     │      └── TestPlano.java
            │     ├── matematicas/
            │     │      ├── TestVectorR3.java
            │     │      └── TestRayo.java
            │     └── renderizado/
            │            └── RenderizadorConcurrenteTest.java       
            └── resources/
                  └── escenas/
                         ├── chingode_esferas.json
                         ├── habitacion_geometrica.json
                         ├── prueba_COMPLETA_INTERESANTE.json
                         ├── prueba_dimensiones_corr.json
                         ├── prueba_dimensiones_IMPL-COMPLETAcorr.json
                         ├── prueba_dimensiones_IMPL-COMPLETA_incFov.json
                         ├── prueba_dimensiones_IMPL-COMPLETA_incINT.json
                         ├── prueba_dimensiones_IMPL-COMPLETA_incOBJ.json
                         ├── prueba_dimensiones_inc.json
                         ├── prueba_renderizado_simple.json
                         ├── prueba_sin_imagen_inc.json
                         ├── prueba_sin_luces_corr.json
                         └── prueba_sintaxis_inc.json
```

## Pruebas Unitarias: VectorR3

| Prueba | Tipo(s) | Comportamiento que verifica |
|---|---|---|
| `testConstructor()` | Normal, Frontera e Inválido | Costrucción de un vector donde sus vectores tienen componentes reales finitas y verificando que se modifica `-0.0` a `0`. |
| `testGetters()` | Normal | Obtener las componentes del vector actual. |
| `testSetters()` | Normal, Frontera e Inválido | Modificación de las componentes de un vector con números reales finitos y verificando que se modifica `-0.0` a `0`. |
| `testSuma()` | Normal | Operación suma entre dos vectores. |
| `testResta()` | Normal | Operación resta entre dos vectores. |
| `testProdutoPorUnEscalar()` | Normal | Operación de producto por un escalar entre un vector y un número. Verificando que al multiplicar por el `0` se obtenga el vector nulo `(0, 0, 0)`|
| `testProductoPunto()` | Normal | Operación de producto punto entre dos vectores. Verificando los tres posibles resultados del producto punto; caso positivo, negativo y cero. |
| `testProductoCruz()` | Normal | Operación de producto cruz entre dos vectores. Verificando con algunos casos su funcionamiento y comportamiento. |
| `testNorma()` | Normal | Operación de norma para un vector. Verificando con algunos casos su funcionamiento y comportamiento. |
| `testVectorUnitario()` | Normal y Excepción | Operación de vector unitario para un vector. Verificando que con el vector no se puede definir un vector unitario. |
| `testEsCero()` | Normal | Verifica que el vector cero se identifique como tal y para otros que no sean el vector nulo lo nieguen. |
| `testDesbordamiento()` | Frontera | Verificamos que las operaciones entre vectores notifiquen que hubo un desbordamiento al momento de operar con números muy grandes. |
| `testEquals()` | Normal | Verificamos que se compare correctamente si dos vectores coinciden en sus componentes y devuelva el boolean correcto. |
| `testToString()` | Normal | Verificamos que se obtenga la representción correcta en cadena de texto para un VectorR3. |

## Pruebas Unitarias: Rayo

| Prueba | Tipo(s) | Comportamiento que verifica |
|---|---|---|
| `testConstructor()` | Normal e Inválido | Construcción de un rayo con datos válidos; es decir, vectores no nulos y para la dirección del rayo un vector distinto al vector nulo. |
| `testGetters()` | Normal | Los getters de la clase devuelven los datos correspondientes al rayo actual. |
| `testSetters()` | Normal e Inválido | Los setters de la clase modifican los daatos del rayo conforme a datos válidos; es decir, vectores no nulos y para la dirección del rayo un vector distinto al vector nulo. |
| `testPuntoEnT()` | Normal y Frontera | Evaluar la ecuación del rayo en determinados parámetros `t` nos lleva a un punto determinado del rayo, donde `t = 0` indica el origen del rayo. |
| `testParametroTInvalido()` | Frontera e Inválido | El parámetro `t` del rayo debe ser un número finito real positivo o cero, en otro caso, no se puede evaluar a la ecuación del rayo. |

## Pruebas Unitarias: Esfera

| Prueba | Tipo(s) | Comportamiento que verifica |
|---|---|---|
| testConstructor() | Normal e Inválido | Construcción de una esfera con datos válidos; es decir, vectores no nulos, color con componentes de 0 a 1 y para el radio un número real finito mayor a cero. |
| testGetters() | Normal | Los getters de la clase Esfera devuelven los datos correspondientes a la esfera actual. |
| testSetters() | Normal e Inválido | Modificar los datos de la clase Esfera con datos válidos; es decir, vectores no nulos, color con componentes de 0 a 1 y para el radio un número real finito mayor a cero. |
| testIntersectarRayoNulo() | Inválido | El método intersectar de la clase Esfera inválida intersectar una esfera con un rayo null. |
| testConInterseccionValida() | Normal | El método intersectar de la clase Esfera devuelve la primera intersección de un rayo que intersecta a la esfera, tomando las `t` mayores a cero y comparando el comportamiento de los rayos con la esfera. |
| testSinInterseccionValida() | Frontera | El método intersectar de la clase Esfera devuelve null si no hay una intersección válida del rayo con la esfera; es decir, si `t` es cero, el rayo no toca a la esfera o si la intersección del rayo con la esfera se encuentra detrás del origen del rayo. |


## Pruebas Unitarias: Plano

| Prueba | Tipo(s) | Comportamiento que verifica |
|---|---|---|
| testConstructor() | Normal e Inválido | Construcción de un plano con datos válidos; es decir, vectores no nulos, color con componentes de 0 a 1 y para la normal del plano que sea distinto del vector cero. |
| testGetters() | Normal | Los getters de la clase Plano devuelven los datos correspondientes al plano actual. |
| testSetters() | Normal e Inválido | Modificar los datos de la clase Plano con datos válidos; es decir, vectores no nulos, color con componentes de 0 a 1 y para la normal del plano que sea distinto del vector cero. |
| testIntersectarRayoNulo() | Inválido | El método intersectar de la clase Plano inválida intersectar un plano con un rayo null. |
| testConInterseccionValida() | Normal | El método intersectar de la clase Plano devuelve la primera intersección de un rayo que intersecta a al plano, tomando las `t` mayores a cero y comparando el comportamiento de los rayos con el plano. |
| testSinInterseccionValida() | Frontera | El método intersectar de la clase Plano devuelve null si no hay una intersección válida del rayo con el plano; es decir, si `t` es cero, el rayo no toca al plano, si la intersección del rayo con el plano se encuentra detrás del origen del rayo o si hay una infinidad de intersecciones del rayo con el plano. |

## Pruebas Unitarias: LectorEscenaJson

| Prueba | Tipo(s) | Comportamiento que verifica |
|---|---|--|
| debeRechazarJsonMalformado() | Inválido y Excepción | Verifica que se lance IllegalArgumentException con mensaje alusivo a JSON inválido cuando el archivo tiene errores de sintaxis. |
| debeLeerDimensionesDeEscenaCompleta() | Normal | Lee un archivo JSON válido y comprueba que el ancho y el alto de la escena coincidan con los valores esperados. |
| debeRechazarDimensionesNegativas() | Inválido y Excepción | Verifica que se lance IllegalArgumentException indicando el problema en ancho cuando las dimensiones son negativas o incorrectas. |
| debeRechazarJsonSinImagen() | Inválido y Excepción | Comprueba que se rechace con IllegalArgumentException un JSON sintácticamente válido al que le falta el campo obligatorio de imagen. |
| debeRechazarArchivoInexistente() | Inválido y Excepción | Verifica que se lance IOException al intentar leer una ruta de archivo que no existe. |
| debeRechazarFovInvalido() | Frontera, Inválido y Excepción | Verifica que se lance IllegalArgumentException con referencia a fov cuando el campo de visión está fuera de rango o es inválido. |
| debeRechazarIntensidadNegativa() | Inválido y Excepción | Comprueba que se lance IllegalArgumentException con referencia a intensidad ante una intensidad lumínica negativa. |
| debeRechazarObjetoDesconocido() | Inválido y Excepción | Verifica que se lance IllegalArgumentException indicando tipo de objeto desconocido cuando el JSON incluye un objeto no soportado. |
| debeAceptarEscenaSinLucesPuntuales() | Normal y Frontera | Verifica que se acepte una escena válida sin luces puntuales (isEmpty()) y se lea correctamente la luz ambiental (0.3). |

## Pruebas Unitarias: RenderizadorConcurrente

| Prueba | Tipo(s) | Comportamiento que verifica |
|---|---|--|
| debeCoincidirConElRenderizadoSecuencial() | Normal y Frontera | Verifica que el renderizado concurrente produzca los mismos píxeles comparando componetes RGB, que el secuencial bajo repartos exactos, inexactos y con más trabajadores que filas. |
| debeRechazarTrabajadoresInvalidos() | Inválido y Excepción | Comprueba que renderizar(trabajadores) lance IllegalArgumentException cuando se indica una cantidad inválida de trabajadores (0 o -1). |
| debeGenerarElMismoPPM() | Normal | Verifica que los archivos PPM generados con 1 y 4 trabajadores sean idénticos byte a byte. |
| debePropagarErroresDeLosTrabajadores() | Inválido y Excepción | Comprueba que las excepciones lanzadas por los trabajadores durante el renderizado se propaguen envueltas en IllegalStateException conservando la causa original. |

## Pruebas Unitarias: EscritorPPM

| Prueba | Tipo(s) | Comportamiento que verifica |
|---|---|--|
| debeEscribirImagenPPM() | Normal | Verifica que se escriba una imagen PPM P3 válida con cabecera P3, dimensiones (3x2), máximo 255 y valores RGB esperados. |
| debeRedondearComponentes() | Normal y Frontera | Comprueba la conversión y el redondeo de componentes flotantes (0.5, 0.25, 0.75) a valores enteros en el rango 0–255. |
| debeRechazarMatrizNulaOVacia() | Inválido y Excepción | Verifica que se lance IllegalArgumentException si la matriz de píxeles es null o está vacía ({}), sin crear el archivo de salida. |
| debeRechazarFilaInvalida() | Inválido y Excepción | Comprueba que se lance IllegalArgumentException ante filas sin columnas, filas null o filas de distinto ancho, sin generar archivo. |
| debeRechazarPixelNulo() | Inválido y Excepción | Verifica que se lance IllegalArgumentException cuando algún píxel es null, sin crear el archivo de salida. |
| debeRechazarColorFueraDeRango() | Frontera, Inválido y Excepción | Comprueba que componentes RGB menores que 0.0 o mayores que 1.0 lancen IllegalArgumentException sin escribir archivo. |

## Reporte de Pruebas

El equipo donde se llevarón a cabo las pruebas de rendimiento tiene las siguientes características:

- Modelo: Lenovo LOQ 15IRX10
- Procesador: Intel Core i5-13450HX
- Núcleos físicos: 10 (6 de rendimiento + 4 de eficiencia)
- Hilos lógicos: 16
- Frecuencia máxima: Hasta 4.6 GHz
- Memoria RAM: 24 GB
- GPU: NVIDIA GeForce RTX 5050 Laptop
- Memoria gráfica: 8 GB GDDR7
- Sistema operativo: Fedora 42 Workstation (GNOME)

### Materia:

Modelado y Programación

### Profesora:

Esquivel Guzmán Karla Adriana

### Ayudante de Teoría:

Aguilar Espíndola Ossiel

### Ayudante de Laboratorio:

Pineda Aguirre Enoc

### Integrantes del Equipo

- Alvarez Hernández Alan Gael
- Miranda Sánchez María Fernanda
- Ruiz Hernández Pedro Pablo

Facultad de Ciencias, UNAM.