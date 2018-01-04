# [Chapter2] environment setting for OS development

```
In this chapter, We will set up the tools necessary for OS development.
First of all, this document developed the operating system in the following environment.
```

***

## 0. environment

* OS : ubuntu 16.04
* Kernel : 4.10.0-42-generic
* CC : gcc (Ubuntu 5.4.0-6ubuntu1~16.04.5) 5.4.0 20160609

***

## 1. install cross compiler
```
Since we are aiming to create an OS that supports both 32-bit and 64-bit, 
we need a cross-compiler that can compile both 32-bit and 64-bit. 

The package for this is gcc-multilib.
$ sudo apt-get install gcc-multilib
```

### package

* binutils bison flex libiconv libtool make patchutils libgmp-dev libmpfr-dev gcc-multilib

* more details to install libiconv in ubuntu

```
# wget http://ftp.gnu.org/pub/gnu/libiconv/libiconv-1.11.tar.gz
# tar -zxvf libiconv-*.tar.gz
# cd libiconv-*
# ./configure --prefix=/usr/local/libiconv
# make
# sudo make install
```
 
```
If you have successfully installed a cross-compiler, you can compile 32-bit binaries 
in a 64-bit environment with the -m32 option as shown below.
(If you are using a 32-bit architecture, you should build it yourself by enabling 
gcc's 64-bit option.
$ gcc -m32 -o test test.c

In addition, you can see the multilib option of gcc with the following command.
$ gcc -dumpspecs | grep -A1 multilib_options
(grep -A1 options? : Option to output one more line under matching pattern)

following is result of the command.
*multilib_options:
m32/m64/mx32
```

***
## 2. Install NASM Assembler
```
$ sudo apt-get install nasm
```

***
## 3. Install QT for development IDE
```
$ wget http://download.qt.io/official_releases/qt/5.7/5.7.0/qt-opensource-linux-x64-5.7.0.run
$ chmod +x qt-opensource-linux-x64-5.7.0.run
$ ./qt-opensource-linux-x64-5.7.0.run
```

***
## 4. Install QEMU
```
$ sudo apt-get install qemu
```

***
## 5. Install Sublimetext3
```
* to install
$ sudo add-apt-repository ppa:webupd8team/sublime-text-3
$ sudo apt-get update
$ sudo apt-get install sublime-text-installer

* to execute
$ subl
```
