# Configuration 

The [ICoapConfig](CoAP.NET/ICoapConfig.cs) interface provides the ability to change and define behaviors for a CoAP Endpoint.  


# File Format

The file uses the format of <field>=<value> where each occurs once per line.  

# Configuration Fields

****DefaultPort ****: The default port that is to be associated with the network address for the **coap** protocol.  The default value is 5683.

****DefaultSecurePort****: The default port that is to be associated with the network address for the **coaps** protocol.  The default value is 5684.

****HttpPort ****:

AckRandomFactor

AckTimeoutScale

MaxRetransmit

MaxMessageSize

DefaultBlockSize

BlockwiseStatusLifetime

UseRandomIDStart

UseRandomTokenStart

TokenLength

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



