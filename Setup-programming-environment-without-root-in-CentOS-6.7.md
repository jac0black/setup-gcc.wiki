#STEP 1: Create necessory folders

Create a folder which holds all the specified tools, libraries, headers, documents, etc.

    $ mkdir $HOME/tools

Create a folder to hold all the downloads.

    $ mkdir $HOME/Downloads

#STEP 2: Download and compile the necessary libraries for gcc

Building GCC requires GMP 4.2+, MPFR 2.4.0+ and MPC 0.8.0+.

##Step 2.1: Download and compile GMP 4.2

##Step 2.1: Download and compile MPFR 2.4.0

##Step 2.1: Download and compile MPC 0.8.0

#STEP 3: Compile gcc-4.9.3
## download the gcc-4.9.3 source code from https://gcc.gnu.org/
    cd $HOME/Downloads

wget http://www.netgull.com/gcc/releases/gcc-4.9.3/gcc-4.9.3.tar.bz2

configure: error: Building GCC requires GMP 4.2+, MPFR 2.4.0+ and MPC 0.8.0+.
Try the --with-gmp, --with-mpfr and/or --with-mpc options to specify
their locations. Source code for these libraries can be found at
their respective hosting sites as well as at
ftp://gcc.gnu.org/pub/gcc/infrastructure/. See also
http://gcc.gnu.org/install/prerequisites.html for additional info.