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



## Wednesday August 12st && Thursday August 13st, 2015	

**Progress:**

1. reading documents about ORM and Django.
2. created a model with Django.
3. making queries.
4. running the server and created a Django web page.

I am following a tutorial (https://docs.djangoproject.com/en/1.8/intro/tutorial01/)



**Problems:**

1. with the server, I've tried to load the web page but it was impossible. the port is still used by an other activity. After that I've tried with an other port.

2. I've started to work on the web page but when I have tried to go to the admin's page, it did not work.
I have decided to start a new project on Django because I think that I have made some mistakes.

## Friday August 14st, 2015	

**Progress:**

1. Creating an admin user.
2. Started the development server.
3. Testing the Django admin index page.
4. Explore and customize the admin form.
5. Added related objects.

It's the steps of the tutorial.


**Problems:**

1. When I try to customize the admin look I need to copy a file and to paste this file in a new repository.
I think I have to do  :

file : base_site.html
repositories : from neuro/users/yann.mallegol/.local/lib/python2.7/site-packages/django/template/admin  to
neuro/users/yann.mallegol/.local/lib/python2.7/site-packages/django/contrib/admin/templates/admin

It's a little bit tricky and i do not arrive.
