## Static
Le mot clef `static` est **très** important.  
Jusqu'à présent nous avons vu les méthodes et propriétés liées à un objet (instance).  
Cependant, il peut arriver d'avoir un besoin lié à une classe. Dans ce cas on utilise le mot `static` dans la déclaration.  
C'est ce mot qui va permettre de faire la distinction entre les variables et méthodes de la classe, et les variables et méthodes de l'instance.  
Un élément déclaré `static` appartient à la classe et non à l'instance.  

Une méthode (ou une propriété) `static` est **commune à toutes les instances**. Elle n'est pas instanciée.  
Une méthode static ne peut pas appeler une méthode (ou une propriété) d'instance sans instancier un objet.  
Ici on se rapproche du paradigme de programmation procédurale : notion de variable et de fonction.  