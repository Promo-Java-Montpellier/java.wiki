# Les paquetages Java

Qu’est-ce qu’un paquetage ?

Les  paquetages  (packages)  sont  des  librairies  de classes, de  classes d’exceptions
et  d’interfaces regroupées selon leur fonction, qui sont fournies en même temps que le compilateur javac et l’interpréteur java.

La  documentation  concernant  chaque  paquetage  

[doc officielle de Java sur les packages](https://docs.oracle.com/javase/8/docs/api/)


On accède ainsi aux paquetages et à leur contenu.


## Nomenclature :

Un package doit respecter une norme d'écriture :
* les caractères sont alphanumériques (a-z;0-9;.).
* les caractères sont toujours écrits en minuscule.
* les mots sont séparés par un point. Ceci défini un sous package (un dossier).
* un package contient un nom de domaine écrit en inversé (ex:co.simplon)
Exemple: `co.simplon.monpremierpackage`

## Les packages les plus importants

### java.lang

Le paquetage java.lang est le seul paquetage dont l’emploi ne doit jamais être déclaré. 

Il comprend notamment : 
- la classe Object
- la classe System
- les classes enveloppantes
- la classe Math
- la classe String
(classe des chaînes de caractères).


La   classe `Object` est  à  l’origine  de  toutes  les  classes.  Elle 
contient  une  méthode  d’instance  appelée `toString()` dont hérite donc tout objet. Cette méthode permet de convertir (au mieux) l’objet en une chaîne de caractères affichable.

### java.text

Le paquetage java.text contient des classes utilitaires.
Il contient notamment les classes permettant le formatage de textes à afficher, dont :
- les classes Format, NumberFormat, DecimalFormat pour le formatage de nombres
- la classe DateFormat pour le formatage des dates.

A  noter :
 
Pour  utiliser  tout  ou  partie  d’un  paquetage  quelconque autre  que  java.lang,  on  doit  déclarer 
l’usage de ce paquetage par le mot-clé `import`

Exemples 
pour le paquetage java.text :

import java.text.Format; -> on se donne le droit d’utiliser la classe Format
import java.text.NumberFormat; -> on se donne le droit d’utiliser la classe NumberFormat
import java.text.*; -> on se donne le droit d’utiliser toutes les classes du paquetage

### java.util

Le paquetage java.util contient des classes utilitaires, notamment: 
- Calendar et GregorianCalendar(fille de Calendar) : pour les dates
- Random : pour les nombres aléatoires

### java.io

Le paquetage `java.io` contient :
- des classes utilitaires pour la lecture à partir du clavier 
- des classes utilitaires pour la lecture et l’écriture de fichiers
- diverses interfaces, dont  l’interface  Serializable  qui permet  l’enregistrement d’objets dans  un fichier.
