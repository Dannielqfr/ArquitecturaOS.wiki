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
    iddocumenttype TINYINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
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
    idworkshop SMALLINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    workshopname VARCHAR(50) NOT NULL,
    workdescription VARCHAR(255),
    idinstructor VARCHAR(20) NOT NULL,
    costfirst DECIMAL(4,2) UNSIGNED NOT NULL,
    costsecond DECIMAL(4,2) UNSIGNED DEFAULT(0),
    costthird DECIMAL(4,2) UNSIGNED DEFAULT(0),
    schedule VARCHAR(50) NOT NULL,
    startsin DATE NOT NULL,
    endsin DATE NOT NULL,
    capacity TINYINT UNSIGNED NOT NULL,
    state ENUM('CREADO','PUBLICADO','EN PROCESO','TERMINADO') NOT NULL,
    FOREIGN KEY (idinstructor) REFERENCES people(documentnumber)
);

CREATE TABLE inscriptions(
    idinscription SMALLINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    idworkshop SMALLINT NOT NULL,
    idstudent VARCHAR(20) NOT NULL,
    date DATE NOT NULL,
    cost DECIMAL(4,2) UNSIGNED NOT NULL,
    state ENUM('PRE-INSCRITO','INSCRITO','RETIRADO','CULMINADO','ADEUDADO') NOT NULL,
    -- virtual documents
    isrequiredfirstdoc BOOL NOT NULL DEFAULT(FALSE),
    namefirstdoc VARCHAR(20),
    filefirstdoc VARCHAR(99),
    isrequiredseconddoc BOOL NOT NULL DEFAULT(FALSE),
    nameseconddoc VARCHAR(20),
    fileseconddoc VARCHAR(99),
    isrequiredthirddoc BOOL NOT NULL DEFAULT(FALSE),
    namethirddoc VARCHAR(20),
    filethirddoc VARCHAR(99),
    -- virtual documents
    FOREIGN KEY (idworkshop) REFERENCES workshops(idworkshop),
    FOREIGN KEY (idstudent) REFERENCES people(documentnumber)
);

CREATE TABLE payments(
    idpayment SMALLINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    idinscription SMALLINT UNSIGNED NOT NULL,
    payment DECIMAL(4,2) NOT NULL,
    filepaymentlocation VARCHAR(99),
    state ENUM('PENDIENTE','CONFORME') NOT NULL,
    FOREIGN KEY (idinscription) REFERENCES inscriptions(idinscription)
);

