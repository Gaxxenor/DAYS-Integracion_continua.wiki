# El pipeline

- **`on`:** el pipeline se ejecuta en cada `push` a cualquier rama, en cada Pull Request hacia `main` y manualmente (`workflow_dispatch`).
- **`permissions: contents: read`:** principio de mínimo privilegio; el pipeline solo necesita leer el código.
- **`runs-on: ubuntu-latest`:** el job corre en una máquina virtual Linux que GitHub crea para cada ejecución.
- **Descargar el código (`checkout`):** trae el contenido del repositorio a la máquina del pipeline.
- **Instalar Java 17 (`setup-java`):** instala el JDK Temurin 17 y guarda en caché las dependencias de Maven para que las siguientes ejecuciones sean más rápidas.
- **`mvn -B verify`:** compila, ejecuta las pruebas unitarias, genera el reporte de JaCoCo y verifica el umbral del 80%. Si una prueba falla o la cobertura baja, el paso falla y el pipeline queda en rojo.
- **Resumen de cobertura:** calcula el porcentaje de líneas cubiertas a partir de `jacoco.csv` y lo escribe en el resumen de la ejecución. Usa `if: always()` para correr aunque el paso anterior haya fallado.
- **Publicar reportes (`upload-artifact`):** sube los reportes de pruebas y de JaCoCo como artefacto `reportes`. Con `if: always()` se suben incluso si el pipeline falló, para poder revisar la causa.