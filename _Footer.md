

javaScriptAv


https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Date/getTime

Map()
var tabMap = [ 10, 15, 20 ];

function ajoute2(a){return a+2;}

var test = tabMap.map(ajoute2);

function mapping(ajoute2, tabMap){
    for(i=0; i<tabMap.length; i++){
				console.log(tabMap[i] = ajoute2(this[i]));
      return mapping();
      }
}



HERITAGE
 class Personne  
{  
  constructor(n, p, a)  
    {      
      this.nom = n;  
      this.prenom = p;  
      this.age = a;
    } 
   afficher() 
    {
    console.log(this.nom, 'joe', this.prenom, '' ); 
    } 
}

 class Employe extends Personne  
{   
   constructor(n, p, a, s, ps, d)  
  {        
         super(n,p,a);  
         this.poste = ps;
         this.dateDembauche = d;
         this.salaire = s;
  }  
   afficher()  
  {
    console.log("Nom : "+nom+" prenom : "+prenom+" age : "+age+" poste : "+poste+"dateDembauche"+date);
   } 
   afficherB()  
  {   super.afficher();  
      console.log(this.poste, 'comptable');  
  }  
}




https://www.html5rocks.com/en/tutorials/getusermedia/intro/




https://developer.mozilla.org/en-US/docs/Web/HTML/Element#Forms




ANGULAR DOC

https://docs.angularjs.org/api/ng/directive/ngClassEven