## July

### Monday July 20th, 2015

**Progress:**

1. Load VTK file and convert it from Array to Bit to Char.
2. Created wiki pages.


**Problem:**

1. A part of information contained in the file doesn't appaer. For example when I execute readfile.js with polyEx.vtk , on the console we can't see the data of the beginning ( Cube example,ASCII, 
DATASET POLYDATA...)

2. I would like to separate the information contained in a .vtk file in 5 arrays for example:
array 1 : Header
array 2 : Title
array 3 : Data type
array 4 : geometry/topology
array 5 : dataset attributes

In order to facilitate the reading of information. I don't know if it's interesting or not and how to make this. Maybe with the split() function but I don't know how I can use this function. ( I searched on internet but nothing was interesting )


### Tuesday July 21st, 2015


**Progress:**

1. Download a new version of Virtual Box.
2. Download Ubuntu.
3. Configure Ubuntu in order to work with this system.
4. Download Git, Nodejs ...

**Problems:**

1. The version of Virtual box installed on my computer was too old.

2. A problem with the virtualisation on my PC ( message on my computer : "this kernel requires an x86-64cpu"). In order to solve the problem I modified the configuration in the BIOS.

## Wednesday July 22st, 2015	

**Progress:**

1. recover the files on Github.
2. testing files.
3. ready to work with Ubuntu.

**Problems:**

1. The set of the data dosen't appear on the console. For example with the file polyEx.vtk there isn't : 

# vtk DataFile Version 1.0
Cube example
ASCII

It was a problem with the profile of the terminal. It was necessary to check "unlimited".