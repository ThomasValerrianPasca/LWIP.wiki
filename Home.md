# Welcome to the LWIP wiki!

***
## For building LWIP with noS1 (RF USRP-b200/210)

1. Clone the git repository
> git clone https://github.com/ThomasValerrianPasca/LWIP.git

> cd LWIP 
2. Update the environment variables
> source oaienv 

> cd cmake_targets
3. Clean the previous build files
> ./build_oai -c -C
4. Install missing dependencies
>./build_oai -I  (one time installation)
5. Build LWIP eNB
>./build_oai --eNB --noS1 -w USRP 
6. Changes that have to be made at the configuration file