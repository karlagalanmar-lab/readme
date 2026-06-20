 Sistema de Gestión de Partidos y GrupoA
 pagina desarrollada para gestionar un grupo de equipos, capturar los resultados de sus partidos y calcular automáticamente la tabla de posiciones con sus estadísticas correspondientes.

 Lenguaje Utilizado
* *Lenguaje de Programación:* Java 
* *Paradigma:* Programación Orientada a Objetos (POO)

Cómo Ejecutar el Programa

1. Asegúrate de tener instalado el *Java Development Kit (JDK).
2. Abre la terminal en la carpeta donde guardaste tus archivos .java.
3. Compila todos los archivos del proyecto 
   
Descripción General de las Clases Utilizadas

El sistema está estructurado bajo el paradigma de orientación a objetos utilizando las siguientes clases principales:

* *Main*: Clase principal que contiene el punto de entrada (public static void main). Controla el flujo del programa, la interacción con el usuario en consola y el menú de opciones.
* *Equipo*: Modela a cada equipo del grupo. Se encarga de almacenar y actualizar sus datos estadísticos (goles, partidos y puntos).
* *Partido*: Representa el encuentro entre dos equipos. Contiene la lógica para registrar los goles de cada uno y definir el resultado del encuentro.
* * Torneo*: Administra la lista de todos los equipos participantes y el calendario de los partidos correspondientes.

 Funcionamiento del Sistema

1. *Despliegue Inicial:* El sistema muestra en pantalla la lista de los equipos del grupo y el rol de partidos correspondientes.
2. *Captura de Resultados:* Permite al usuario capturar manualmente los marcadores de cada partido, indicando los goles anotados por el equipo y el equipo contricante.
3. *Cálculo de Estadísticas:* Con base en los resultados capturados, el programa calcula y muestra de forma ordenada para cada equipo:
   * *Partidos ganados* (3 puntos por victoria)
   * *Partidos empatados* (1 punto por empate)
   * *Partidos perdidos* (0 puntos)
   * *Goles a favor*
   * *Goles en contra*
   * *Diferencia de goles* (Goles a Favor - Goles en Contra)
   * *Puntos obtenidos* Totalizados
