#### Destructeur

En Java, on ne supprime pas d'objet.  
C'est le ramasse-miette (garbage collector) qui s'exécute en tache de fond et détruit tous les objets qui ne sont plus référencés.  
Un objet n'est plus référencé quand on lui assigne la valeur `null`, ou quand son scope (périmètre de vie) est fini (notion vue plus tard).  
Il est très rare de forcer la destruction d'un objet par son assignation à null.  
Nous n'avons donc aucune idée du moment où sera détruit l'objet.  
Lorsque que l'objet est détruit, juste avant sa destruction le moteur Java appelle la méthode `finalize`.  
Il est très rare et **déconseillé** d'implémenter du code dans le destructeur.
Cependant, certaines situations nécessitent un nettoyage spécial que le ramasse-miettes ne peut pas effectuer lorsque la classe disparaît.  
Par exemple, certains fichiers ont été ouverts pendant la durée de vie de l'objet et vous voulez vérifier qu'ils sont correctement fermés quand l'objet est détruit.  

```java
public class Test
{
     private int zero;
     private boolean condition;

     public Test()
     {
          zero = 0;
          condition = false;

          System.out.println("L'objet a été créé");
     }
    
     public void finalize()
     {
          System.out.println("Objet nettoyé de la mémoire");  
     }
}
```