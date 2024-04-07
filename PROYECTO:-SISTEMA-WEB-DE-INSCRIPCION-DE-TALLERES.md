# PROYECTO: Sistema Web de Inscripción de Talleres

## INTEGRANTES:
1. Alcala Luyo Renato (u18205099)
2. Quintanilla Yarango Elvis Daniel (u19307983) JEFE DEL GRUPO

## TECNOLOGÍAS:
* Lenguaje de programación - TypeScript
* Framework - Angular
* Base de Datos - MySql
* Diseño - Figma
* Metodología - Agil (SCRUM)

## DOCUMENTACION:
* ISO 690

## ENTREGABLES:
* Queries DDBB
* Informe
* Repo Frontend
* Repo Backend
* Diseño UI

## INFORME: (Renato)
* Introducción: Explicar
* Definición problema al cual van a mostrar la solución: Explicar
* Solución: Explicar
* Metodología: Scrum
* Presupuesto: Costo real
* Calendarización: Diagrama de Gantt
* Bibliografía: 
* JavaScript/TypeScript

## AVANCE: (Elvis)
* Diseño Figma
* Endpoints
* Class
* CLASES/SERVICIO/ENRUTADOR

Semana 02:

Miércoles informe de Renato => Elvis
diseño base de datos QUERIES
Luego full JS y TS
Lunes/Martes Diseño Figma
Miércoles/Jueves/Viernes Endpoints

Semana 03

`
CREATE TABLE documenttypes(
    iddocumenttype TINYINT UNSIGNED PRIMARY KEY,
    documenttypename VARCHAR(99)
);

CREATE TABLE people (
    documentnumber VARCHAR(20) PRIMARY KEY,
    personname VARCHAR(255) NOT NULL,
    personlastname VARCHAR(255) NOT NULL,
    iddocumenttype TINYINT UNSIGNED,
    address VARCHAR(255),
    phonenumber VARCHAR(9),
    FOREIGN KEY (iddocumenttype) REFERENCES documenttypes(iddocumenttype)
);

CREATE TABLE workshops(

);

CREATE TABLE inscriptions();

CREATE TABLE virtualdocuments();

CREATE TABLE payments();


`

REUNION MIERCOLES 10 A LAS 11:30PM