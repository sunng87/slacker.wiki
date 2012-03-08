ACL module can be enabled via assigning IP-based rules during Slacker server startup.

### Define ACL rules
`defrules` can be used to assigning IP-based rules for ACL module.
Here is the detailed rules the way it works in:

*  All IP are denied by default
*  If all IPs specified as `deny` in the rule are contained by IPs specified as `allow`, these IPs in `deny` will still be unaccessable to Slacker Server.
*  If all IPs specified as `allow` in the rule are contained by IPs specified as `deny`, explicit assginment for `deny` will be ignored
*  If  IPs specified as `allow` in the rule equals IPs specified as `deny` , explicit assginment for `deny` will be ignored

And Here are some examples
``` clojure
(use 'slacker.acl)

;;Any IP within 192.168.1.* and 192.168.100.* is allowed except 192.168.1.10
(defrules myrules
  (deny ["192.168.1.10"])
  (allow ["192.168.1.*" "192.168.100.*"]))

;All IP is allowed 
(defrules lightrules
  (deny :all)
  (allow :all))

;Only 192.168.1.10 is allowed
(defrules darkrules
  (deny ["192.168.1.10"])
  (allow ["192.168.1.10"]))

;all IP are denied
(defrules emptyrules
  (deny ["192.168.1.10"]))
```

### Enable ACL
 
ACL module can be enabled during Slacker server startup.

``` clojure
(start-slacker-server (the-ns 'slacker.example.api) 2104
                      :acl myrules)
```
