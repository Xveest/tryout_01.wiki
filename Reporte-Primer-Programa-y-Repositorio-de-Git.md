 REPORTE DE ACTIVIDAD PRIMER PROGRAMA Y CONFIGURACIÓN DE GIT



Materia: Programación orientada a objetos

Nombre: Diego Espindola Salinas
 
Fecha: 14/05/2025
  
Profesor: Luis Guillermo Custodio Serrano


1. Introducción

En esta práctica desarrolle un programa básico en el lenguaje de Java el cual era el “Hola Mundo", Además de configurar Git para el control de versiones y se generaron claves SSH para la autenticación con GitHub.


2. Primer Programa en Java


 Código:


public class HolaMundo {
    public static void main(String[] args) {
        System.out.println("Hola Mundo");
    }
}


Proceso de ejecución:
Crear el archivo HolaMundo.java.
Compilar usando el comando: javac HolaMundo.java
Ejecutar con: java HolaMundo
Respuesta:
Hola Mundo

3.Configuración de Git y GitHub con SSH

Pasos realizados:

Verificación de Git instalado:
git --version

Configuración global del usuario:
git config --global user.name "Xveest"
git config --global user.email "diegoespisalinas@gmail.com"

Generación de clave SSH:
ssh-keygen -t ed25519 -C "diegoespisalinas@gmail.com"

Inicializaciamos el agente SSH:
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

Agregamos la clave a GitHub:

Comando para copiar la clave:
cat ~/.ssh/id_ed25519.pub

4. Conclusión

 Con esta actividad empece a usar el lenguaje java que ya tenia rato queriendo empezar a aprender, así como los pasos esenciales para configurar un entorno de trabajo moderno con Git y GitHub.
