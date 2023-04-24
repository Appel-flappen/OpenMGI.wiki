# Files

Download the files you need here, software, update manual and drivers.

[[Downloads]]

# Instructions

1. Backup old MGI installation probably in C:\MGISP-960 (copy on to drive)
2. Reinstall Windows if you wish
3. the new MGI software was installed
4. follow the update guide pdf from MGI, replace configs.
    1. Check the new `pos.json`, you will likely need to replace it with the old one. (if they are different, use the old one.)
5. Install all drivers from the driver folder.
    1. MOXA
    2. ODTC
    3. CAN
        1. The pcie91101 CAN driver can be installed by going to device manager, finding the CAN device, clicking update drivers and then navigate to the CAN driver software folder.
6. Restart
7. Check in device manager how many COM ports you have. It will probably be 1-4.
8. You need to find the `tempCtrl.json` in `Engineer/Config`
    1. change the `TempA` port to `“com3”`
    2. If that does not work, keep changing the com ports to the different ones visible in your device manager.
    3. each time, save the change to the file and then launch the software to try and initialize.
    4. when it initializes successfully, then the correct COM port has been found
    5. Go to the temp control and test the hot plate to make sure it works.
9. _Fin_