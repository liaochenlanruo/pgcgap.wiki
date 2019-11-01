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

![mkdir tools](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/mkdir.png)

__ls:__ View the contents of the current directory
```
$ls
```

![ls](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/ls1.png)

View all directories and files (including hidden contents)
```
$ls -a
```

![ls -a](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/lsa.png)

View the contents of the root directory
```
$ls /
```

![ls /](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/lsroot.png)

View the contents of the home directory
```
$ls ~/
```

![ls ~/](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/lshome.png)

__cd:__ Switch path

Go to the "tools" directory
```
$cd tools
```

![cd tools](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/cdtools.png)

__vim:__ create/edit a document
All of the following operations must be performed in English input mode. Firstly, create a new document named "example.txt" and enter some words.
```
$vim example.txt
```

![vim example.txt](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/vimexample.png)
![vim example.txt](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/unwritable.png)

The user is unable to enter content until the __"i"__ key was pressed to switch to input mode. When __"--INSERT --"__ appears in the lower left corner, users can enter text.

![INSERT](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/viminsert.png)
![input](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/inputsth.png)

When the input is completed, users need to press the __“ESC”__ button to exit the edit mode. At this time, the word “--INSERT --” disappears.

![ESC](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/vimesc.png)

Press __"shift + ;"__ to switch to the vim mode, and a __":"__ appears in the lower left corner.

![shift + ;](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/vimshift.png)

Enter __"wq!"__ to save your changes and exit.

![wq!](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/vimquit.png)

Check if the created file is in the directory.
```
$ls
```

![ls](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/ls2.png)

__cp:__ copy directories or files

Copy the created "example.txt" document to the parent directory.
```
$cp example.txt ../
```

![cp](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/cpup.png)

Check if the document was copied successfully.
```
$ls ../
```

![ls ../](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/lsup.png)

__rm:__ delete the directories or files

Delete the "example.txt" document in the tools directory.
```
$rm example.txt
```

![rm example.txt](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/rmexample.png)

Check if the document has been deleted successfully.
```
$ls
```

![ls](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/ls3.png)

__mv:__ move or rename

Move the "example.txt" document in the parent directory to the current directory.
```
$mv ../example.txt ./
```

![mv ../example.txt ./](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/mv1.png)

Check if the document was moved successfully.
```
$ls ../
$ls
```

![ls](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/ls4.png)

Rename the "example.txt" document to "examp2.txt".
```
$mv example.txt examp2.txt
```

![mv example.txt examp2.txt](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/rename.png)

View the results of the rename.
```
$ls
```

![ls](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/lsrename.png)

__wget:__ Download

Use the wget tool to download the genomic assembly software “AbySS” to the tools directory.
```
$wget http://www.bcgsc.ca/platform/bioinfo/software/abyss/releases/2.1.5/abyss-2.1.5.tar.gz
```

![wget](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/wgetabyss.png)

__tar:__ compression/decompression

The file in "tar.gz" format can be decompressed with "tar zxvf", decompress the "abyss-2.1.5.tar.gz" that you just downloaded.
```
$tar zxvf abyss-2.1.5.tar.gz
```

![tar](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/tar.png)

__top:__ View system processes
```
$top
```

![top](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/top.png)

Press the key "q" to exit. Ubuntu also comes with a more intuitive tool __"htop"__ for viewing system processes.

```
$htop
```

![htop](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/htop.png)

## (E) Environment Variables

It is often necessary to set environment variables when installing software. The so-called environment variable is to tell the computer where the software was installed. The file that stores the environment variable is hidden in the user's home directory and can be viewed with the __"ls -a"__ command.

```
$ls -a ~/
```

![ls -a ~/](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/lsahome.png)

__".bashrc"__ and __".profile"__ are both environment variable configuration files, usually we only need to edit ".bashrc".

## (F) Software Installation on Linux

### (i) Source code compilation and installation

The source code installation is suitable for all Linux distributions and macOS. Take the "AbySS" genome assembly software as an example to demonstrate the source code compilation and installation, a total of three steps are required: configuration (./configure), compilation (make) and installation (sudo make install). First enter the "AbySS" software directory, and view the files in the directory, find the configuration file "configure", and configure the software according to the instructions in "README.md".

```
$cd abyss-2.1.5/
$ls
```

![cd abyss-2.1.5](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/lsabyss.png)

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

![sudo apt-get install abyss](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/aptabyss1.png)
![sudo apt-get install abyss](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/aptabyss2.png)

### (iii) Install software by editing environment variables

The prokaryotic gene prediction software "Prodigal" was used as an example. First find the prodigal source codes on Github, click on "Clone or download" and copy the git address.

![git](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/githubprodigal.png)

Enter the tools directory in the terminal and enter the clone command to clone the project to local computer. The command formula is __"git clone link"__.

```
$git clone https://github.com/hyattpd/Prodigal.git
```

![git clone](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/cloneprodigal.png)

Go to the "Prodigal" directory after the clone is complete.
```
$cd Prodigal
```

![cd Prodigal](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/cdprodigal.png)

Compilation the software
```
$make
```

![make](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/makeprodigal.png)

If the "gcc" was not installed, there will be an error message shows that the gcc command cannot be found, so users need to install gcc first. After entering the command, enter the password as prompted until the installation is complete.

```
$sudo apt-get install gcc
```

![install gcc](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/installgcc.png)

Recompile prodigal
```
$make
$ls
```

![Recompile prodigal](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/lsprodigal.png)

When the compilation is complete, the executable is obtained, but the system cannot find the path of prodigal, so users need to add its path to the environment variable. Open the environment variable configuration file ".bashrc" via vim.

```
$vim ~/.bashrc
```

![vim ~/.bashrc](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/vimbashrc.png)

Add the configuration statement __"export PATH=$PATH:$HOME/tools/Prodigal"__ at the end of the document. "$HOME" represents the user home directory, and "$HOME/tools/Prodigal" represents the directory where the prodigal executable is located.

![environment variable](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/prodigalpath.png)

Save and exit after editing is complete. Then execute the __"source ~/.bashrc"__ command to notice the system that the ".bashrc" document has been changed.

```
$source ~/.bashrc
```

![source ~/.bashrc](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/sourcebashrc.png)

Check if the configuration is successful.
```
$prodigal -h
```

![prodigal -h](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/prodigalhelp.png)

To add other software to the environment variable, just write their path behind the previous one. The paths of each software are separated by ":", and there must be no spaces.

![environment variables](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/multiplepath.png)

### (iv) Create a soft link

Soft Link is similar to the shortcut of Windows system. Users can store the soft link of the executable program into the system default environment variables, such as __"/usr/bin/"__ or __"/usr/local/bin"__. Still taking the newly compiled prodigal software as an example, the formula for creating a soft link is __"sudo ln -s /home/bio/tools/Prodigal/prodigal /usr/local/bin/prodigal"__. Enter the password as prompted to complete the creation.

```
$sudo ln -s /home/bio/tools/Prodigal/prodigal /usr/local/bin/prodigal
```

Check if the soft link is created successfully by using the "whereis" command.
```
$whereis prodigal
```

![whereis prodigal](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/whereisprodigal.png)

__Notice:__ Users must enter the absolute path when creating a soft link, otherwise you will get error message "Too many levels of symbolic links".

### (v) Install the software via Anaconda Package Manager

[Anaconda](https://www.anaconda.com/) is a free, platform-agnostic, easy-to-install package manager and environment manager. [Bioconda](http://bioconda.github.io/) is a channel for the conda package manager specializing in bioinformatics software. When installing the software via conda, all the dependencies will be installed with one command, which saves time and reduces the installation difficulty. Bioconda currently has more than 600 contributors and 500 members, and most bioinformatics software is included. Users can go to the official website to search for the software they need.

__Installation of conda__

Here, [Miniconda](https://docs.conda.io/en/latest/miniconda.html) will be installed, go to the [official website](https://docs.conda.io/en/latest/miniconda.html), and select the installation file suitable for your system and python version.

![Miniconda](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/Minicondapackages.png)

```
$wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```

![wget](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/DownloadMiniconda.png)

__start installation__
```
$bash Miniconda3-latest-Linux-x86_64.sh
```

Press Enter when prompted to view the license, enter "yes" and press "Enter" to continue. Press "Enter" to confirm the installation location. Miniconda is installed in the miniconda3 directory under the home directory. Type "yes" and press "Enter" to initialize. Finally run the "source ~/.bashrc" command.

![install miniconda3](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/initialMiniconda.png)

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

![conda install bwa](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/installbwa.png)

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

- __Read length:__ The number of base pairs (bp) sequenced from a DNA fragment.

- __Insert size:__ The length of sequence between paired-end adapters.

- __Junction:__ The unsequenced part in the middle of the insert.

- __Flowcell:__ The location where the sequencing reaction occurs. One flowcell contains 8 lanes.

- __Lane:__ There are eight lanes on each flowcell, samples can be loaded on the lane for simultaneous analysis on the Illumina sequencing system.

- __Raw data:__ Reads with adapters, linker, low quality sequences and short sequences.

- __Clean data:__ The adapters, linker, low-quality reads, shorter reads and reads produced by ribosomal RNA and ncRNA were removed from Raw data.

- __Data size:__ (Read length) x (Reads number).

![Terms](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/nextseqs.png)

## (B) Third-generation sequencing
Third-generation sequencing, also known as single-molecule sequencing, the sequencing process does not require PCR amplification step and can produce ultra-long reads, which can span regions with high GC content and highly repetitive regions. Currently used sequencing platforms include Pacific Biosciences (PacBio) and Oxford Nanopore.

__PacBio__ uses SMRT Cell as a carrier for sequencing reactions. PacBio also uses “Sequencing by Synthesis” method, sequencing reactions are carried out in nanopores, and a DNA polymerase and a DNA template are immobilized in a nanopore. The dNTP fluorescence signal is detected during the extension reaction to determine the base sequence. The __nanopore__ sequencing technology developed by Oxford is truly real-time sequencing, which is based on electrical signals to determine the bases.

<caption>Table 1. Characteristics, strengths and weaknesses of commonly used sequencing platforms (Besser et al. 2018)</caption>
<table border="1">
<tr>
<th>Platform\Instrument</th>
<th>Throughput (Gb)</th>
<th>Read length (bp)</th>
<th>Strength</th>
<th>Weakness</th>
</tr>
<tr>
<td><B>Sanger sequencing</B></td>
</tr>
<tr>
<td>ABI 3500/3730</td>
<td>0.0003</td>
<td>Up to 1 kb</td>
<td>Read accuracy and length</td>
<td>Cost and throughput</td>
</tr>
<tr>
<td><B>Illumina</B></td>
</tr>
<tr>
<td>MiniSeq</td>
<td>1.7–7.5</td>
<td>1×75 to ×150</td>
<td>Low initial investment</td>
<td>Run and read length</td>
</tr>
<tr>
<td>MiSeq</td>
<td>0.3–15</td>
<td>1×36 to 2×300</td>
<td>Read length, scalability</td>
<td>Run length</td>
</tr>
<tr>
<td>NextSeq</td>
<td>10–120</td>
<td>1×75 to 2×150</td>
<td>Throughput</td>
<td>Run and read length</td>
</tr>
<tr>
<td>HiSeq (2500)</td>
<td>10–1000</td>
<td>×50 to ×250</td>
<td>Read accuracy, throughput</td>
<td>High initial investment, run</td>
</tr>
<tr>
<td>NovaSeq 5000/6000</td>
<td>2000–6000</td>
<td>2×50 to ×150</td>
<td>Read accuracy, throughput</td>
<td>High initial investment, run</td>
</tr>
<tr>
<td><B>IonTorrent</B></td>
</tr>
<tr>
<td>PGM</td>
<td>0.08–2</td>
<td>Up to 400</td>
<td>Read length, speed</td>
<td>Throughput, homopolymers</td>
</tr>
<tr>
<td>S5</td>
<td>0.6–15</td>
<td>Up to 400</td>
<td>Read length, speed</td>
<td>Homopolymers</td>
</tr>
<tr>
<td>Proton</td>
<td>10–15</td>
<td>Up to 200</td>
<td>Speed, throughput</td>
<td>Homopolymers</td>
</tr>
<tr>
<td><B>Pacific BioSciences</B></td>
</tr>
<tr>
<td>PacBio RSII</td>
<td>0.5–1</td>
<td>Up to 60 kb</td>
<td>ead length, speed (Average 10 kb, N50 20 kb)</td>
<td>High error rate and initial</td>
</tr>
<tr>
<td>Sequel</td>
<td>5–10</td>
<td>Up to 60 kb</td>
<td>Read length, speed (Average 10 kb, N50 20 kb)</td>
<td>High error rate</td>
</tr>
<tr>
<td><B>Oxford Nanopore</B></td>
</tr>
<tr>
<td>MInION</td>
<td>0.1–1</td>
<td>Up to 100 kb</td>
<td>Read length, portability</td>
<td>High error rate, run length</td>
</tr>
</table>

## (C) Common sequence format

__Fastq__

A FASTQ file is a text file that contains the sequence data from the clusters that pass filter on a [flow cell](https://support.illumina.com/bulletins/2016/04/fastq-files-explained.html). Reads data are usually in fastq format, and each read contains 4 lines, the first line describes information about sequencing, the second line contains nucleotide sequence, the third line generally has no information, and the fourth line shows the sequencing quality of each base in the second line.

![FASTQ](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/fastq.png)

<caption>Table 2. Descriptions of the first line of the fastq file</caption>
<table border="1">
<tr>
<th>Strings</th>
<th>Description</th>
</tr>
<tr>
<td>@ST-E00310</td>
<td>The unique instrument name</td>
</tr>
<tr>
<td>147</td>
<td>The run id</td>
</tr>
<tr>
<td>HVT25CCXX</td>
<td>The flowcell id</td>
</tr>
<tr>
<td>3</td>
<td>Flowcell lane</td>
</tr>
<tr>
<td>1011</td>
<td>The number within the flowcell lane</td>
</tr>
<tr>
<td>13382</td>
<td>‘x’-coordinate of the cluster within the title</td>
</tr>
<tr>
<td>1819</td>
<td>‘y’-coordinate of the cluster within the title</td>
</tr>
<tr>
<td>1</td>
<td>The number of a pair, 1 or 2 (paired-end or mate-pair reads only)</td>
</tr>
<tr>
<td>N</td>
<td>Y if the read fails filter (read is bad), N otherwise</td>
</tr>
<tr>
<td>0</td>
<td>0 when none of the control bits are on, otherwise it is an even number</td>
</tr>
<tr>
<td>TGAAGACA</td>
<td>Index sequence</td>
</tr>
</table>

__Fasta__

The [FASTA format](http://scikit-bio.org/docs/0.5.2/generated/skbio.io.format.fasta.html?highlight=fasta#module-skbio.io.format.fasta) is a text-based format for representing nucleotide sequences or amino acid sequences. Each sequence including two parts, the first part contains ID of the sequence with __">"__ at the start, the second part contains the nucleotide sequences or amino acid sequences.

![FASTA](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/fasta.png)

__Genbank__

[GenBank format](http://scikit-bio.org/docs/0.5.2/generated/skbio.io.format.genbank.html) stores sequence and its annotation together.

![Genbank](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/Genbank.png)

__GFF3__

[GFF3](http://scikit-bio.org/docs/0.5.2/generated/skbio.io.format.gff3.html?highlight=gff#module-skbio.io.format.gff3) (Generic Feature Format version 3) describes features for biological sequences. Each line consisting of 9 tab-delimited columns.

![GFF3](https://liaochenlanruo.hzaubmb.org/imgs/pgcgap/Linux_WGS/GFF3.PNG)

## (D) Basic concepts of genome assembly

__Sequencing depth:__ Sequencing depth refers to the ratio of the total number of bases (read length x reads number) obtained by sequencing to the haploid genome length.

__Coverage:__ Coverage refers to the proportion of sequences obtained by sequencing to the whole genome. Due to the presence of complex regions such as high GC and repetitive sequences in the genome, sequences obtained by sequencing often fail to cover all regions of the genome. For example, the coverage is 96%, indicating that 4% of the genome regions were not sequenced.

__Read, Contig and Scaffold:__
The sequences obtained by sequencing were called __reads__. the sequence assembled from reads according to their overlap is known as __contig__. The contigs are arranged in order according to the pair ends information to obtain a __scaffold__.

__N50:__ [N50](http://www.metagenomics.wiki/pdf/definition/assembly/n50) is a measure to describe the quality of assembled genomes that are fragmented in contigs of different length. The N50 is defined as the minimum contig length needed to cover 50% of the genome.

# Referances

Besser J, Carleton HA, Gerner-Smidt P, Lindsey RL, Trees E. Next-generation sequencing technologies and their application to the study and control of bacterial infections. *Clinical Microbiology and Infection*, 2018, 24: 335-341
