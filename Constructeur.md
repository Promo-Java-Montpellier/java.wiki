#### Constructeur
Le constructeur est une méthode publique qui porte le nom de la classe.  
En fait on doit parler de constructeurs, car on peut créer plusieurs de constructeurs avec des paramètres différents.  
Un constructeur est la seule méthode qui renvoie un objet sans avoir le mot 'return' en dernière instruction.  
Dans cette méthode, on renseigne les propriétés par des valeurs passées en paramètre.  
On peut aussi appeler le constructeur du parent.  
Par contre n'appelez pas de méthode dans le constructeur, l'exécution doit être le plus rapide possible.  
Un constructeur n'est pas obligatoire. 

``` Java
public Oiseau(int nombreDePatte, boolean teteSepare, int nombreDAile, String couleurDuBec ) {
	super(nombreDePatte, teteSepare); //appel du constructeur parent
	this.nombreDAile = nombreDAile;
	this.couleurDuBec = couleurDuBec;
}
``` 
``` Java
Oiseau oiseau = new Oiseau(2, true, 2, "noir");
```