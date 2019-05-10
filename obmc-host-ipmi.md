# Feature obmc-host-ipmi  
`virtual-obmc-host-ipmi-hw`

# `virtual-obmc-host-ipmi-hw`
Which component can hook in `virtual-obmc-host-ipmi-hw`  
* blueplate-kcs-vkcs  
  component DEPENDS `phosphor-ipmi-host`
* phosphor-ipmi-hw-example  
  component DEPENDS `phosphor-ipmi-host`  
* phosphor-ipmi-bt  
  component DEPENDS `phosphor-ipmi-host`
* phosphor-ipmi-kcs  
  component DEPENDS `phosphor-ipmi-host`

## phosphor-ipmi-host
include components
* packagegroup-obmc-ipmid-providers-libs  
  ```
  SUMMARY_${PN}-libs = "Extra providers for ipmid."
  RDEPENDS_${PN}-libs = "${VIRTUAL-RUNTIME_phosphor-ipmi-providers}"
  ```
  Which component can hook in `VIRTUAL-RUNTIME_phosphor-ipmi-providers`  
  * phosphor-ipmi-fru  
  
* obmc-targets  
* phosphor-dbus-interfaces  
* phosphor-logging
* phosphor-mapper  
* sdbusplus