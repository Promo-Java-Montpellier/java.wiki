
# Les interfaces

Une  interface  est  une  sorte  de  classe  spéciale,  dont  toutes  les  méthodes  sont  déclarées  public  et  abstract  (sans code).  En fait, une interface propose des services, mais sans donner le code permettant d’exécuter ces services. 
Une classe qui souhaite utiliser une interface le signale par le mot implements:

```java
class B implements C {
     ... 
     } 
```

On dit alors qu’elle implémente l’interface. 
Dans  la  classe  B,  on  doit  alors obligatoirement donner  le  code de toutes les méthodes de l’interface.
A noter : une classe B peut hériter d’une classe A et implémenter une ou plusieurs interfaces : 
```
class B extends A implements C, D {
    ...
};
```

Les méthodes des interfaces C et D doivent alors obligatoirement être définies dans la classe B.