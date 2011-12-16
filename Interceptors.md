Under construction.


Attributes of the request object available to interceptors are :

* before
  * `:content-type` content type of the request
  * `:fname` function name of the call, as string
  * `:func` function of the call
  * `:args` a vector of arguements
  * `:client` client connection information
* after
  * `:result` the data returned by the function call
  * `:code` result code. `:success`, `:exception` or `:not-found`

You are free to add your own properties to request by assoc new key-value pairs to it.
