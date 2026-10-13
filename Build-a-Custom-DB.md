## SLURM scripts

The code below demonstrates the workflow for processing a single sample (F0), with its FASTQ file size of 7.3 GB. You can parallelize the steps or adjust the command-line options as needed for your analysis. Step 01 is run once per sample; Steps 02–05 are run five times per sample (`run1`–`run5`), and the examples show run 1.

### Step 01. Host removal

```bash
#!/bin/bash
#SBATCH --job-name=host_removal
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16
#SBATCH --mem=96G
#SBATCH --partition=sherlock,synergy,cpu2023,cpu2025
#SBATCH --time=12:00:00

minimap2 -t 16 -y -ax map-ont --secondary=no $HOST_REF/GRCm39_GRCh38.mmi $FILTERED_FOLDER/F0.fastq.gz | samtools view -@ 4 -b -o $HOSTFREE_FOLDER/F0.host.bam -
samtools fastq -@ 4 -f 4 -T '*' $HOSTFREE_FOLDER/F0.host.bam | gzip > $HOSTFREE_FOLDER/F0.fastq.gz
```

### Step 02. Assembly of long reads into contigs (contiguous sequence)

```bash
#!/bin/bash
#SBATCH --job-name=metaFlye
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=32
#SBATCH --mem=64G
#SBATCH --partition=bigmem
#SBATCH --time=24:00:00

flye --nano-hq $HOSTFREE_FOLDER/F0.fastq.gz --out-dir $ASSEMBLY_FOLDER/F0_run1 --meta --threads 32
```

### Step 03. Polishing (INDEL correction) of the resulting assembly

```bash
#! /bin/bash
#SBATCH --job-name=medaka
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --mem=16G
#SBATCH --partition=single
#SBATCH --time=24:00:00

medaka_consensus -i $HOSTFREE_FOLDER/F0.fastq.gz -d $ASSEMBLY_FOLDER/F0_run1/assembly.fasta -o $MEDAKA_FOLDER/F0_run1 -m r1041_e82_400bps_sup_v5.2.0
```

### Step 04. Binning of contigs into MAGs (Metagenome-Assembled Genomes)

```bash
#! /bin/bash
#SBATCH --job-name=semibin2
#SBATCH --nodes=1
#SBATCH --ntasks=2
#SBATCH --cpus-per-task=1
#SBATCH --mem=4G
#SBATCH --partition=single
#SBATCH --time=24:00:00

SemiBin2 single_easy_bin -i $MEDAKA_FOLDER/F0_run1/consensus.fasta -b $MEDAKA_FOLDER/F0_run1/calls_to_draft.bam -o $BIN_FOLDER/F0_run1 --environment human_gut --sequencing-type long_read -t 2
```

### Step 05. Quality assessment of MAGs

```bash
#! /bin/bash
#SBATCH --job-name=checkm2
#SBATCH --nodes=1
#SBATCH --ntasks=8
#SBATCH --cpus-per-task=1
#SBATCH --mem=16G
#SBATCH --partition=single
#SBATCH --time=24:00:00

export CHECKM2DB="$REF_FOLDER/uniref100.KO.1.dmnd"
checkm2 predict -i $BIN_FOLDER/F0_run1/output_bins --output_directory $CHECKM2_FOLDER/F0_run1 -x fa.gz --threads 8
```

### Step 06. Pooling the five runs

```bash
#!/bin/bash
#SBATCH --job-name=pool
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --partition=sherlock,synergy,cpu2023,cpu2025
#SBATCH --time=01:00:00

# hq_bins.txt: paths of the high-quality bins (Step 05) from run1-run5 of sample F0
skani triangle -l $POOL_FOLDER/F0/hq_bins.txt -E -o $POOL_FOLDER/F0/skani_edges.tsv
# Group bins at ANI >= 95 (single linkage), keep groups found in >= 3 of 5 runs,
# and copy each group's representative to $POOL_FOLDER/F0/<MAG>.fa.gz
```

### Step 07. Taxonomic classification of MAGs

```bash
#! /bin/bash
#SBATCH --job-name=gtdbtk
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=12
#SBATCH --mem=124G
#SBATCH --partition=bigmem
#SBATCH --time=12:00:00

export GTDBTK_DATA_PATH=$REF_FOLDER/gtdbtk/release226
gtdbtk classify_wf --genome_dir $POOL_FOLDER/F0 --out_dir $GTDBTK_FOLDER/F0 --extension fa.gz --cpus 12
```

### Step 08. Dereplication across samples

```bash
#!/bin/bash
#SBATCH --job-name=derep
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --partition=sherlock,synergy,cpu2023,cpu2025
#SBATCH --time=01:00:00

# all_mags.txt: paths of the pooled MAGs (Step 06) of every sample
skani triangle -l $DEREP_FOLDER/all_mags.txt -E -o $DEREP_FOLDER/skani_edges.tsv
# Group at ANI >= 95 (single linkage), split groups by GTDB-Tk species (Step 07),
# and write one representative per species to $MAG_FOLDER/MAGnnn.fa
```

### Step 09. Create a custom DB using the MAGs (Kraken2)

The custom taxonomy (`names.dmp`, `nodes.dmp`) and the `|kraken:taxid|` contig headers are written first; see [Custom Database Generation](https://github.com/Snyder-Institute/Griffin-Pipeline/blob/main/HMAcustomDB.md), Step 09.

```bash
#!/bin/bash
#SBATCH --job-name=k2build
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16
#SBATCH --mem=128G
#SBATCH --partition=sherlock,synergy,cpu2023,cpu2025
#SBATCH --time=06:00:00

cd $CUSTOMDB_FOLDER
for f in MAG*.fa; do k2 add-to-library --db myDB --file $f; done
k2 build --db myDB --kmer-len 35 --minimizer-len 31 --threads 16
```
