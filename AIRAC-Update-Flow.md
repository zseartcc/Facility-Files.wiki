### If...
- New NASR2SCT data made
- ISR commands updated as needed
- VideoMap updates in `EDIT vSTARS VideoMaps`
- GeoMap updates in `EDIT vERAM GeoMaps/SPLIT MAPS`
- sct2 diagram updates in `EDIT SCT`
### Then...
- Crosscheck with others (as needed)
- Update AIRAC cycle in `EDIT ALIAS/100_Everything_Else.txt`
- Update AIRAC cycle in `EDIT SCT/01_COLORS/100_Header.txt`
- ZSE_FE_ASSISTANT.bat
  - Run option B - "Take the NASR2SCT data and transfer to EDIT files"
  - ~~Run option C - Combine split GeoMaps and VideoMaps~~ (*note: broken*)
- Move the `ZSE GeoMaps.xml` file into `vERAM/GeoMaps`
- Replace .IDCXA with Canadian Express
  - ```
    .idCXA .MSG FAA_ISR *** 3LD: CXA ___ TELEPHONY: CANADIAN EXPRESS
    .idCANADIANEXPRESS .MSG FAA_ISR *** 3LD: CXA ___ TELEPHONY: CANADIAN EXPRESS
    ```
- ZSE_FE_ASSISTANT.bat
  - Run option D - Combine and transfer all EDIT SCT files to Pre-Release sct2
  - Run option E - Combine and transfew all EDIT ALIAS files to Pre-Release alias file
- update_aliases.py(z)
  - Select pre-release vSTARS and vERAM facilities
  - Select pre-release ALIAS file
- Run BUILD_vATIS.py
- Export each vSTARS and vERAM facility if changes made
- ZSE_FE_ASSISTANT.bat
  - Run option F - TRANSFER PRE-RELEASE FILES TO ZSE PUBLIC FOLDER
- Update changelog and command reference as needed