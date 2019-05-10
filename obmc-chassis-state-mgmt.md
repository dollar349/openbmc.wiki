# Feature obmc-chassis-state-mgmt
Install **packagegroup-obmc-apps-chassis-state-mgmt**  
packagegroup-obmc-apps-chassis-state-mgmt
```
SUMMARY_${PN}-chassis-state-mgmt = "Chassis state management"
RDEPENDS_${PN}-chassis-state-mgmt = " \
        ${VIRTUAL-RUNTIME_obmc-chassis-state-manager} \
        "
```

## `VIRTUAL-RUNTIME_obmc-chassis-state-manager`
Which component can hook in `VIRTUAL-RUNTIME_obmc-chassis-state-manager`  
* phosphor-state-manager-chassis  
  Ref file : `openbmc/meta-phosphor/conf/distro/include/phosphor-defaults.inc`  
  This package is provide from `phosphor-state-manager.bb`