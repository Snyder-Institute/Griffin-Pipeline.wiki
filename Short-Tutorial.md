# Welcome to the Griffin-Pipeline Wiki!

  * This Wiki is intended to support users at UCalgary who need to (re)process Nanopore data and optimize the workflow under limited GPU availability on the HPC cluster. **We document each step and provide the scripts used to process all data, supporting methodological transparency and research reproducibility.**

  * The main README file provides a general overview of our workflow for processing Oxford Nanopore sequencing data.

***

## SLURM scripts
### Step 01. Basecalling with Dorado

Due to limited access to GPU resources on the ARC (Advanced Research Computing) cluster at UCalgary, we configured MinKNOW to write a POD5 file every hour and submitted jobs requesting one GPU node per run. While users can feed all POD5 files together to Dorado, the queue wait time increases significantly when requesting more resources. Therefore, basecalling each POD5 file individually and subsequently merging all BAM files into a single output is more efficient. Specifically, the following script was used to perform POD5 basecalling:

```bash
#!/bin/bash
#SBATCH --job-name=Dorado
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=2
#SBATCH --mem=32G
#SBATCH --time=2:00:00
#SBATCH --gres=gpu:1
#SBATCH --partition=gpu-v100

dorado basecaller sup <INPUT>.pod5 --kit-name <KIT_INFO> --barcode-both-ends > <OUTPUT>.bam
```