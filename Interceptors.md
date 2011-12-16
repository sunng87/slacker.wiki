# Interceptors

On slacker server, you can configure interceptors to add custom, additional functions.  Each interceptor receives a request map contains information about the function call. You can read / update / add data to this map and pass it to next interceptor (or server handler). 

## Predefined interceptor

Slacker ships some predefined interceptors which is common used.

* `slacker.interceptors.stats/function-call-stats` is a statistic on how many times each function called via slacker server. The data is exposed via JMX, which you can view with tools like jconsole.

(To be added)

## Request data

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
