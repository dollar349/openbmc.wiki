* compose_list
```
def compose_list(d, fmtvar, *listvars, **kw):
    import itertools
    fmt = d.getVar(fmtvar, True)
    lists = [listvar_to_list(d, x) for x in listvars]
    lst = [fmt.format(*x) for x in itertools.product(*lists)]
    return (kw.get('sep') or ' ').join(lst)
```
`SYSTEMD_SERVICE_${PN} += "${@compose_list(d, "obmc-power-{0}@.target", "start-pre start on stop-pre stop off reset-on")}"`
SYSTEMD_SERVICE_${PN}  will include   
`obmc-power-start-pre@.target`  
`obmc-power-start@.target`  
`obmc-power-on@.target`  
`obmc-power-stop-pre@.target`  
`obmc-power-stop@.target`  
`obmc-power-off@.target`  
`obmc-power-reset-on@.target`  
