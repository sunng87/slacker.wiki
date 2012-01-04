# Version History

## 0.4.0

Released on 2012.1.4

* some breaking changes
  * rename maven groupId to `slacker`
  * rename defremote to defn-remote
  * rename :async option of defremote to :async?
  * `SlackerException` replaced by slingshot exception handling
* new serialization type `:clj`
* new http interface
* new built-in interceptors:
  * execution time stats
  * args logger
  * slow watch dog
* server inspect
* utility functions/macros `defn-remote-all`, `defn-remote-batch` and `meta-remote`

## 0.3.0 

Released on 2011.12.17

* server side interceptor framework
* built-in interceptor: function call stats
* async function with callback also returns a deref-able value 
* carbonite performance improved
* protocol upgrade (ping/pong packet)

## 0.2.1

Released on 2011.12.14

* Fix issue with async function 

## 0.2.0

Released on 2011.12.09

* client connection pool
* improve aleph client code
* json serialization 

## 0.1.0

Released on 2011.12.01 

Initial release.