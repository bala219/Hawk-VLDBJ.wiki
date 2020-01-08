# Errors and resolutions

-change the gpu drivers from Xcompute to NVIDIA drivers if doesn't change upon next boot up
configure it using the terminal using following commands:
 $ apt search nvidia-driver OR
 $ apt-cache search nvidia-driver
 
 install using this command:
 $ sudo apt install nvidia-driver-390
 
 verify if it is correctly installed after reboot-
 $ nvidia-smi

 - Install repository meta-data
   $ sudo dpkg -i cuda-repo-<distro>_<version>_<architecture>.deb

 - Installing the CUDA public GPG key When installing using the local repo:
   $ sudo apt-key add /var/cuda-repo-<version>/7fa2af80.pub
  
 - When installing using network repo on Ubuntu 18.04/18.10:
   $ sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/<distro>/<architecture>/7fa2af80.pub

 - When installing using network repo on Ubuntu 16.04:
   $ sudo apt-key adv --fetch-keys http://developer.download.nvidia.com/compute/cuda/repos/<distro>/<architecture>/7fa2af80.pub

 - Update the Apt repository cache
   $ sudo apt-get update
 
 - Install CUDA
   $ sudo apt-get install cuda

- BoostCompute Error and tr1 not found error
 resolution : 
 install boost library version 1.6.2
 $sudo apt-get install boost 1.6.2

- clang llvm errors:
  change clang version to 9.6.2
  $sudo apt-get install boost 9.6.2