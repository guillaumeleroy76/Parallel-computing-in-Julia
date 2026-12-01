# Parallel-computing-in-Julia

Mini-projet réalisé dans le cadre de l'UE *Numerical Methods* à **IMT Atlantique**[cite: 1].

## Auteurs
* Guttierez Pierre
* Leroy Guillaume

## Données
Lien de téléchargement des données : https://filesender.renater.fr/?s=downloadtoken=6193b4f8-b9b3-4b1d-a7b5-8522f9483073

## Objectif du projet

Implémenter et paralléliser en **Julia** un algorithme de **descente de gradient projetée** (*Projected Gradient Descent*) pour résoudre le problème de démélange linéaire d'images hyperspectrales :

$$\arg\min_{A} \frac{1}{2} \Vert{}X - SA\Vert{}_F^2 \quad \text{s.c.} \quad A \ge 0 \quad \left(\text{et } \sum_{p=1}^P a_{pn} = 1\right)$$

* **$X$** : matrice des données hyperspectrales ($L$ bandes $\times$ $N$ pixels)
* **$S$** : matrice des signatures spectrales pures (*endmembers*)
* **$A$** : matrice des proportions (*abondances*) à estimer

Le problème étant indépendant d'un pixel à l'autre (*embarrassingly parallel*), l'objectif est d'évaluer le gain de performance entre les approches séquentielles (globale et pixel par pixel) et parallèles (par pixel ou par tuiles) selon le nombre de *workers*, la taille de l'image et le critère d'arrêt.

---

## Arborescence du dépôt

```text
Parallel-computing-in-Julia/
├── document/                                               # Énoncé et documentation méthodologique
│   ├── julia_parallel_unmixing.pdf
│   └── FICHE_METHODE_JULIA
├── notebooks_project/                                      # Notebooks Jupyter du projet
│   ├── Basic_parallel_processing_Julia.ipynb               # Prise en main du calcul parallèle en Julia
│   └── Project_parallelization_Julia_student.ipynb         # Implémentation, benchmarks et visualisations
├── .gitignore                                              # Exclut le dossier lourd data_project_nummet/
├── Manifest.toml                                           # Versions exactes des dépendances Julia
├── Project.toml                                            # Environnement virtuel du projet
└── README.md
```

---

## Installation de l'environnement et exécution

1. **Installer les dépendances (première utilisation après clonage) :**
   Ouvrir un terminal à la racine du dépôt, lancer `julia`, taper `]` pour entrer dans le gestionnaire de paquets (`pkg>`), puis exécuter :
   ```julia
   (@v1.13) pkg> activate .
   (Parallel-computing-in-Julia) pkg> instantiate
   ```
2. **Activer l'environnement dans le notebook :**
   Exécuter en début de notebook pour activer l'environnement sur le processus principal et les *workers* :
   ```julia
   using Pkg
   Pkg.activate("..")

   using Distributed
   addprocs(4) # À adapter selon le nombre de cœurs physiques

   @everywhere begin
       using Pkg
       Pkg.activate("..")
   end
   ```
3. **Lancer le projet :** Ouvrir et exécuter `notebooks_project/Project_parallelization_Julia_student.ipynb` via Jupyter ou VS Code.