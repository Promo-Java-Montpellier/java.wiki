# Les classes et la notion d’héritage

Les classes des différents paquetages sont liées par la notion 
d’héritage.

On déclare qu’une classe dérive d’une autre classe par :

```java 
class classe-fille extends classe-mère {
    ...
}
```

Si une classe B dérive d’une classe A, elle hérite des champs et des méthodes de A. 

Un objet  de  la  classe  fille  est donc  un objet  de  la  classe  mère 
(éventuellement complété par des champs et  des 
méthodes supplémentaires), mais la réciproque est fausse.

Toutes  les  classes  héritent  de  la  classe Object. Si aucune clause d’héritage n’est spécifiée dans la définition d’une classe, par défaut, elle hérite de la classe Object.
Protection des attributs et méthodes

Les attributs et méthodes peuvent être déclarés private, public, protected
ou ne pas être précédés de déclaration 
de protection. 

## Private

Les attributs et méthodes déclarés private ne sont accessibles qu’à l’intérieur de leur propre classe. 

## Protected

Les  attributs  et  méthodes  déclarés protected ne sont accessibles qu’aux sous-classes (qu’elles soient dans le même paquetage ou pas) et aux classes du même 
paquetage.

## Public

Les attributs et méthodes déclarés public sont toujours accessibles.

## Sans protection

Les  attributs  et  méthodes sans  aucune déclaration  de  protection sont  accessibles  par  toutes  les  classes  du même paquetage. C’est le mode de protection par défaut.

```java
class Truc {
    private int a ;
    protected int b ;
    public int c ;
    int d ;

    public Truc(int u, int v, int w, int x) {
        a = u ;
        b = v ;
        c = w ;
        d = x ;
    }
    
    public void affiche() {
        System.out.println("---------------------------------------");
        System.out.println("affiche de la classe Truc : ");
        System.out.println("a (private) : " + a);
        System.out.println("b (protected) : " + b);
        System.out.println("c (public) : " + c);
        System.out.println("d (friendly) : " + d);
        System.out.println("FIN de affiche de la classe Truc");
        System.out.println("---------------------------------------");
    }
}
```

Dans une autre classe :

```java
public class UtilTruc  {

    public static void main(String args[]) {
        System.out.println("main de la classe UtilTruc : ");
        System.out.println("on cree l'objet t de coordonnees 1,2,3,4");
        Truc t = new Truc(1,2,3,4) ;
        t.affiche();
        System.out.println("main de la classe UtilTruc (suite):");
        System.out.println("valeur de a (private) : " + t.a);
        System.out.println("valeur de b (protected) : " + t.b);
        System.out.println("valeur de c (public) : " + t.c);
        System.out.println("valeur de d (friendly) : " + t.d);
        System.out.println("dans le main, on veut CHANGER t");
        t.a = 5 ;
        t.b = 6 ;
        t.c = 7 ;
        t.d = 8 ;
        t.affiche();
        System.out.println("FIN du main de la classe UtilTruc");
    }
}
```