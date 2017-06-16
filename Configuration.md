# Configuration 

The [ICoapConfig](CoAP.NET/ICoapConfig.cs) interface provides the ability to change and define behaviors for a CoAP Endpoint.  


# File Format

The file uses the format of <field>=<value> where each occurs once per line.  

# Configuration Fields

## General Usage Fields

****DefaultPort****: The default port that is to be associated with the network address for the **coap** protocol.  The default value is 5683.

****DefaultSecurePort****: The default port that is to be associated with the network address for the **coaps** protocol.  The default value is 5684.

AckRandomFactor

AckTimeoutScale

MaxRetransmit

MaxMessageSize

DefaultBlockSize

BlockwiseStatusLifetime

**UseRandomIDStart**: Generate a random value for the ID of the message to be sent.  Messages are then numbered sequentially from that point.  The default value is _true_.  If set to false, then the IDs will start with 0.

**UseRandomTokenStart**: This value is no longer used.

**TokenLength**: The length of the token to be sent with a request.  The default value is 4.  The range of values is between 0 and 8.  A random token will be generated of the given length, if a unique token has not been generated after a given number of attempts, the generation token will be increased by one and generation will be attempted at that length.

Deduplicator

CropRotationPeriod

ExchangeLifetime

MarkAndSweepInterval

NotificationMaxAge

NotificationCheckIntervalTime

NotificationCheckIntervalCount

NotificationReregistrationBackoff

ChannelReceiveBufferSize

ChannelSendBufferSize

ChannelReceivePacketSize

OSCOAP_MaxMessageSize

OSCOAP_DefaultBlockSize

OSCOAP_BlockwiseStatusLifetime

OSCOAP_ReplayWindow'

## HTTP/CoAP Proxy Specific Fields

****HttpPort****: The HTTP port used for the server by the HTTP/CoAP proxy server.  The default value for this is 8080.

