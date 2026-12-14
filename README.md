# Airport Flow Manager

**Materia:** Estructura de Datos · **Período:** 2026-2 · **Estado:** simulador de consola implementado (proyecto del primer parcial).

Simula la atención de pasajeros en mostradores y el procesamiento de su equipaje por vuelo. Los datos de ejemplo están definidos en el programa.

## Capturas / Demo

Ejecuta el simulador, reparte pasajeros, cierra un mostrador con cola y comprueba la redistribución. Después atiende a los pasajeros y procesa el equipaje por vuelo. La [suite de escenarios](src/test/java/org/example/proyectoestructura/PruebasAeropuerto.java) documenta el resultado esperado. Falta una captura real del menú y de la redistribución en `docs/screenshots/`.

## Funcionalidad

- Asignar pasajeros a la fila más corta y resolver empates.
- Cerrar mostradores y redistribuir las colas, sin cerrar el único mostrador disponible.
- Agrupar equipaje por vuelo y procesarlo una vez atendidos los pasajeros.
- Hito: [menú, cierre de mostradores, equipaje y pruebas](https://github.com/mchavez23MC/Proyecto-Estructura/commit/921e1a09).

## Tecnologías

Java 21, Maven, listas enlazadas y listas de procesos implementadas en el curso. El programa inicia en `Main`; las reglas viven en `SimulacionAeropuerto`.

## Ejecución

```bash
git clone https://github.com/mchavez23MC/Proyecto-Estructura.git
cd Proyecto-Estructura
mvn package
java -cp target/classes org.example.proyectoestructura.Main
```

Maven compila la clase de pruebas, pero su entrada es un método `main`; ejecútala por separado.

```bash
java -cp "target/classes:target/test-classes" org.example.proyectoestructura.PruebasAeropuerto
```

En Windows, sustituye el separador `:` por `;`. La ejecución comprueba 11 escenarios numerados más pruebas de estructuras y simulaciones.

## Métricas de progreso

| Indicador | Valor al 14 de diciembre de 2026 |
| --- | --- |
| Commits en main, antes de este README | 8 |
| Última actualización de main | 2026-10-26 |
| Escenarios numerados | 11; cobertura porcentual no medida |

## Reflexión y aprendizajes

Una cola sirve para conservar el orden de llegada, pero cerrar un mostrador exige cuidar tanto los pasajeros que se mueven como los mostradores que quedan abiertos. Las pruebas de empates, filas vacías y cierre del último mostrador hacen visible esa diferencia. Como mejora, se podría cargar un archivo de pasajeros y comparar estrategias de distribución con los mismos datos.
