## Project Directory
Maak ergens op je harde schijf een nieuwe map aan met een naam de jij handig vindt, dit wordt de directory voor dit project.

## POM File
Als je de map hebt aangemaakt maak dan een nieuw bestand aan genaamd **Pom.xml** en voeg daar deze code aan toe:

```
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                      http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>


    <groupId>com.example.bank</groupId>

    <artifactId>Banking</artifactId>

    <version>1.0.0</version>

</project>
```

Dit is een minimale _Pom.xml_ file, dit is minimaal nodig voor Maven om het te zien als een POM.

* Het _groupId_ is je organisatie
* Het _artifactId_ identificeert je project, of om nog specifieker te zijn je JAR file die later gemaakt wordt.
* Het _version_ gedeelte geeft aan welke versie van je project of JAR dit is, als je verder gaat met een project vergeet ` 
  dan niet het nummer aan te passen als je dingen veranderd.

Andere projecten die dit nodig hebben verwijzen altijd naar deze waardes dus geef ze altijd logische waardes.

## De POM testen
Als je een pom gemaakt hebt is het altijd handig om te testen of Maven werkt en of Maven je _Pom.xml_ begrijpt voordat je verder gaat met een project.

Om je POM te testen open je een **command line** en verander de directory(**cd**) naar de root directory van je Maven project.
Voer hierna dit commando uit
```
mvn clean
```
Dit commando zal de directory opschonen en alle files van een oudere build verwijderen. Aangezien dit project nieuw is zal Maven niks verwijderen en zal het commando geen problemen vinden.

Je ziet dat Maven schrijft welk project het gevonden heeft en zal dit op het command prompt laten zien. Dit betekend dat Maven je POM begrijpt. Hier is een voorbeeld wat Maven kan schrijven:
![](https://i.imgur.com/wjnAySK.png)

## Een Java Source Directory Maken
Nu we getest hebben dat de POM correct is en werkt gaan we een Java source folder maken. De Java source folder moet gemaakt worden door de standaard folder layout. Dit betekend dat je de volgende structuur moet maken:
```
src
  main
     java
````
Dit betekent dat je _src_ folder in je root folder zit. In je _src_ folder maak je een folder genaamd _main_ aan. En in je _main_ folder maak je een folder genaamd _java_ aan. De _java_ folder is de hoofd folder voor je Java code.

## Een Java Source File Maken
In je Java hoofd folder(_src/main/java_) maken we nog drie mappen(Packages) aan genaamd: _com_, _example_, _bank_. Je folders zien er uiteindelijk zo uit: _src/main/java/com/example/bank_.

In de folder bank maken we een file aan genaamd _App.java_. In deze file plaats je de volgende code:
```
package com.example.bank;

public class App{

	public static void main(String args[]){

		System.out.println("Hello World, Maven");

	}

} 
```
Sla het bestand op.

## Het Project Bouwen
Als je je Java source file gemaakt hebt, open een command line en zorg dat je in je hoofd folder zit. Voer dan het volgende commando uit:
```
mvn package
```
Het _mvn package_ commando geeft Maven de opdracht om de _package_ build phase uit te voeren wat een onderdeel is van de _default_ build life cycle.

Maven zou nu je Java code compilen en een JAR file maken die de compiled class heeft. Je command line zou er nu zo uit moeten zien:
![](https://i.imgur.com/nOlc48d.png)

Als het goed is heeft Maven een _target_ folder gemaakt in je hoofd folder. In de _target_ folder zul je de gecompileerde JAR file vinden en een paar tijdelijke folders en bestanden(Bijvoorbeeld _classes_ folders die alle gecompileerde classen bevatten).

De JAR wordt genoemd naar dit pattern:
```
artifactId-version
````
Dus gebaseerd op onze POM file heet de JAR file dit:
```
Banking-1.0.0.jar
```
Je hebt nu je eerste Maven project gemaakt.

Volgende pagina: