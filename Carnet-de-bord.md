# Gestion de l'environnement et des imports

## Création de l'environnement conda

Depuis la racine du repo : 

```bash
conda env create -f environment.yml
```

Pour l'activer dans un terminal : 

```bash
conda activate omics-bulk
```

Pour ensuite activer l'env conda dans visual studio : 
1. `Ctrl + Shift + X` : installer l'extension  python (by microsoft)
2. Selectionner l'interpreteyr via `Ctrl + Shift + P`

## Gérer les imports relatif

La structure du dossier `src` est la suivante : 
```bash
repo/
├── src/
│   ├── omics_risk/
│   │   ├── __init__.py
│   │   └── data/geo.py
│   └── scripts/
│       └── step1_geo_explore_and_export.py

```
dans le fichier `scripts/step1_geo_explore_and_export.py` on les appels relatifs suivants : 

```
from omics_risk.data.geo import (export_tsv,harmonize_metadata_to_counts,load_counts_matrix)
```

Pour éviter l'erreur `ModuleNotFoundError: No module named 'omics_risk'` : 
- ajouter les fichier `__init__.py`
- ajouter le fichier pyproject.toml
- lancer dans l'environnement conda : `pip install -e .`
- autre option : ajouter `- pip: - -e . ` directement dans `environnment.yml` et reinstaller l'environnement conda.

# Logique du pipeline 

1. Counts
2. QC
3. DE bulk RNA-seq
4. Risk score / clustering
5. Survie
6. Enrichissement

# Téléchargment des données 

Monter le disque externe : 

```bash
sudo mount -t drvfs E: /mnt/e
```

Créer le dossier sur ton disque externe:

```bash
mkdir -p /mnt/e/GEO/GSE79668
cd /mnt/e/GEO/GSE79668
```
Télécharger les fichiers GEO : 

```bash
wget -r -nH --cut-dirs=3 -np -R "index.html*" ftp://ftp.ncbi.nlm.nih.gov/geo/series/GSE79nnn/GSE79668/
```

Vue d'ensemble des fichiers téléchargés : 

```bash
GSE79668/
├── matrix/
├── miniml/
├── soft/
└── suppl/
```

* Le fichier `suppl/GSE79668_51_tumors_sharedgenecounts.txt.gz` contient une matrice de comptage RNA-seq bulk RNA-seq déjà alignée et comptéepour 51 tumeurs.
Les lignes de la matrices representent les gènes, les colonnes les échantillons et les valeurs les comptages brutes. La matrice de comptage est utile pour DESeq2 / PyDESeq2, analyse bulk, enrichissement et le PCA / clustering.

* Le fichier `matrix/GSE79668_series_matrix.txt.gz` contient la  Version GEO-standard de l’expression
Cette matrice est souvaent log-transformée, normalisée et parfois filtrée. Ce n'est pas idéal pour DESeq2 qui necesite en entrée une matrice de comptage brute. Interessant pour pour exploration rapide, mais pas pour pipeline pro.

* Le fichier `soft/GSE79668_family.soft.gz` contient un fichier texte lisible, avec une description de l’étude
, des annotations de chaque échantillon (GSM), des infos cliniques (quand disponibles), le design expérimental.
Ce fichier permet de construire latable metadata pour comprendre les groupes, conditions et éventuellement survie / risk.

* Le fichier `miniml/GSE79668_family.xml.tgz` est identique que soft/ mais structuré en XML, utile pour paser automatiqueent en utilsant GEOparse.


# Préparation des données

## Exploration rapide au terminal de nos données.

```bash
zcat GSE79668_51_tumors_sharedgenecounts.txt.gz | column -t | less -S
```

autre commande possible : 

```bash
zcat GSE79668_51_tumors_sharedgenecounts.txt.gz | head -n 30 | csvlook -t | less -S
```
<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/cf5f7c45-a60e-46d8-b978-71df46c8acee" />

## Gestion des identifiants clinique (GEO) et rna (T_)

### Spécificité des identifiants propres à l'étude

Les identifiants internes de l'étude sont de la forme `T_07_07_A082a`  dans la matrice count:
- `T` = Tumor
- `07_07` = date
- `A082a` = code interne
on retrouve les identifiants dans le fichier soft `!Sample_title = T_07_07_A082a`

de plus on retrouve des suffixe de replication `_1`,`_2`,`_3` comme `T_06_09_A196a_2`

Dans le fichier soft 
Les identifiants ont un suffixe technique comme : `!Sample_title = T_07_07_A082a_SL11228`. Et il n'y a pas de notion de replica ici.


### Conversion du fichier soft en meta.tsv

visualisation du tsv dans visual studio à l'aide de l'extension : 
<img width="200" height="50" alt="image" src="https://github.com/user-attachments/assets/302b46a9-216b-4795-b70d-07331cb66bb4" />


