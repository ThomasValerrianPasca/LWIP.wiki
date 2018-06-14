# Instructions to build and run LWIP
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

>./tools/init_nas_nos1 eNB
6. Changes that have to be made at the eNB configuration file (which can be found at LWIP/targets/PROJRECT/GENERIC/CONF/enb.band7.tm1.usrpb210.LWIP.conf

```  ENB_INTERFACE_NAME_FOR_XW = "eth0"   (The interface which you wish to connect to Wi-Fi AP) ```

```  UE_MAC_ADDRESS_FOR_XW = "ee:dd:ff:aa:bb:cc"   (Set the Wi-Fi MAC address of the UE) ```

This communication happens through ethernet socket

7. Run LWIP eNB from LWIP/cmake_targets/lte_nos1_build_oai/build
> sudo ./lte-softmodem-nos1 -O ../../../targets/PROJRECT/GENERIC/CONF/enb.band7.tm1.usrpb210.LWIP.conf

## To build and run LWIP UE withoutS1 (RF USRP-b200/210)

1. Clone the git repository
> git clone https://github.com/ThomasValerrianPasca/LWIP.git

>git checkout LWIP_UE

2. Update the environment variables
> source oaienv 

> cd cmake_targets
3. Clean the previous build files
> ./build_oai -c -C
4. Install missing dependencies
>./build_oai -I  (one time installation)
5. Build LWIP eNB
>./build_oai --UE --noS1 -w USRP 

>./tools/init_nas_nos1 UE

6. Execute the UE binary file created
> sudo ./lte-softmodem-nos1 -C2660000000 -U --ue-scan-carrier --ue-txgain 95 --ue-rxgain 110 -r25

***

## To build and run LWIP eNB with S1 (RF USRP-b200/210)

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
>./build_oai --eNB -w USRP 

6. Changes that have to be made at the eNB configuration file (which can be found at LWIP/targets/PROJRECT/GENERIC/CONF/enb.band7.tm1.usrpb210.LWIP.conf

```  ENB_INTERFACE_NAME_FOR_XW = "eth0"   (The interface which you wish to connect to Wi-Fi AP) ```
```  UE_MAC_ADDRESS_FOR_XW = "ee:dd:ff:aa:bb:cc"   (Set the Wi-Fi MAC address of the UE) ```
```  ENB_INTERFACE_NAME_FOR_S1_MME            = "eth0" (The interface which you wish to connect to MME) ```  
```  ENB_IPV4_ADDRESS_FOR_S1_MME              = "192.168.130.172/24" (Interface IP Address)```  
```  ENB_INTERFACE_NAME_FOR_S1U               = "eth0" (The interface which you wish to connect to SGW)```  
```  ENB_IPV4_ADDRESS_FOR_S1U                 = "192.168.130.172/24" (Interface IP Address)```  

This communication happens through ethernet socket

7. Run LWIP eNB from LWIP/cmake_targets/lte_nos1_build_oai/build
> sudo ./lte-softmodem-nos1 -O ../../../targets/PROJRECT/GENERIC/CONF/enb.band7.tm1.usrpb210.LWIP.conf

## To build and run LWIP UE with S1 (RF USRP-b200/210)

1. Clone the git repository
> git clone https://github.com/ThomasValerrianPasca/LWIP.git

>git checkout LWIP_UE

2. Update the environment variables
> source oaienv 

> cd cmake_targets
3. Clean the previous build files
> ./build_oai -c -C
4. Install missing dependencies
>./build_oai -I  (one time installation)
5. Build LWIP eNB
>./build_oai --UE -w USRP 

>./tools/init_nas_s1 UE

6. Execute the UE binary file created
> sudo ./lte-softmodem-nos1 -C2660000000 -U --ue-scan-carrier --ue-txgain 95 --ue-rxgain 110 -r25