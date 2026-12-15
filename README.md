# Airport Flow Manager

Simulador de aeropuerto en Java 21. Permite seguir a un pasajero desde la fila de facturación hasta que su equipaje queda asignado al vuelo. El menú de consola sirve para observar un ciclo, cerrar mostradores y procesar maletas paso a paso o ejecutar toda la jornada.

```mermaid
flowchart LR
    A[Pasajeros pendientes] --> B{Fila más corta}
    B --> C[Mostrador 1]
    B --> D[Mostrador 2]
    B --> E[Mostrador 3]
    C & D & E --> F[Atención por orden de llegada]
    F --> G[Equipaje agrupado por vuelo]
    G --> H[Procesamiento de maletas]
```

## Probar una jornada

Con JDK 21 y Maven, ejecuta desde la raíz del repositorio

```bash
mvn package
java -cp target/classes org.example.proyectoestructura.Main 42
```

El argumento opcional fija la semilla aleatoria. Para reproducir la misma jornada usa la misma semilla y las mismas opciones del menú. Elige **7** para completar la simulación y **0** para salir. Estas son las últimas líneas del estado final con la semilla 42.

```text
Total pasajeros esperando: 0
Total maletas esperando: 0
Maletas en LMaletas: 0
Simulación terminada.
```

Para observar la distribución manualmente, inicia otra ejecución. Pulsa **1** para avanzar un ciclo y **6** para inspeccionar los mostradores (LP) y los vuelos (LM). La opción **3** permite probar el cierre de un mostrador. Las opciones **4** y **5** procesan una maleta o todas las disponibles.

## Cómo se organiza

- [Main](src/main/java/org/example/proyectoestructura/Main.java) prepara los datos de ejemplo y gestiona el menú.
- [SimulacionAeropuerto](src/main/java/org/example/proyectoestructura/simulacion/SimulacionAeropuerto.java) distribuye pasajeros, atiende las filas y envía el equipaje al vuelo correspondiente.
- [Estructuras](src/main/java/org/example/proyectoestructura/estructura) incluye listas doblemente enlazadas y una lista circular de procesos. Cada proceso mantiene su propia fila.
- [Modelo](src/main/java/org/example/proyectoestructura/modelo) contiene las clases de pasajeros y maletas. [Ejercicios](src/main/java/org/example/proyectoestructura/ejercicios) reúne las prácticas de clase.

## Compilación y pruebas sin Maven

En Bash, con JDK 21 y sin dependencias externas, ejecuta

```bash
mkdir -p target/classes target/test-classes
javac -encoding UTF-8 --release 21 -d target/classes $(find src/main/java -name '*.java')
javac -encoding UTF-8 --release 21 -cp target/classes -d target/test-classes $(find src/test/java -name '*.java')
java -cp target/classes:target/test-classes org.example.proyectoestructura.PruebasAeropuerto
```

En Windows usa `"target/classes;target/test-classes"` como ruta de clases del último comando. Si ya ejecutaste `mvn package`, basta con invocar la clase de pruebas.

[PruebasAeropuerto](src/test/java/org/example/proyectoestructura/PruebasAeropuerto.java) tiene su propio método `main`. Hay que ejecutarlo explícitamente. Comprueba las listas, 11 escenarios de atención y equipaje y 120 simulaciones con seis tamaños de población y 20 semillas. La salida esperada es `Todas las pruebas pasaron.`
