# Feature obmc-bmc-state-mgmt 
Install **packagegroup-obmc-apps-bmc-state-mgmt**  
packagegroup-obmc-apps-bmc-state-mgmt  
```
SUMMARY_${PN}-bmc-state-mgmt = "BMC state management"
RDEPENDS_${PN}-bmc-state-mgmt = " \
        ${VIRTUAL-RUNTIME_obmc-bmc-state-manager} \
        "
```
## `VIRTUAL-RUNTIME_obmc-bmc-state-manager`
Which component can hook in `VIRTUAL-RUNTIME_obmc-bmc-state-manager`
* phosphor-state-manager-bmc  
  Ref file : `openbmc/meta-phosphor/conf/distro/include/phosphor-defaults.inc`  
  This package is provide from `phosphor-state-manager.bb`
