Welcome to the peat-dos-tem wiki!

The following are years-old instructions (circa 2017) pulled from the Run_in_virtual_machine.pdf file and updated slightly (but not thoroughly tested)

### Setup
NetCDF, G++ and so on...
1. Install VirtualBox ([VB Downloads](https://www.virtualbox.org/wiki/Downloads)) -> Gives VirtualBox application
2. Install Vagrant ([link](https://www.vagrantup.com/downloads.html)) -> gives vagrant command in terminal
3. Create new folder and copy your C++ project there
4. Go to this folder and run: `vagrant init ubuntu/trusty64` (should create the Vagrantfile)
5. `vagrant up` (should download the box from ubuntu cloud and soon after start up the machine -> may take soooome time)
6. `vagrant ssh` (you should now be in the vagrant machine, so here you can do whatever you like)
7. `cd /vagrant/` - shared folder. In here all the C++ files should be listed.

### General installs
1. `sudo apt-get update`
2. `sudo apt-get install doxygen` (for documentation)
3. `sudo apt-get install graphviz` (for using dot in command line -> for drawing graphs needed by doxygen)
4. `sudo apt-get install g++`
5. `sudo apt-get install netcdf-bin` (gives nc-config - libs command, don't know if needed)
6. `sudo apt-get install libnetcdf-dev`

### Workflow
1. `ld -lnetcdf --verbose` (to check if the netcdf lib exists in the system)
2. `ld -lnetcdf_c++ --verbose` (to check if the netcdf_c++ lib exists in the system)
3. `doxygen Doxyfile` (by default creates documentation in the html subdirectory in /docs) (there is no Doxyfile...)
4. `make clean`
5. `make` - by default will produce the peatdostem executable
6. `./peatdostem` and the computation begins...