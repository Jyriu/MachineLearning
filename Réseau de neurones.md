# Détection de chiffres

Un neurone contient une valeur décimale comprise entre **0 et 1**, représentant le taux de blanchissage d’un pixel dans une image :  
- **0 = noir**  
- **1 = blanc**  

Cette valeur est appelée **activation**.

---

## Couche d’entrée et couche de sortie

- Une image de **28×28 pixels** → **784 neurones** en entrée (un par pixel).  
- En sortie, on utilise **10 neurones**, chacun représentant un chiffre de **0 à 9**.  

On ajoute arbitrairement **2 couches cachées de 16 neurones chacune**.

![[Pasted image 20250925105906.png]]

---

## Pourquoi ajouter des couches cachées ?

Les chiffres manuscrits possèdent des **caractéristiques spécifiques** :  
- le rond du **0**,  
- la barre horizontale du **7**,  
- la courbe du **2**, etc.  

Chaque neurone d’une couche cachée peut être associé à la **détection d’une caractéristique particulière**.  
En combinant ces détections, on parvient à identifier le chiffre complet en sortie.

![[Pasted image 20250925110603.png]]  
![[Pasted image 20250925110717.png]]

Ce principe est **général** :  
- Pour une image complexe → les couches cachées apprennent à reconnaître des formes de plus en plus abstraites.  

![[Pasted image 20250925111334.png]]

- Pour la reconnaissance vocale → on détecte des **sons** → **syllabes** → **mots** → **phrases**.  

**En résumé** : quelle que soit la donnée en entrée, on cherche à la **décomposer en caractéristiques**, puis à les combiner pour prédire la sortie.

---

## Comment une couche active la suivante ?

Chaque connexion entre deux neurones possède un **poids** qui détermine l’importance de l’information transmise.

Exemple : pour détecter la **barre horizontale du 7** :  
- Poids **positifs** sur les pixels clairs de la barre.  
- Poids **nuls** sur les pixels noirs.  
- Poids **négatifs** sur les pixels voisins pour renforcer le contraste.  

Le neurone calcule ensuite la **somme pondérée** de ces valeurs.

![[Pasted image 20250925112611.png]]

---

## Fonction d’activation

Comme on souhaite obtenir une valeur comprise entre **0 et 1**, on applique une **fonction d’activation** à la somme pondérée.

### Fonction sigmoïde
- Somme très négative → résultat proche de **0**  
- Somme très positive → résultat proche de **1**  

On ajoute aussi un **biais**, qui permet de décaler le seuil d’activation (donc de rendre le neurone plus flexible).  

![[Pasted image 20250925114403.png]]  
![[Pasted image 20250925114713.png]]

### Fonction ReLU
Aujourd’hui, on utilise souvent la **ReLU (Rectified Linear Unit)**, mieux adaptée pour l’entraînement de réseaux profonds.  

![[Pasted image 20250925120659.png]]

---

## Nombre de paramètres à apprendre

Avec :  
- **784 neurones d’entrée**  
- **2 couches cachées de 16 neurones**  
- **10 neurones de sortie**  

On obtient environ **13 002 poids et biais** à apprendre.  

L’**apprentissage** consiste à ajuster automatiquement ces paramètres pour améliorer la reconnaissance.

---

## Représentation matricielle

Pour simplifier les calculs, on utilise une **représentation matricielle** :  

- Chaque ligne = poids associés à un neurone.  
- La matrice centrale = activations des neurones.  
- La matrice des biais = corrections appliquées.  

![[Pasted image 20250925115507.png]]

Cela permet d’utiliser efficacement l’**algèbre linéaire** pour entraîner le réseau.

---

# Conclusion

Un réseau de neurones repose sur quelques idées simples :  
1. Chaque neurone représente une **caractéristique**.  
2. Les **poids et biais** déterminent l’importance de chaque caractéristique.  
3. Les **fonctions d’activation** transforment les sommes pondérées en signaux entre 0 et 1.  
4. L’**apprentissage** ajuste automatiquement ces poids pour améliorer la prédiction.
