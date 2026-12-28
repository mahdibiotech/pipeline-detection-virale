[🇬🇧 English](README.md) · [🇫🇷 Français](README.fr.md)

# Viral Genome Detection Pipeline

A bioinformatics workflow for read simulation, alignment, k-mer analysis of unmapped reads and exploration of candidate viral signatures.

## Project goals

- Simulate sequencing reads from viral genomes in FASTA format.
- Align simulated or real reads against reference genomes.
- Extract unmapped reads and analyse their k-mer frequencies.
- Search frequent k-mers against multiple viral genomes.
- Generate text reports and plots to inspect the results.

This project demonstrates comparative sequence-analysis steps. It is a research/portfolio pipeline, not a clinical diagnostic tool.

## Repository structure

| File or directory | Purpose |
| --- | --- |
| simulate_reads.py | Simulate FASTQ reads from viral genome sequences. |
| Final.py | Align reads against reference genomes using k-mers and Parasail. |
| analyse_kmers.py | Analyse k-mers from unmapped reads. |
| validation_coronavirus.py | Search candidate k-mers against multiple viral genomes. |
| requirements.txt | Python dependencies. |
| genomes/ | Reference genomes. |
| data/ | Input data and simulated FASTQ reads. |
| results/ | Alignment, k-mer and validation results. |
| figures/ | Generated plots. |

## Requirements and installation

- Python 3.8 or later.
- Biopython, Parasail, pandas and Matplotlib.

Install dependencies:

    pip install -r requirements.txt

Or install them manually:

    pip install biopython parasail pandas matplotlib

## Workflow

### 1. Read simulation

simulate_reads.py accepts a compressed or uncompressed FASTA file and generates a FASTQ.GZ file containing the requested number of reads.

### 2. Read alignment

Final.py performs k-mer-based alignment with Parasail. Parameters include k-mer length (--k) and minimum score threshold (--score_threshold). Documented outputs include an alignment TSV and the unmapped reads.

### 3. K-mer analysis of unmapped reads

analyse_kmers.py counts k-mer frequencies in unmapped reads and produces a text file of the most frequent k-mers and a PNG plot.

### 4. Multi-genome validation

validation_coronavirus.py searches frequent k-mers against multiple genomes and produces a summary of occurrences and alignments.

## File formats

Inputs: reference genomes in FASTA (.fna or .fna.gz) and reads in FASTQ (.fastq.gz).  
Outputs: alignment TSV, unmapped FASTQ.GZ reads, a list/plot of dominant k-mers and a text summary of multi-genome validation.

## Example commands

Simulate reads:

    python simulate_reads.py --fasta_path genomes/virus.fna.gz --output_path data/sim_reads.fastq.gz --num_reads 10000

Align reads:

    python Final.py --genomes genomes/genome1.fna genomes/genome2.fna --reads data/sim_reads.fastq.gz --out_dir results/ --k 11 --score_threshold 90

Analyse k-mers:

    python analyse_kmers.py --input results/non_aligned_reads.fastq.gz --k 31 --top_n 50

Validate across genomes:

    python validation_coronavirus.py --genomes genomes/genome1.fna genomes/genome2.fna --reads1 data/reads_1.fastq.gz --reads2 data/reads_2.fastq.gz

Adapt file names and parameters to the input data actually available in the repository.

## Interpretation and limitations

A high alignment score can help identify matches for further inspection. Frequent k-mers may be candidate signatures, but their presence alone does not confirm viral identity. Multi-genome validation helps assess their specificity. Biological interpretation requires appropriate references and independent validation.

## Credits

Developed as part of a university bioinformatics training programme.

**Author: Mahdi Attabi** · [GitHub](https://github.com/mahdibiotech)