# Parallel-computing-in-Julia

Mini-projet réalisé dans le cadre de l'UE Numerical Methods* à **IMT Atlantique**.

lien des datas : https://filesender.renater.fr/?s=download&token=6193b4f8-b9b3-4b1d-a7b5-8522f9483073

## Objectif du projet

Implémenter et paralléliser en **Julia** un algorithme de **descente de gradient projetée** (*Projected Gradient Descent*) pour résoudre le problème de démélange linéaire d'images hyperspectrales :

$$\arg\min_{A} \frac{1}{2} \Vert{}X - SA\Vert{}_F^2 \quad \text{s.c.} \quad A \ge 0 \quad \left(\text{et } \sum_{p=1}^P a_{pn} = 1\right)$$

* **$X$** : matrice des données hyperspectrales ($L$ bandes $\times$ $N$ pixels)
* **$S$** : matrice des signatures spectrales pures (*endmembers*)
* **$A$** : matrice des proportions (*abondances*) à estimer

Le problème étant indépendant d'un pixel à l'autre (*embarrassingly parallel*), l'objectif est d'évaluer le gain de performance entre les approches séquentielles (globale et pixel par pixel) et parallèles (par pixel ou par tuiles) selon le nombre de *workers*, la taille de l'image et le critère d'arrêt[cite: 4, 15, 18, 20].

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
├── .gitignore                                              
└── README.md