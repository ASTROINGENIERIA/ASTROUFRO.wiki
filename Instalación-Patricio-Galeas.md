# Instalación del Sistema Operativo
* Se instaló una máquina virtual con CentOS 6.8 de 32bits (CentOS-6.8-i386-LiveCD.iso)

# Detalle del Proceso de Instalación de Paquetes

## Actualización de `yum`
`yum update`

## Incluir Repositorio Epel
`yum install epel-release`

## Instalar todos los paquetes con un solo comando

`yum -y install ksh  blas-devel expat-devel gcc-c++ byacc patch cvs subversion git libX11-devel ncurses-devel gdbm-devel zlib-devel sqlite-devel openssl-devel db4-devel openldap-devel freetype-devel libpng-devel libxml2-devel libxslt-devel gsl-devel flex xemacs doxygen autoconf213.noarch python-virtualenv`



## ksh
* No instalado.
* Se instaló: ksh.i686 0:20120801-33.el6

## blas-devel
* No instalado.
* Se instaló: blas-devel.i686 0:3.2.1-4.el6
* Dependencias :
 * blas.i686 0:3.2.1-4.el6              cloog-ppl.i686 0:0.15.7-1.2.el6          
 * cpp.i686 0:4.4.7-17.el6              gcc.i686 0:4.4.7-17.el6                  
 * gcc-gfortran.i686 0:4.4.7-17.el6     glibc-devel.i686 0:2.12-1.192.el6        
 * glibc-headers.i686 0:2.12-1.192.el6  kernel-headers.i686 0:2.6.32-642.4.2.el6 
 * libgfortran.i686 0:4.4.7-17.el6      libgomp.i686 0:4.4.7-17.el6              
 * mpfr.i686 0:2.4.1-6.el6              ppl.i686 0:0.10.2-11.el6  

## expat-devel
* No instalado
* Se instaló : expat-devel.i686 0:2.0.1-11.el6_2 

## jdk-1.7.0 
* No instalado
* Descargado desde oracle
* Se instaló : ????????

## gcc
* Presente: gcc.i686 4.4.7-17.el6

## gcc-g++
* No instalado
* Se instaló : gcc-c++.i686 0:4.4.7-17.el6  
* Dependencias : 
 * libstdc++-devel.i686 0:4.4.7-17.el6 

## make
* Presente : make.i686 1:3.81-23.el6 

## byacc
* No instalado
* Se instaló: byacc.i686 0:1.9.20070509-7.el6 

## gcc-fortran
* Presente : gcc-gfortran.i686  4.4.7-17.el6  

## patch
* No instalado
* Se instaló : patch.i686 0:2.6-6.el6  

## vim
* Presente : vim-common.i686 2:7.4.629-5.el6

## cvs
* No instalado
* Se instaló: cvs.i686 0:1.11.23-16.el6

## subversion
* No instalado
* Se instaló : subversion.i686 0:1.6.11-15.el6_7
* Dependencias : 
 * apr.i686 0:1.3.9-5.el6_2
 * apr-util.i686 0:1.3.9-3.el6_0.1
 * neon.i686 0:0.29.3-3.el6_4
 * pakchois.i686 0:0.4-3.2.el6
 * perl-URI.noarch 0:1.40-2.el6

## openssh
* Presente : openssh.i686 5.3p1-118.1.el6_8

## git
* No instalado
* Se instaló : git.i686 0:1.7.1-4.el6_7.1                                                    
* Dependencias : 
 * perl-Error.noarch 1:0.17015-4.el6
 * perl-Git.noarch 0:1.7.1-4.el6_7.1 

## libX11-devel
* No instalado
* Se instaló : libX11-devel.i686 0:1.6.3-2.el6
* Dependencias : 
 * libXau-devel.i686 0:1.0.6-4.el6
 * libxcb-devel.i686 0:1.11-2.el6
 * xorg-x11-proto-devel.noarch 0:7.7-13.el6 

## libncurses-devel
* No instalado
* Se instaló : ncurses-devel.i686 0:5.7-4.20090207.el6 

## libncursesw-devel
* Segun **pkgs.org** este paquete estaría incluido en `libncurses-devel`

## readline
* Presente: readline.i686  6.0-4.el6

## libgdbm-devel
* No instalado.
* Se instaló : gdbm-devel.i686 0:1.8.0-39.el6 

## libbz2-devel
* No instalado
* Se instaló : bzip2-devel.i686 0:1.0.5-7.el6_0

## zlib-devel 
* No instalado
* Se instaló : zlib-devel.i686 0:1.2.3-29.el6  

## libsqllite3-devel
* No instalado
* Se instaló : sqlite-devel.i686 0:3.6.20-1.el6_7.2  

## openssl-devel
* No instalado
* Se instaló : openssl-devel.i686 0:1.0.1e-48.el6_8.1
* Dependencias : 
 * keyutils-libs-devel.i686 0:1.4-5.el6    
 * krb5-devel.i686 0:1.10.3-57.el6      
 * libcom_err-devel.i686 0:1.41.12-22.el6  
 * libselinux-devel.i686 0:2.0.94-7.el6 
 * libsepol-devel.i686 0:2.0.41-4.el6 

## gdbm
* Presente : gdbm.i686 1.8.0-39.el6

## libdb4.5-devel
* No instalado
* Se instaló : db4-devel.i686 0:4.7.25-20.el6_7                                              
* Dependencias : 
 * db4-cxx.i686 0:4.7.25-20.el6_7 

## openldap-devel
* No instalado
* Se instaló : openldap-devel.i686 0:2.4.40-12.el6
* Dependencias : 
 * cyrus-sasl-devel.i686 0:2.1.23-15.el6_6.2 

## libfreetype-devel
* No instalado
* Se instaló : freetype-devel.i686 0:2.3.11-17.el6

## libpng12-devel
* No instalado
* Se instaló : libpng-devel.i686 2:1.2.49-2.el6_7   

## libxml2-devel
* No instalado
* Se instaló : libxml2-devel.i686 0:2.7.6-21.el6_8.1 

## libxslt-devel
* No instalado
* Se instaló : libxslt-devel.i686 0:1.1.26-2.el6_3.1  
* Dependencias : 
 * libgcrypt-devel.i686 0:1.4.5-11.el6_4   
 * libgpg-error-devel.i686 0:1.7-4.el6 

## sunrpc
* Este paquete no pudo ser encontrado y segun ALMA puede descartarse.

## gsl-devel
* No instalado
* Se instaló : gsl-devel.i686 0:1.13-1.el6                                                   
* Dependencias : 
 * autoconf.noarch 0:2.63-5.1.el6         
 * automake.noarch 0:1.11.1-4.el6        
 * gsl.i686 0:1.13-1.el6  

## flex
* No instalado
* Se instaló : flex.i686 0:2.5.35-9.el6 

## xemacs
* No instalado
* Para instalar se necesita el repositorio **epel** : ´yum install epel-release´
* Se instaló : xemacs.i686 0:21.5.31-5.el6
* Dependencias : 
 * Canna-libs.i686 0:3.7p3-28.el6                                                
 * compface.i686 0:1.5.2-11.el6                                                  
 * giflib.i686 0:4.1.6-3.1.el6                                                   
 * libXpm.i686 0:3.5.10-2.el6                                                    
 * neXtaw.i686 0:0.15.1-14.el6                                                   
 * xemacs-common.i686 0:21.5.31-5.el6                                            
 * xemacs-filesystem.i686 0:21.5.31-5.el6                                        
 * xemacs-packages-base.noarch 0:20100727-1.el6                                  
 * xorg-x11-fonts-ISO8859-1-75dpi.noarch 0:7.2-11.el6 

## xemacs-sumo
* No instalado
* No se encuentra disponible para la versión de CentOS 6. Estaba sólo para CentOS 5.

## doxygen
* No instalado
* Se instaló : doxygen.i686 1:1.6.1-6.el6 

## autoconf
* Presente : autoconf.noarch 2.63-5.1.el6  

## autoconf2.1
* No Instalado
* Se instaló : autoconf213.noarch 0:2.13-20.1.el6 

## mintty
* No instalado
* Segun ALMA, no es necesario

## bc
* Presente : bc.i686  1.06.95-1.el6

## util-linux
* Presente : util-linux-ng-2.17.2-12.24.el6.i686

## unzip
* Presente : unzip.i686  6.0-4.el6

## time
* Presente : time.i686  1.7-38.el6 

## python-virtualenv
* No instalado
* Se instaló : python-virtualenv
* OBS : Se instaló este paquete en forma extra, dado que el `./buildPython` lo requería.

# Obtención Código ACS desde Git
    ~ $  git clone git@github.com:ACS-Community/ACS.git
                          o usando
    ~ $  git clone https://github.com/ACS-Community/ACS