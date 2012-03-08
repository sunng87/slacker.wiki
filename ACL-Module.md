ACL module can be enabled via assigning IP-based rules during Slacker server startup.

### Define ACL rules
`defrules` can be used to assigning IP-based rules for ACL module.
Here is the detailed rules the way it works in:

*  All IP are denied by default
*  If Allow IP-set contains Deny IP-set or the join set of Allow and Deny is not nil ,then the allowed IP-set could be Allow - Deny
*  If Allow IP-set equals or is contained by Deny IP-set, then allowed-IP is exact Allow IP-set you specifics.

And Here is some example
``` clojure
(defrules myrules
      (deny ["192.168.1.10"])
      (allow ["192.168.1.*" "192.168.100.*"]))
;Which means any IP within 192.168.1.* and 192.168.100.* is allowed except 192.168.1.10
 (defrules lightrules
      (deny :all)
      (allow :all))
;All IP is allowed 
(defrules darkrules
      (deny ["192.168.1.10"])
      (allow ["192.168.1.10"]))
;Only 192.168.1.10 is allowed
(defrules emptyrules
      (deny ["192.168.1.10"]))
;all IP are denied
```

### Enable ACL 
ACL module can be enabled during Slacker server startup.
``` clojure
(start-slacker-server (the-ns 'slacker.example.api) 2104
                        :acl myrules)
```