Oreka (orkaudio) can be deployed in various topologies 

## Passive Mirroring

### Private/Enterprise Data Center 

A very easy way to setup up your own data-center would be to use the spanning port to mirror all the VoIP traffic to the recording server on which orkaudio is running.

![image](https://user-images.githubusercontent.com/709368/113435659-ece0d300-9400-11eb-9ad8-a56d3d8cb148.png)

Some more examples are presented in this [ white paper doc](http://files.orecx.com/docs/oreka-port-mirror-span.pdf). 


### Cloud Hosting (AWS)/ VXLAN Mirroring 

AWS supports [VXLAN Mirroing](https://docs.aws.amazon.com/vpc/latest/mirroring/what-is-traffic-mirroring.html) which is supported by orkaudio. 

![image](https://user-images.githubusercontent.com/709368/157605279-b094892c-7960-4ad6-bd76-366d49a48792.png)

Install the orkaudio on the `traffic mirror target ec2` instance, and orkaudio will capture all the voip calls from the `traffic mirror sources`

### Cloud Hosting (Others) 

If your cloud provider supports VXLAN mirroring you can refer to the previous section, otherwise the quickest way to setup would be to co-install orkaudio on your pbx or sbc machine and let it capture all the traffic that is passing though the `eth0` instance. This way orkaudio will be able to capture all the voip calls that are going though your pbx/sbc. 

## SIPREC (Passive)

oreka opensource version supports semi-passive SIPREC i.e it can consume the SIP REC messages but wouldn't respond back to those messages.  If you can configure your appliance/pbx/gateway to transmit the message/media without waiting for a response then orkaudio would capture those calls.
