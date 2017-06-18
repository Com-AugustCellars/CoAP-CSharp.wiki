### CoapClient class

The CoapClient class provides for a simple to use object which can be used by client applications.  While one can do a great number of things using this class, there are some cases where one would need to create a request using the base request class in order to get some combinations of options set.

# Properties:

**Uri**: The URI to connect to

**EndPoint**: The endpoint to use.  If no endpoint has been given, then the default UDP endpoint will be used.

**Timeout**: How long to wait before returning for synchronous API functions.  The default value is infinity.  If there is any possibility that a response might not be returned, it is highly recommended that this value be changed.

**Blockwise**:  Allows for doing early blockwise size requests.  If the value is 0 then no block option is sent in a request.  Otherwise the given value will be used when computing the blockwise option to be sent.

**Respond**

**Error**

# Functions


# Message Functions

Delete - Perform a delete operation on the URI.

DeleteAsync - Perform a delete operation.

Discover - Perform a get using the well known URI for CoAP and the host fields of the set URI.

Get - Preform a get on the URI.  It takes an optional parameter for the Accept option which controls the content format expected in the response.

GetAsync - Perform a get on the URI.  It takes an optional parameter for the Accept option which controls the content format expected in the response.

Observe - 

Post - Perform a post on the URI.  It takes an optional parameter for the Accept option which controls the content format expected in the response.

PostAsync - Perform a post on the URI.  It takes an optional parameter for the Accept option which controls the content format expected in the response.

Put - Perform a put on the URI.  It has an optional parameter for the Accept option.

PutIfMatch -

PutIfNonMatch -

PutAsync - Perform a put on the URI.

Send - Send a user prepared request message.

SendAsync - Send a user prepared request message.

Validate - Determine if the etags from a previous response are still valid.



