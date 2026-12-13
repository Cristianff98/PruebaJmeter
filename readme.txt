PRUEBA DE CARGA - SERVICIO DE LOGIN (FAKESTOREAPI)

1. TECNOLOGIAS Y VERSIONES UTILIZADAS
- Sistema Operativo: Windows 11
- Java (JDK/JRE): Java 17 / OpenJDK (verificar ejecucion con: java -version)
- Herramienta de Performance: Apache JMeter 5.6.3

2. ESTRUCTURA DEL REPOSITORIO
- Grupo de Hilos.jmx : Plan de pruebas configurado con parametrizacion CSV, cabeceras y aserciones.
- Users.csv          : Archivo de datos de prueba con las credenciales de usuario (user, passwd).
- resultados.jtl     : Archivo de resultados crudos generados tras la ejecucion en modo No-GUI.
- reporte_html/      : Carpeta con el dashboard grafico en HTML generado por JMeter (abrir index.html).
- readme.txt         : Instructivo paso a paso para reproducir la ejecucion.
- conclusiones.txt   : Hallazgos y analisis de los resultados obtenidos.

3. INSTRUCCIONES DE EJECUCION PASO A PASO
Paso 1: Clonar o descargar este repositorio en el equipo local.
Paso 2: Verificar que Java (version 8 o superior) este instalado ejecutando en consola:
        java -version
Paso 3: Asegurarse de que la carpeta "reporte_html" y el archivo "resultados.jtl" no existan antes de volver a ejecutar (o eliminarlos si se desea correr una nueva prueba), ya que JMeter requiere que la carpeta de salida del reporte este vacia.
Paso 4: Abrir una terminal (CMD o PowerShell) en la carpeta raiz donde se encuentran "Grupo de Hilos.jmx" y "Users.csv".
Paso 5: Ejecutar el siguiente comando apuntando al ejecutable jmeter.bat de Apache JMeter 5.6.3:

        <RUTA_DE_JMETER>\bin\jmeter.bat -n -t "Grupo de Hilos.jmx" -l resultados.jtl -e -o reporte_html

Paso 6: Esperar a que finalicen los 120 segundos de ejecucion.
Paso 7: Abrir el archivo "reporte_html/index.html" en cualquier navegador web para visualizar las tablas y graficas de rendimiento.