# 🚀 FICHE MÉTHODE JULIA : LE GUIDE PRATIQUE POUR PYTHONISTE
**Syntaxe de base, Calcul Matriciel & Boîtes à Outils (JuMP, Optim, Plots, LinearAlgebra)**

---

## 📌 TABLE DES MATIÈRES
1. [Syntaxe de base (Boucles, Conditions, Fonctions)](#1-syntaxe-de-base)
2. [Vecteurs & Matrices : Création, Indexation et Découpage](#2-vecteurs--matrices--création-indexation-et-découpage)
3. [Opérations Matricielles & Broadcasting (Le point `.`)](#3-opérations-matricielles--broadcasting-le-point-)
4. [Algèbre Linéaire & Fonctions "Toutes Faites" (`LinearAlgebra`, `Statistics`)](#4-algèbre-linéaire--fonctions-toutes-faites)
5. [Visualisation Graphique Clé en Main (`Plots.jl`)](#5-visualisation-graphique-clé-en-main-plotsjl)
6. [Dérivation Automatique en 1 ligne (`ForwardDiff.jl`)](#6-dérivation-automatique-en-1-ligne-forwarddiffjl)
7. [Optimisation "Boîte Noire" Clé en Main (`Optim.jl`)](#7-optimisation-boîte-noire-clé-en-main-optimjl)
8. [Modélisation & Solveurs Clé en Main (`JuMP.jl`)](#8-modélisation--solveurs-clé-en-main-jumpjl)
9. [Calcul Symbolique Express (`SymPy.jl`)](#9-calcul-symbolique-express-sympyjl)
10. [Tableau Comparatif Direct : Julia vs Python (NumPy / SciPy)](#10-tableau-comparatif-direct-julia-vs-python)

---

## 1. SYNTAXE DE BASE

En Julia, les blocs ne sont **pas indentés** avec des deux-points `:` comme en Python : ils se terminent tous par le mot-clé **`end`**.

### 1.1 La boucle `for`
```julia
# 1. Parcourir une plage d'entiers de 1 à 10 inclus (attention, la borne de fin est INCLUSE !)
# En Python : for i in range(1, 11):
for i in 1:10
    println(i)
end

# 2. Parcourir avec un pas spécifique (début:pas:fin)
# En Python : for x in np.arange(0, 1.2, 0.2):
for x in 0:0.2:1.0
    println(x)
end

# 3. Parcourir directement les éléments d'un tableau
# En Python : for elem in tab:
tab = ["a", "b", "c"]
for elem in tab
    println(elem)
end

# 4. Énumérer (avoir à la fois l'indice et la valeur)
# En Python : for i, val in enumerate(tab):
for (i, val) in enumerate(tab)
    println("Indice $i : $val")  # Attention, i commence à 1 !
end

# 5. Boucles imbriquées en une seule ligne (syntaxe compacte très pratique)
# En Python : for i in range(1, 4): for j in range(1, 4):
for i in 1:3, j in 1:3
    println("i = $i, j = $j")
end
```

### 1.2 La boucle `while`
```julia
# En Python : while condition:
k = 0
while k < 5
    println(k)
    k += 1   # En Julia, ++ n'existe pas, on utilise += 1
end

# Interruption de boucle
while true
    if k > 10
        break     # Sortir de la boucle (identique à Python)
    end
    k += 1
end
```

### 1.3 Conditions (`if`, `elseif`, `else`)
```julia
# En Python : if x > 0: ... elif x == 0: ... else: ...
x = 10
if x > 0
    println("positif")
elseif x == 0          # Attention : 'elseif' en un seul mot (en Python c'est 'elif')
    println("nul")
else
    println("négatif")
end

# Opérateur ternaire (condition ? valeur_si_vrai : valeur_si_faux)
# En Python : val = "oui" if x > 0 else "non"
val = x > 0 ? "oui" : "non"
```

### 1.4 Définition de fonctions
```julia
# 1. Forme classique multi-lignes
# En Python : def addition(a, b=1.0): return a + b
function addition(a, b=1.0)
    return a + b
end

# 2. Forme compacte en 1 ligne (très utilisée pour définir des fonctions mathématiques)
# En Python : f = lambda x, y: x^2 + y^2  ou  def f(x, y): return x**2 + y**2
f(x, y) = x^2 + y^2

# 3. Fonction anonyme (lambda)
# En Python : g = lambda x: np.sin(x)
g = x -> sin(x)
g_2var = (x, y) -> x * exp(y)

# 4. Convention du '!' (TRÈS IMPORTANT en Julia)
# Par convention, une fonction dont le nom se termine par '!' modifie son argument sur place
# Exemple : push!(v, 10) modifie v, comme v.append(10) en Python.
```

### 1.5 Affichage et chaînes de caractères
```julia
# Interpolation de variables dans une chaîne avec $
# En Python : print(f"Valeur de x = {x}, calcul = {x + 2}")
x = 5
println("Valeur de x = $x, calcul = $(x + 2)")
```

---

## 2. VECTEURS & MATRICES : CRÉATION, INDEXATION ET DÉCOUPAGE

> [!WARNING]
> **Deux différences majeures avec Python / NumPy :**
> 1. **Indexation à base 1** : le 1er élément est à l'indice `1` (pas `0`).
> 2. **Dernier élément** : on écrit `x[end]` (et **JAMAIS** `x[-1]`).

### 2.1 Création de tableaux
```julia
# --- VECTEURS (1D) ---
# En Python : v = np.array([1, 2, 3])
# En Julia : on sépare par des VIRGULES
v = [1, 2, 3]                  # Vecteur 1D de taille (3,)

# --- MATRICES LIGNES (2D, 1×N) ---
# En Julia : on sépare par des ESPACES
row = [1 2 3]                  # Matrice 2D de taille (1, 3)

# --- MATRICES COMPLÈTES (2D, M×N) ---
# En Python : A = np.array([[1, 2, 3], [4, 5, 6]])
# En Julia : ESPACE entre éléments d'une ligne, POINT-VIRGULE entre les lignes
A = [1 2 3 ; 4 5 6]            # Matrice 2×3
```

### 2.2 Fonctions de génération rapide (comme NumPy)
```julia
# Matrice de zéros (lignes, colonnes)
# En Python : np.zeros((3, 4))
Z = zeros(3, 4)

# Matrice de uns
# En Python : np.ones((2, 3))
O = ones(2, 3)

# Matrice remplie d'une valeur fixe
# En Python : np.full((2, 2), 7.5)
F = fill(7.5, 2, 2)

# Nombres aléatoires uniformes U[0, 1]
# En Python : np.random.rand(3, 3)
R = rand(3, 3)

# Nombres aléatoires gaussiens N(0, 1)
# En Python : np.random.randn(3, 3)
G = randn(3, 3)

# Générer une grille régulière de valeurs (range)
# En Python : np.linspace(-2, 2, 100)
x_vals = range(-2, 2, length=100)
# ou avec un pas fixe :
x_step = -2:0.1:2               # de -2 à 2 avec un pas de 0.1
```

### 2.3 Indexation et Slicing
```julia
M = [10 20 30 ; 40 50 60 ; 70 80 90]

# Accès à un élément [ligne, colonne]
# En Python : M[0, 1]
elem = M[1, 2]                 # vaut 20

# Dernière ligne, dernière colonne
# En Python : M[-1, -1]
coin = M[end, end]             # vaut 90

# Extraire une ligne complète
# En Python : M[0, :]
ligne1 = M[1, :]               # Renvoie un vecteur 1D

# Extraire une colonne complète
# En Python : M[:, 1]
col2 = M[:, 2]                 # Renvoie un vecteur 1D

# Sous-matrice (lignes 1 à 2, colonnes 2 à 3)
# En Python : M[0:2, 1:3]
bloc = M[1:2, 2:3]
```

### 2.4 Concaténation et Redimensionnement
```julia
# 1. Concaténation verticale (vcat ou ;)
# En Python : np.vstack([A, B]) ou np.concatenate([A, B], axis=0)
V = [v ; [4, 5]]               # empile verticalement

# 2. Concaténation horizontale (hcat ou espace)
# En Python : np.hstack([col1, col2]) ou np.concatenate([col1, col2], axis=1)
H = [v v]                      # matrice taille 3×2

# 3. Le Splatting '...' (indispensable quand on a une liste de vecteurs/images)
# En Python : np.column_stack(liste_vecteurs)
liste = [[1, 2], [3, 4], [5, 6]]
M_empilee = hcat(liste...)     # Assemble les colonnes -> matrice 2×3

# 4. Aplatir une matrice en vecteur 1D
# En Python : A.flatten() ou A.ravel()
v_plat = vec(A)

# 5. Redimensionner
# En Python : v_plat.reshape(2, 3)
# ⚠️ Attention : Julia stocke en mémoire colonne par colonne (ordre Fortran), pas ligne par ligne (C-order) !
B = reshape(v_plat, 2, 3)
```

### 2.5 Compréhension de tableaux (List & Matrix Comprehensions)
```julia
# 1D :
# En Python : [x**2 for x in range(1, 6)]
carres = [x^2 for x in 1:5]

# 2D (Grille d'évaluation pour tracer une fonction f(x, y)) :
# En Python : np.array([[f(x, y) for y in Y] for x in X])
X = -2:0.5:2
Y = -2:0.5:2
Z = [f(x, y) for x in X, y in Y] # crée directement une matrice de taille (length(X), length(Y))
```

---

## 3. OPÉRATIONS MATRICIELLES & BROADCASTING (LE POINT `.`)

> [!IMPORTANT]
> - Sans point : opération **algébrique** (produit matriciel).
> - Avec un point : opération **terme à terme** (comme NumPy par défaut).

```julia
A = [1.0 2.0 ; 3.0 4.0]
B = [5.0 6.0 ; 7.0 8.0]
x = [1.0, 2.0]

# Produit matriciel A * B
# En Python : A @ B ou np.dot(A, B)
C = A * B

# Produit matrice-vecteur A * x
# En Python : A @ x
y = A * x

# Transposée
# En Python : A.T
A_t = A'

# Multiplier terme à terme (Broadcasting)
# En Python : A * B
C_elem = A .* B

# Élever chaque élément au carré
# En Python : A ** 2
C_carre = A .^ 2

# Appliquer une fonction scalaire à tout un tableau
# En Python : np.sin(A)
S = sin.(A)

# Additionner un scalaire à toute la matrice
# En Python : A + 10
M_plus = A .+ 10
```

---

## 4. ALGÈBRE LINÉAIRE & FONCTIONS "TOUTES FAITES"
> Toujours importer : `using LinearAlgebra`, `using Statistics`, `using Random`

### 4.1 Résolution de système $Ax = b$
```julia
using LinearAlgebra

A = [4.0 1.0; 1.0 3.0]
b = [1.0, 2.0]

# Résoudre Ax = b avec l'antislash \ (résolution exacte LU/Cholesky ultra-rapide)
# En Python : x = np.linalg.solve(A, b)
x = A \ b

# ❌ NE FAITES JAMAIS : x = inv(A) * b (très lent et instable numériquement)
```

### 4.2 SVD (Décomposition en valeurs singulières)
Très utilisé dans le Lab 1 (débruitage d'images par réduction de rang).
```julia
# En Python : U, S, Vt = np.linalg.svd(M, full_matrices=False)
F = svd(M)
U = F.U            # Vecteurs singuliers gauches (matrice)
S = F.S            # Valeurs singulières décroissantes (vecteur 1D)
Vt = F.Vt          # Vecteurs singuliers droits transposés V' (matrice)

# Déballage direct en une seule ligne :
U, S, Vt = svd(M)

# Reconstruction de rang k (débruitage) :
# En Python : U[:, :k] @ np.diag(S[:k]) @ Vt[:k, :]
M_k = U[:, 1:k] * Diagonal(S[1:k]) * Vt[1:k, :]
```

### 4.3 Valeurs propres et vecteurs propres
```julia
# Calculer uniquement les valeurs propres
# En Python : vals = np.linalg.eigvals(A)
vals = eigvals(A)

# Calculer valeurs et vecteurs propres
# En Python : vals, vecs = np.linalg.eig(A)
E = eigen(A)
vals = E.values
vecs = E.vectors
```

### 4.4 Normes, Produits, Déterminant, Pseudo-inverse
```julia
x = [3.0, 4.0]
A = [1.0 2.0; 3.0 4.0]

# Norme euclidienne ||x||
# En Python : np.linalg.norm(x)
n2 = norm(x)

# Norme L1
# En Python : np.linalg.norm(x, 1)
n1 = norm(x, 1)

# Produit scalaire
# En Python : np.dot(x, y) ou x @ y
p = dot(x, y)

# Déterminant
# En Python : np.linalg.det(A)
d = det(A)

# Trace (somme de la diagonale)
# En Python : np.trace(A)
t = tr(A)

# Conditionnement cond(A) = s_max / s_min
# En Python : np.linalg.cond(A)
c = cond(A)

# Pseudo-inverse de Moore-Penrose (A^+)
# En Python : np.linalg.pinv(A)
A_plus = pinv(A)
```

### 4.5 Matrices spéciales
```julia
# Matrice Identité : I (s'adapte automatiquement à la taille nécessaire !)
# En Python : np.eye(n)
A + 2*I                    # Ajoute 2 sur la diagonale de A

# Matrice Diagonale à partir d'un vecteur
# En Python : np.diag([1, 2, 3])
D = Diagonal([1, 2, 3])
```

### 4.6 Statistiques de base
```julia
using Statistics

# En Python : np.mean(v)
m = mean(v)

# En Python : np.var(v)
v_emp = var(v)

# En Python : np.std(v)
s = std(v)

# Matrice de covariance
# En Python : np.cov(M)
C = cov(M)
```

---

## 5. VISUALISATION GRAPHIQUE CLÉ EN MAIN (`Plots.jl`)
> Importer : `using Plots` ; Moteur recommandé : `gr()`

### 5.1 Tracer une courbe et superposer (`plot` vs `plot!`)
```julia
using Plots
gr()

x = range(0, 2π, length=100)
y1 = sin.(x)
y2 = cos.(x)

# 1. Créer un nouveau tracé (plot sans point d'exclamation)
# En Python : plt.figure(); plt.plot(x, y1, label="sin", color="blue")
plot(x, y1, label="sin(x)", color=:blue, lw=2, xlabel="x", ylabel="y", title="Trigo")

# 2. Ajouter une courbe sur le MÊME graphique (plot! avec point d'exclamation)
# En Python : plt.plot(x, y2, label="cos", color="red", linestyle="--")
plot!(x, y2, label="cos(x)", color=:red, linestyle=:dash, lw=2)

# 3. Ajouter des points dispersés (Scatter)
# En Python : plt.scatter(x_pts, y_pts, color="green")
scatter!(x[1:10:end], y1[1:10:end], label="Points", color=:green, markersize=4)
```

### 5.2 Courbes de niveau, Heatmap et 3D
```julia
x = -3:0.1:3
y = -3:0.1:3
f(x, y) = x^2 + y^2
Z = [f(xi, yi) for xi in x, yi in y]

# Courbes de niveau (indispensable pour visualiser les descentes de gradient)
# En Python : plt.contour(x, y, Z, levels=30)
contour(x, y, Z, levels=30, color=:viridis, title="Contour de f")

# Carte de chaleur / Image (ex: Lab 1 débruitage)
# En Python : plt.imshow(Z, cmap="gray")
heatmap(Z, color=:grays, title="Image reconstruite")

# Surface 3D
# En Python : ax.plot_surface(X, Y, Z)
surface(x, y, (x, y) -> f(x, y), title="Surface 3D")
```

### 5.3 Subplots (plusieurs graphes côte à côte)
```julia
# En Python : fig, axes = plt.subplots(1, 2)
p1 = plot(x, y1, title="Sinus")
p2 = plot(x, y2, title="Cosinus")
plot(p1, p2, layout=(1, 2), size=(800, 350))
```

---

## 6. DÉRIVATION AUTOMATIQUE EN 1 LIGNE (`ForwardDiff.jl`)
> Importer : `using ForwardDiff`
> Évite d'avoir à calculer et coder les dérivées partielles à la main !

```julia
using ForwardDiff

# ⚠️ Définir la fonction avec un argument VECTEUR x = [x1, x2]
f(x) = x[1]^2 + x[2]^4 + x[1]*x[2]

x0 = [1.0, 2.0]

# 1. Calculer le Gradient ∇f(x0) exact
# En Python (JAX) : jax.grad(f)(x0)
g = ForwardDiff.gradient(f, x0)      # Renvoie un Vector{Float64} de taille 2

# 2. Calculer le Hessien ∇²f(x0) exact
# En Python (JAX) : jax.hessian(f)(x0)
H = ForwardDiff.hessian(f, x0)       # Renvoie une Matrix{Float64} 2×2

# 3. Dérivée scalaire simple f'(x)
# En Python : d/dx
f_scal(x) = sin(x) + x^3
d = ForwardDiff.derivative(f_scal, 2.0)
```

---

## 7. OPTIMISATION "BOÎTE NOIRE" CLÉ EN MAIN (`Optim.jl`)
> Importer : `using Optim`
> C'est l'équivalent direct de `scipy.optimize.minimize` en Python.

```julia
using Optim

# 1. Définir la fonction à minimiser (argument = vecteur x)
# En Python : def rosenbrock(x): return (1 - x[0])**2 + 100*(x[1] - x[0]**2)**2
rosenbrock(x) = (1.0 - x[1])^2 + 100.0 * (x[2] - x[1]^2)^2

# Point de départ
x0 = [0.0, 0.0]

# 2. Résoudre avec l'algorithme de son choix :
# En Python : scipy.optimize.minimize(rosenbrock, x0, method='BFGS')
res_bfgs = optimize(rosenbrock, x0, BFGS())

# Autres algorithmes disponibles prêts à l'emploi :
# - GradientDescent()       (Descente de gradient)
# - ConjugateGradient()     (Gradient conjugué)
# - LBFGS()                 (Mémoire limitée)
# - Newton()                (Nécessite le Hessien, ou autodiff)

# 3. Résoudre avec Newton et autodiff en 1 ligne :
res_newton = optimize(rosenbrock, x0, Newton(); autodiff=:forward)

# 4. Extraire les résultats :
# En Python : res.x, res.fun, res.nit, res.success
x_etoile = Optim.minimizer(res_bfgs)  # Le point optimal x*
val_min  = Optim.minimum(res_bfgs)    # La valeur minimale f(x*)
nb_iter  = Optim.iterations(res_bfgs) # Nombre d'itérations
converge = Optim.converged(res_bfgs)  # Booléen true/false
```

---

## 8. MODÉLISATION & SOLVEURS CLÉ EN MAIN (`JuMP.jl`)
> `JuMP` est la référence pour l'optimisation avec contraintes.
> Équivalent Python : `Pyomo`, `PuLP`, ou `CVXPY`.

### 8.1 Les Solveurs à importer selon le problème
- `using Ipopt` : Pour l'optimisation **Non-Linéaire** générale avec contraintes (NL/NLP).
- `using ECOS` : Pour l'optimisation **Quadratique** et **Convexe** (QP/SOCP).
- `using Cbc` : Pour l'optimisation **Linéaire** et **Variables Entières** (LP/MIP).

### 8.2 Modèle Complet JuMP (Recette type étape par étape)
```julia
using JuMP
using Ipopt  # ou using ECOS, using Cbc

# Étape 1 : Créer le modèle rattaché à son solveur
# En Python (Pyomo) : model = ConcreteModel()
model = Model(Ipopt.Optimizer)
set_silent(model)                        # Optionnel : coupe l'affichage des logs

# Étape 2 : Déclarer les variables de décision avec @variable
# En Python : model.x = Var(bounds=(0, 2))
@variable(model, 0 <= x <= 2)            # Variable bornée
@variable(model, y >= 0)                 # Variable positive
@variable(model, z[1:5])                 # Vecteur de 5 variables [z1, ..., z5]

# Initialisation du point de départ (Warm-start)
set_start_value(x, 1.0)
set_start_value(y, 1.0)

# Étape 3 : Déclarer la fonction objectif avec @objective (Min ou Max)
# En Python : model.obj = Objective(expr = ..., sense=minimize)
@objective(model, Min, x^2 + 2*x*y + y^2)

# Étape 4 : Ajouter les contraintes avec @constraint
# En Python : model.c1 = Constraint(expr = x + y == 1)
@constraint(model, c_egalite, x + y == 1)
@constraint(model, c_inegalite, 2*x - y <= 3)

# Contrainte vectorielle / famille de contraintes :
@constraint(model, [i=1:5], z[i] >= i)

# Étape 5 : Lancer la résolution
# En Python : solver.solve(model)
optimize!(model)

# Étape 6 : Extraire les valeurs optimales
# En Python : val = model.x.value
x_opt = value(x)                         # Valeur de x*
y_opt = value(y)                         # Valeur de y*
z_opt = value.(z)                        # ⚠️ Attention au POINT . pour un vecteur de variables !
f_opt = objective_value(model)           # Valeur optimale du coût f(x*, y*)

# Étape 7 : Multiplicateurs de Lagrange (variables duales KKT)
# En Python : model.dual[model.c_egalite]
lambda_eq = dual(c_egalite)
```

---

## 9. CALCUL SYMBOLIQUE EXPRESS (`SymPy.jl`)
> Importer : `using SymPy`
> Équivalent direct de `sympy` en Python pour calculer analytiquement gradients, hessiens et KKT.

```julia
using SymPy

# Déclarer des variables symboliques
# En Python : x, y, lam = sp.symbols('x y lam')
@syms x y λ
a, b = symbols("a b", positive=true)

# Définir l'expression
f = x * y
contrainte = (x/a)^2 + (y/b)^2 - 1

# Lagrangien L = f + λ * h
L = f + λ * contrainte

# Dériver symboliquement par rapport à x, y, λ
# En Python : sp.diff(L, x)
dL_dx = SymPy.diff(L, x)
dL_dy = SymPy.diff(L, y)
dL_dλ = SymPy.diff(L, λ)   # redonne la contrainte

# Résoudre le système KKT dL/dx = 0, dL/dy = 0, dL/dλ = 0
# En Python : sp.solve([dL_dx, dL_dy, dL_dλ], [x, y, lam])
solutions = SymPy.solve([dL_dx, dL_dy, dL_dλ], [x, y, λ])
```

---

## 10. TABLEAU COMPARATIF DIRECT : JULIA VS PYTHON

| Action | Julia | Python (NumPy / SciPy / Matplotlib) |
| :--- | :--- | :--- |
| **Premier élément** | `v[1]` | `v[0]` |
| **Dernier élément** | `v[end]` | `v[-1]` |
| **Tranche de 1 à 3** | `v[1:3]` *(1, 2, 3 inclus)* | `v[0:3]` *(0, 1, 2, borne fin exclue)* |
| **Boucle `for`** | `for i in 1:10 ... end` | `for i in range(1, 11):` |
| **Boucle `while`** | `while cond ... end` | `while cond:` |
| **Condition alternative** | `elseif` | `elif` |
| **Créer vecteur 1D** | `[1, 2, 3]` *(virgules)* | `np.array([1, 2, 3])` |
| **Créer matrice 2D** | `[1 2 ; 3 4]` *(espaces & `;`)* | `np.array([[1, 2], [3, 4]])` |
| **Matrice de zéros** | `zeros(3, 3)` | `np.zeros((3, 3))` |
| **Matrice gaussienne** | `randn(3, 3)` | `np.random.randn(3, 3)` |
| **Produit matriciel** | `A * B` ou `A * x` | `A @ B` ou `A @ x` |
| **Produit terme à terme** | `A .* B` | `A * B` |
| **Puissance terme à terme** | `A .^ 2` | `A ** 2` |
| **Transposée** | `A'` | `A.T` |
| **Résoudre $Ax = b$** | `A \ b` | `np.linalg.solve(A, b)` |
| **SVD** | `U, S, Vt = svd(M)` | `U, S, Vt = np.linalg.svd(M)` |
| **Valeurs propres** | `eigvals(A)` | `np.linalg.eigvals(A)` |
| **Norme** | `norm(x)` | `np.linalg.norm(x)` |
| **Produit scalaire** | `dot(x, y)` | `np.dot(x, y)` ou `x @ y` |
| **Gradient automatique** | `ForwardDiff.gradient(f, x)` | `jax.grad(f)(x)` |
| **Hessien automatique** | `ForwardDiff.hessian(f, x)` | `jax.hessian(f)(x)` |
| **Minimisation BFGS** | `optimize(f, x0, BFGS())` | `scipy.optimize.minimize(f, x0, method='BFGS')` |
| **Superposer un plot** | `plot!(x, y)` | `plt.plot(x, y)` *(sans recréer de figure)* |
| **Courbes de niveau** | `contour(x, y, Z)` | `plt.contour(x, y, Z)` |
| **Modèle d'optimisation** | `model = Model(Ipopt.Optimizer)` | `model = ConcreteModel()` (Pyomo) |
| **Variable d'optimisation**| `@variable(model, x >= 0)` | `model.x = Var(bounds=(0, None))` |
| **Contrainte JuMP** | `@constraint(model, x + y == 1)` | `model.c = Constraint(expr=x + y == 1)` |
| **Résolution JuMP** | `optimize!(model)` | `solver.solve(model)` |
| **Valeur optimale JuMP** | `value(x)` ou `value.(z)` | `model.x.value` |
