# MOKManager

## What is a MOK ?

A MOK (Machine Owner Key) is a key which can be used for signing UEFI boot loaders to get them ready for Secure Boot.       

## Import a MOK

* An error occurs if Secure Boot is enabled and your boot loader has an unknown signature.

![](https://github.com/q4osteam/q4os-install-media/wiki/images/MOK-Error.png)

Confirm `OK` with `Enter` key.

* Perform MOK Management  
 
![](https://github.com/q4osteam/q4os-install-media/wiki/images/MOK-Shim-UEFI.png)

Press any key.
 
![](https://github.com/q4osteam/q4os-install-media/wiki/images/MOK-Perform-Enroll.png)

* Select MOK

![](https://github.com/q4osteam/q4os-install-media/wiki/images/Mok-Select-Partition.png)
![](https://github.com/q4osteam/q4os-install-media/wiki/images/MOK-Select-EFI.png)
![](https://github.com/q4osteam/q4os-install-media/wiki/images/MOK-Select-ubuntu.png)
![](https://github.com/q4osteam/q4os-install-media/wiki/images/MOK-Select-wubildr.png)
![](https://github.com/q4osteam/q4os-install-media/wiki/images/MOK-Select-cer.png)

Note: Select `../` to go back to previous screen if needed.

* Enroll MOK

![](https://github.com/q4osteam/q4os-install-media/wiki/images/MOK-Enroll-Continue.png)
![](https://github.com/q4osteam/q4os-install-media/wiki/images/MOK-Enroll-Yes.png)

* Continue boot

![](https://github.com/q4osteam/q4os-install-media/wiki/images/MOK-Perform-Continue.png)
