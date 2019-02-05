# Tableau

## Initialisation

Déclaration et instanciation 

```java
int[] tab; // Déclaration de tab qui est un tableau de "int" 
tab = new int[5]; 
```
Pour instancier un objet il faut utiliser **new** et préciser la longueur du tableau.

Une autre façon d'initialiser un tableau en précisant toutes les valeurs qu'il contient

```java  
int[] tab1 = { 1, 2, 3 };
```

On peut aussi utiliser la notation int tab[] pour la déclaration dans le cas d'une déclaration multiple.

```java
int n, tab[];
```

## Longueur d'un tableau

La longueur d'un tableau est un entier
```java
n = tab.length;
```

Un tableau est indexé à partir de 0.
Le dernier élément a la position **tab.length - 1**
Par exemple, si votre tableau à 5 éléments, le dernier indice est 4.

Si vous sortez du tableau vous aurez une erreur de type 
_Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException_



## Récupérer un élément d'un tableau

```java
n = tab1[2];
```

pour l'afficher : 

```java
System.out.println(tab[i]); 
```

## Remplir un tableau

pour remplir un élément d'un tableau il faut préciser son index ( sa position )

```java
tab[0] = 1;
tab[1] = 2;
tab[2] = 3;
...
tab[i] = n;
```

Pour remplir aléatoirement un tableau, en utilisant une boucle.

```java
for(int i = 0; i < tab.length; i++) {
    tab[i] = (int)(Math.random()*1000);
}
```


 