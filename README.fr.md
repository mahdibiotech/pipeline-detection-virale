[🇬🇧 English](README.md) · [🇫🇷 Français](README.fr.md)

# Viral Genome Detection Pipeline

Pipeline bioinformatique pour la simulation de reads, leur alignement, l’analyse de k-mers non alignés et l’exploration de signatures virales candidates.

## Objectifs

- Simuler des reads à partir de génomes viraux au format FASTA.
- Aligner des reads simulés ou réels sur des génomes de référence.
- Extraire les reads non alignés et analyser la fréquence de leurs k-mers.
- Rechercher les k-mers fréquents dans plusieurs génomes viraux.
- Générer des rapports textuels et des graphiques pour examiner les résultats.

Ce projet illustre des étapes d’analyse comparative de séquences. Il s’agit d’un pipeline de recherche/démonstration, et non d’un outil de diagnostic clinique.

## Organisation du dépôt

| Fichier ou dossier | Rôle |
| --- | --- |
| simulate_reads.py | Simulation de reads FASTQ à partir de génomes viraux. |
| Final.py | Alignement des reads sur les génomes de référence à l’aide de k-mers et de Parasail. |
| analyse_kmers.py | Analyse des k-mers des reads non alignés. |
| validation_coronavirus.py | Recherche de k-mers candidats dans plusieurs génomes viraux. |
| requirements.txt | Dépendances Python. |
| genomes/ | Génomes de référence. |
| data/ | Données et reads FASTQ simulés. |
| results/ | Résultats des alignements, analyses et validations. |
| figures/ | Graphiques générés. |

## Prérequis et installation

- Python 3.8 ou supérieur.
- Biopython, Parasail, pandas et Matplotlib.

Installer les dépendances :

    pip install -r requirements.txt

Ou manuellement :

    pip install biopython parasail pandas matplotlib

## Étapes du pipeline

### 1. Simulation des reads

simulate_reads.py prend un fichier FASTA compressé ou non et génère un fichier FASTQ.GZ contenant le nombre de reads demandé.

### 2. Alignement sur les génomes

Final.py effectue un alignement fondé sur les k-mers avec Parasail. Les paramètres comprennent la taille des k-mers (--k) et le seuil de score (--score_threshold). Les sorties documentées incluent un TSV d’alignement et les reads non alignés.

### 3. Analyse des k-mers non alignés

analyse_kmers.py calcule la fréquence des k-mers dans les reads non alignés et produit un fichier texte des k-mers les plus fréquents ainsi qu’un graphique PNG.

### 4. Validation multi-génomes

validation_coronavirus.py recherche les k-mers fréquents dans plusieurs génomes et produit un résumé des occurrences et alignements.

## Formats

Entrées : génomes FASTA (.fna ou .fna.gz) et reads FASTQ (.fastq.gz).  
Sorties : alignements TSV, reads non alignés FASTQ.GZ, liste/graphique des k-mers dominants et résumé texte de validation multi-génomes.

## Exemple d’exécution

Simulation :

    python simulate_reads.py --fasta_path genomes/virus.fna.gz --output_path data/sim_reads.fastq.gz --num_reads 10000

Alignement :

    python Final.py --genomes genomes/genome1.fna genomes/genome2.fna --reads data/sim_reads.fastq.gz --out_dir results/ --k 11 --score_threshold 90

Analyse des k-mers :

    python analyse_kmers.py --input results/non_aligned_reads.fastq.gz --k 31 --top_n 50

Validation :

    python validation_coronavirus.py --genomes genomes/genome1.fna genomes/genome2.fna --reads1 data/reads_1.fastq.gz --reads2 data/reads_2.fastq.gz

Les noms de fichiers et paramètres doivent être adaptés aux données réellement disponibles dans le dépôt.

## Interprétation et limites

Un score d’alignement élevé peut aider à sélectionner des correspondances à examiner. Des k-mers fréquents peuvent constituer des signatures candidates, mais leur présence ne suffit pas à confirmer l’identité d’un virus. La validation multi-génomes vise à examiner leur spécificité. Toute interprétation biologique nécessite des références appropriées et une validation indépendante.

## Crédits

Projet réalisé dans le cadre d’une formation universitaire en bioinformatique.

**Auteur : Mahdi Attabi** · [GitHub](https://github.com/mahdibiotech)