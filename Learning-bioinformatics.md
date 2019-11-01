This article introduces you to the basics of Linux, common commands usage, and software installation, and the whole-genome sequencing technology was also introduced to help you get started with bioinformatics.
<!--more-->

# 1. Learning Linux

## (A) Directory structure and path

__Root directory:__ The root directory is the top-level directory of a file system, which was represented by __"/"__, and all other directories are subdirectories of the root directory.

__Home directory:__ A home directory, represented by __"~/"__, is the directory that serves as the repository for a user's personal files, directories and programs. It is also the directory that a user is first in after logging into the system.

__Absolute path:__ An absolute path, also known as full path, refers to the absolute location of a directory or file, and is the full path starting from the root directory, such as "/home/bio/". The absolute path of the current directory can be obtained by the __"pwd"__ command.

__Relative path:__ A relative path is a way to specify the location of a directory relative to another directory. The relative path does not need to start from the root directory.

__Current directory:__ The current path is represented by __"./"__.

__Parent directory:__ The __"../"__ represents the parent directory, __"../../"__ represents parent directory of the parent directory, and so on.

## (B) Nomenclature

__(i)__ Documents and directories need to be named in English, with letters, numbers, and underscores;

__(ii)__ Avoid using spaces in the names of documents and directories;

__(iii)__ The name is case sensitive.

## (C) Terminal tools

A terminal is a tool for running Linux commands, similar to the command-line tool of Windows.

![Terminal of Linux](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/Terminal.png)
<center>Terminal of Linux</center>

When remotely manipulating a Linux server, users can use third-party terminal tools such as [PuTTy](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) software.

![PuTTy Configuration](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/putty.png)
<center>PuTTy Configuration</center>

 File transfer between the local computer and the remote server can be done via FTP software, such as [FileZilla](https://filezilla-project.org/). Enter the server's IP address, username, password, and port to sign in the server. If the server uses the FTP protocol, the port should be __21__. If the SFTP protocol is used, the port is set to __22__.

 ![FileZilla Configuration](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/filezilla.png)
 <center>FileZilla Configuration</center>

## (D) Commonly used commands

__pwd:__ Get the absolute path of the current location
```
$pwd
```

![pwd](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/pwd.png)
<center>pwd</center>

__mkdir:__ Create a directory
```
$mkdir tools
```

__ls:__ View the contents of the current directory
```
$ls
```

View all directories and files (including hidden contents)
```
$ls -a
```

View the contents of the root directory
```
$ls /
```

View the contents of the home directory
```
$ls ~/
```

__cd:__ Switch path

Go to the "tools" directory
```
$cd tools
```

__vim:__ create/edit a document
All of the following operations must be performed in English input mode. Firstly, create a new document named "example.txt" and enter some words.
```
$vim example.txt
```

The user is unable to enter content until the __"i"__ key was pressed to switch to input mode. When __"--INSERT --"__ appears in the lower left corner, users can enter text. When the input is completed, users need to press the __“ESC”__ button to exit the edit mode. At this time, the word “--INSERT --” disappears. Press __"shift + ;"__ to switch to the vim mode, and a __":"__ appears in the lower left corner. Enter __"wq!"__ to save your changes and exit.

Check if the created file is in the directory.
```
$ls
```
__cp:__ copy directories or files

Copy the created "example.txt" document to the parent directory.
```
$cp example.txt ../
```

Check if the document was copied successfully.
```
$ls ../
```
__rm:__ delete the directories or files

Delete the "example.txt" document in the tools directory.
```
$rm example.txt
```
Check if the document has been deleted successfully.
```
$ls
```
__mv:__ move or rename

Move the "example.txt" document in the parent directory to the current directory.
```
$mv ../example.txt ./
```

Check if the document was moved successfully.
```
$ls ../
$ls
```

Rename the "example.txt" document to "examp2.txt".
```
$mv example.txt examp2.txt
```

View the results of the rename.
```
$ls
```

__wget:__ Download

Use the wget tool to download the genomic assembly software “AbySS” to the tools directory.
```
$wget http://www.bcgsc.ca/platform/bioinfo/software/abyss/releases/2.1.5/abyss-2.1.5.tar.gz
```

__tar:__ compression/decompression

The file in "tar.gz" format can be decompressed with "tar zxvf", decompress the "abyss-2.1.5.tar.gz" that you just downloaded.
```
$tar zxvf abyss-2.1.5.tar.gz
```

__top:__ View system processes
```
$top
```

Press the key "q" to exit. Ubuntu also comes with a more intuitive tool __"htop"__ for viewing system processes.

```
$htop
```

## (E) Environment Variables

It is often necessary to set environment variables when installing software. The so-called environment variable is to tell the computer where the software was installed. The file that stores the environment variable is hidden in the user's home directory and can be viewed with the __"ls -a"__ command.

```
$ls -a ~/
```

__".bashrc"__ and __".profile"__ are both environment variable configuration files, usually we only need to edit ".bashrc".

## (F) Software Installation on Linux

### (i) Source code compilation and installation

The source code installation is suitable for all Linux distributions and macOS. Take the "AbySS" genome assembly software as an example to demonstrate the source code compilation and installation, a total of three steps are required: configuration (./configure), compilation (make) and installation (sudo make install). First enter the "AbySS" software directory, and view the files in the directory, find the configuration file "configure", and configure the software according to the instructions in "README.md".

```
$cd abyss-2.1.5/
$ls
```

"./configure" means running configure for pre-installation configuration.
```
$./configure
```

Execute compilation
```
$make
```

To install, you need the "sudo" command to provide write access to the system directory.
```
$sudo make install
```

__Note:__ The above steps only show the general installation method, but the "AbySS" software relies on some other software. Users need to install the dependency packages first, and finally install "AbySS", otherwise the installation will fail.

### (ii) Install software through the package management tool

Different Linux distributions have their own package manager. Currently used Linux distributions are mainly based on __"RedHat"__ and __"Debian"__. The package manager of the RedHat series is __"yum"__. The method is to enter __"sudo yum install -y software-name"__ in the terminal. The package manager of the Debian series is __"apt-get"__. The method is to enter __"sudo apt-get install software-name"__ in the terminal.

__Example:__ Install AbySS software in Ubuntu via apt-get, enter the command and password, and then enter "Y" as prompted and press Enter to auto-install.

```
$sudo apt-get install abyss
```

### (iii) Install software by editing environment variables

The prokaryotic gene prediction software "Prodigal" was used as an example. First find the prodigal source codes on Github, click on "Clone or download" and copy the git address. Enter the tools directory in the terminal and enter the clone command to clone the project to local computer. The command formula is __"git clone link"__.

```
$git clone https://github.com/hyattpd/Prodigal.git
```

Go to the "Prodigal" directory after the clone is complete.
```
$cd Prodigal
```

Compilation the software
```
$make
```

If the "gcc" was not installed, there will be an error message shows that the gcc command cannot be found, so users need to install gcc first. After entering the command, enter the password as prompted until the installation is complete.

```
$sudo apt-get install gcc
```

Recompile prodigal
```
$make
$ls
```

When the compilation is complete, the executable is obtained, but the system cannot find the path of prodigal, so users need to add its path to the environment variable. Open the environment variable configuration file ".bashrc" via vim.

```
$vim ~/.bashrc
```

Add the configuration statement __"export PATH=$PATH:$HOME/tools/Prodigal"__ at the end of the document. $HOME represents the home directory, and "$HOME/tools/Prodigal" represents the directory where the prodigal executable is located.

Save and exit after editing is complete. Then execute the __"source ~/.bashrc"__ command to notice the system that the ".bashrc" document has been changed.

```
$source ~/.bashrc
```

Check if the configuration is successful.
```
$prodigal -h
```

To add other software to the environment variable, just write their path behind the previous one. The paths of each software are separated by ":", and there must be no spaces.

### (iv) Create a soft link

Soft Link is similar to the shortcut of Windows system. Users can store the soft link of the executable program into the system default environment variables, such as __"/usr/bin/"__ or __"/usr/local/bin"__. Still taking the newly compiled prodigal software as an example, the formula for creating a soft link is __"sudo ln -s /home/bio/tools/Prodigal/prodigal /usr/local/bin/prodigal"__. Enter the password as prompted to complete the creation.

```
$sudo ln -s /home/bio/tools/Prodigal/prodigal /usr/local/bin/prodigal
```

Check if the soft link is created successfully by using the "whereis" command.
```
$whereis prodigal
```

__Notice:__ Users must enter the absolute path when creating a soft link, otherwise you will get error message "Too many levels of symbolic links".

### (v) Install the software via Anaconda Package Manager

Anaconda is a free, platform-agnostic, easy-to-install package manager and environment manager. Bioconda is a channel for the conda package manager specializing in bioinformatics software. When installing the software via conda, all the dependencies will be installed with one command, which saves time and reduces the installation difficulty. Bioconda currently has more than 600 contributors and 500 members, and most bioinformatics software is included. Users can go to the official website to search for the software they need.

__Installation of conda__

Here, [Miniconda](https://docs.conda.io/en/latest/miniconda.html) will be installed, go to the [official website](https://docs.conda.io/en/latest/miniconda.html), and select the installation file suitable for your system and python version.

```
$wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```

__start installation__
```
$bash Miniconda3-latest-Linux-x86_64.sh
```

Press Enter when prompted to view the license, enter "yes" and press "Enter" to continue. Press "Enter" to confirm the installation location. Miniconda is installed in the miniconda3 directory under the home directory. Type "yes" and press "Enter" to initialize. Finally run the "source ~/.bashrc" command.

__Set up bioconda channel__

Add the channels by entering the following three commands in the terminal:
```
$conda config --add channels defaults
$conda config --add channels bioconda
$conda config --add channels conda-forge
```

Now, bioconda was configured and bioinformatics software can be installed via conda. Next, the mapping software "bwa" will be installed via conda.

```
$conda install bwa
```

Enter __"y"__ as prompted to complete the installation.

## (G) Install bioinformatics software on MacOS

### (i) Source code compilation and installation

The source code installation method of macOS is same as the Linux installation method.

### (ii) Create a soft link

The configuration method is the same as Linux.

### (iii) Install software by adding environment variables

The macOS environment variable configuration method is the same as that of the Linux, but the configuration file is ".bash_profile" in the home directory. Run the following command to edit it.

```
$vim ~/.bash_profile
```

After the editing is completed and saved, users need to run the source command.

```
$source ~/.bash_profile
```

### (iv) Install software through the package management tool

The package manager of macOS is Homebrew, and it can be installed with the following command.

```
$ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Install mapping software "bwa" via Homebrew.
```
$brew install bwa
```

### (v) Configuration Anaconda on macOS

Installation of Miniconda3
```
$wget https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh
$sh Miniconda3-latest-MacOSX-x86_64.sh
$source ~/.bash_profile
```

Add channels of Bioconda
```
$conda config --add channels defaults
$conda config --add channels bioconda
$conda config --add channels conda-forge
```

Installation of the software bwa
```
$conda install bwa
```

# 2. Sequencing technology

## (A) "Next-generation" sequencing

The core idea of the next-generation sequencing technology (NGS) is “Sequencing by Synthesis”, which determines the sequence of DNA by capturing the newly added dNTP. The most widely used platform is mainly Illumina's products. The advantages of NGS includes high throughput, scalability, low error rate, low cost, and speed.

__Terms in Illumina sequencing:__

__Read length:__ The number of base pairs (bp) sequenced from a DNA fragment.

__Insert size:__ The length of sequence between paired-end adapters.

__Junction:__ The unsequenced part in the middle of the insert.

__Flowcell:__ The location where the sequencing reaction occurs. One flowcell contains 8 lanes.

__Lane:__ There are eight lanes on each flowcell, samples can be loaded on the lane for simultaneous analysis on the Illumina sequencing system.

__Raw data:__ Reads with adapters, linker, low quality sequences and short sequences.

__Clean data:__ The adapters, linker, low-quality reads, shorter reads and reads produced by ribosomal RNA and ncRNA were removed from Raw data.

__Data size:__ (Read length) x (Reads number).

## (B) Third-generation sequencing
Third-generation sequencing, also known as single-molecule sequencing, the sequencing process does not require PCR amplification step and can produce ultra-long reads, which can span regions with high GC content and highly repetitive regions. Currently used sequencing platforms include Pacific Biosciences (PacBio) and Oxford Nanopore.

__PacBio__ uses SMRT Cell as a carrier for sequencing reactions. PacBio also uses “Sequencing by Synthesis” method, sequencing reactions are carried out in nanopores, and a DNA polymerase and a DNA template are immobilized in a nanopore. The dNTP fluorescence signal is detected during the extension reaction to determine the base sequence. The __nanopore__ sequencing technology developed by Oxford is truly real-time sequencing, which is based on electrical signals to determine the bases.

## (C) Common sequence format

__Fastq__

A FASTQ file is a text file that contains the sequence data from the clusters that pass filter on a [flow cell](https://support.illumina.com/bulletins/2016/04/fastq-files-explained.html). Reads data are usually in fastq format, and each read contains 4 lines, the first line describes information about sequencing, the second line contains nucleotide sequence, the third line generally has no information, and the fourth line shows the sequencing quality of each base in the second line.

__Fasta__

The [FASTA format](http://scikit-bio.org/docs/0.5.2/generated/skbio.io.format.fasta.html?highlight=fasta#module-skbio.io.format.fasta) is a text-based format for representing nucleotide sequences or amino acid sequences. Each sequence including two parts, the first part contains ID of the sequence with __">"__ at the start, the second part contains the nucleotide sequences or amino acid sequences.

__Genbank__

[GenBank format](http://scikit-bio.org/docs/0.5.2/generated/skbio.io.format.genbank.html) stores sequence and its annotation together.

__GFF3__

[GFF3](http://scikit-bio.org/docs/0.5.2/generated/skbio.io.format.gff3.html?highlight=gff#module-skbio.io.format.gff3) (Generic Feature Format version 3) describes features for biological sequences. Each line consisting of 9 tab-delimited columns.

## (D) Basic concepts of genome assembly

__Sequencing depth:__ Sequencing depth refers to the ratio of the total number of bases (read length x reads number) obtained by sequencing to the haploid genome length.

__Coverage:__ Coverage refers to the proportion of sequences obtained by sequencing to the whole genome. Due to the presence of complex regions such as high GC and repetitive sequences in the genome, sequences obtained by sequencing often fail to cover all regions of the genome. For example, the coverage is 96%, indicating that 4% of the genome regions were not sequenced.

__Read, Contig and Scaffold:__
The sequences obtained by sequencing were called __reads__. the sequence assembled from reads according to their overlap is known as __contig__. The contigs are arranged in order according to the pair ends information to obtain a __scaffold__.

__N50:__ [N50](http://www.metagenomics.wiki/pdf/definition/assembly/n50) is a measure to describe the quality of assembled genomes that are fragmented in contigs of different length. The N50 is defined as the minimum contig length needed to cover 50% of the genome.
