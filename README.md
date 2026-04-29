#include <stdio.h>
#include <stdlib.h>
#include <time.h>

/* Structure d'un noeud de la liste chaînée */
typedef struct Noeud {
    int valeur;              // valeur entière
    struct Noeud* suivant;   // pointeur vers le prochain noeud
} Noeud;

int main() {
    Noeud *tete = NULL;      // début de la liste
    Noeud *nouveau;
    int i;

  /* Initialisation du générateur aléatoire */
    srand(time(NULL));

  /* Construction de la liste de 100 éléments */
    for(i = 0; i < 100; i++) {

  /* Allocation mémoire pour un nouveau noeud */
        nouveau = (Noeud*) malloc(sizeof(Noeud));

   if(nouveau == NULL) {
            printf("Erreur d'allocation\n");
            return 1;
        }
     /* Génération d'un nombre aléatoire entre 0 et 99 */
        nouveau->valeur = rand() % 100;
     /* Insertion en tête de la liste */
        nouveau->suivant = tete;
        tete = nouveau;
    }

 /* Affichage de la liste */
    Noeud *courant = tete;
    while(courant != NULL) {
        printf("%d -> ", courant->valeur);
        courant = courant->suivant;
    }
    printf("NULL\n");

  return 0;
}
