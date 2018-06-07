# Welcome to the LWIP wiki!

***
## To build and run LWIP eNB withoutS1 (RF USRP-b200/210)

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
6. Changes that have to be made at the eNB configuration file (which can be found at LWIP/targets/PROJRECT/GENERIC/CONF/enb.band7.tm1.usrpb210.LWIP.conf

```  ENB_INTERFACE_NAME_FOR_XW = "eth0"   (The interface which you wish to connect to Wi-Fi AP) ```

```  UE_MAC_ADDRESS_FOR_XW = "ee:dd:ff:aa:bb:cc"   (Set the Wi-Fi MAC address of the UE) ```

This communication happens through ethernet socket

7. Run LWIP eNB from LWIP/cmake_targets/lte_nos1_build_oai/build
> ./lte-softmodem-nos1 -O ../../../targets/PROJRECT/GENERIC/CONF/enb.band7.tm1.usrpb210.LWIP.conf

## To build and run LWIP UE withoutS1 (RF USRP-b200/210)

1. Clone the git repository
> git clone https://github.com/ThomasValerrianPasca/LWIP.git

>git checkout 17b9a9e917ce2a3a8c7004c7b9a221c350ddfe17