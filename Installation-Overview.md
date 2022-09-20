## Requirements

* Linux-like system (software has been tested on Ubuntu 20.04 but should work on any Linux distribution and could probably be ported to any other system supported by Django)

* MySQL/MariaDB (tested with MariaDB 10.3.34) (SQLite3 and PostgreSQL and others will work. See notes below.)

* Python3 (tested with 3.8.10)

* Python3 packages (See installation instructions below.)

* R (tested with version 4.2.0) (See notes below.)

* SearchGUI (tested with 4.1.16. Note that as of writing this, 4.1.17 will not work).

* PeptideShaker (tested with 2.2.9)

* Reporter (tested with 0.9.8)

* .NET (5.0) (See notes below.)

* Java (tested with openjdk 11.0.16 but Java 9+ should be supported. See notes below.)

## Installation Instructions

### Installing MetaProD, SearchGUI, PeptideShaker, and Reporter

First install MetaProD, SearchGUI, PeptideShaker, and Reporter:

1. Create a main directory for the installation. For example, this might be /home/metaprod/install for the metaprod user on the system.

3. Within the main directory, create the "software" subdirectory. For example, create /home/metaprod/install/software

4. Within the main directory, create the "fasta" subdirectory. For example, create /home/metaprod/install/fasta

5. Download MetaProD into the main directory created in step 1 (not software) using the following command: `git clone https://github.com/jcanderan/MetaProD.git MetaProD` For example, MetaProD will now be in the /home/metaprod/install/MetaProD directory

6. Download SearchGUI, PeptideShaker, and Reporter into the software directory and extract them. 

7. Create a data folder in which all project MS files and output will be stored. For example, this might be /home/metaprod/data but can be any directory accessible by the user running MetaProD. 

8. Follow the Python, .NET, and SQL Instructions Below, as needed.

### Python Instructions

The Python tested is 3.8.10 but other Python3 versions should work.

To install the required packages, the following command should be run inside the MetaProD directory.

`pip3 install -r requirements.txt`

### .NET (5.0) Instructions

.NET (5.0) is required for MetaMorpheus (6.0 and higher may also work but have not been tested)

[Download Link](https://download.visualstudio.microsoft.com/download/pr/904da7d0-ff02-49db-bd6b-5ea615cbdfc5/966690e36643662dcc65e3ca2423041e/dotnet-sdk-5.0.408-linux-x64.tar.gz)

.NET was installed using the following commands as the user who will run MetaProD after downloading the file from the link above:

![image](https://user-images.githubusercontent.com/23535425/190453186-4ccabc0d-914a-4244-af0f-9edaf655a5e8.png)

### Configuring the Database

An SQL database must be created and MetaProD must have access to this database. It is recommended that a unique user/password is created for MetaProD.

Inside the MetaProD folder (downloaded from GitHub), edit the file metaprod/settings.py

This is where you will specify the database name, username, and password along with the IP you use to bind to the webserver.

The following settings must be changed:

`ALLOWED_HOSTS = ["10.0.0.10"]` change 10.0.0.10 to the IP of the system running the webserver.

`'NAME': 'database',` change database to the name of the database assigned to MetaProD.

`'USER': 'username',` change username to the user that has access to the database assigned above

`'PASSWORD': 'password',` change password to the password for the user above

`'HOST': 'localhost',` change localhost if the database server is not on the same server

`'PORT': '3306',` change 3306 if the database server is on a different port

### Running MetaProD

See the [Running](https://github.com/jcanderan/mpdoc/wiki/Running-MetaProD) documentation for information about how to run MetaProD once installed. 

## Notes about software

### SQL Notes
Many version of SQL are supported by Django and therefore by MetaProD but MySQL is supported by default. However, the software has been tested using SQLite3 and MySQL. It should be noted that SQLite3 will likely not work in HPC situations.

For information about how to change the database software used, please consult the [Django documentation](https://docs.djangoproject.com/en/4.1/ref/databases/).

### Java notes

SearchGUI/PeptideShaker/Reporter require at least Java 9 but any version of Java 9 or later should work. The software has been tested using openjdk 11.0.16.

JDK version 11 can be downloaded from [the Oracle website](https://www.oracle.com/java/technologies/javase/jdk11-archive-downloads.html).

### R notes

Version 4.2.0 of R has been tested but others should work.

PEMM is not available on CRAN but we have included it in our software package file as well as an independent download. It should be placed into the software folder as with SearchGUI/PeptideShaker/Reporter.

### SearchGUI/PeptideShaker/Reporter notes

These software packages are developed and maintain by another party and therefore occasionally may have their own bugs, issues, and new versions may cause MetaProD to not work. 

### MyriMatch note

MyriMatch (not selected by default) may give an error on Linux systems. The error will be similar to the following: `locale::facet::_S_create_c_locale name not valid`

To fix the error, run the following command: `export LC_ALL=C` or add to .bash_profile

