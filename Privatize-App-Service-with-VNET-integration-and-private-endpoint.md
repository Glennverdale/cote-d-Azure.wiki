# Azure App Service privatization
> **Privatize**: to make private<br/> 
> Especially, to change from public to private control or ownership

This page will outline the services and features Azure offers for making an app service privately accessible only. The outline focusses on a templated approach using Azure resource manager (ARM) Templates for deploying a new (private) App Service or converting an existing (public) app service.

## 1. Why privatization?
Privatization is done to increase overall security of the solution the App Service is hosting. It decreases or removes network traffic bound to the app service from traversing the public Internet. This is especially desired when the app service is hosting an application that only needs to be accessed from a customer's private network only. 

While there are ways of securing the public endpoint of an app service by means of access restriction rules; if there is no need for public (inbound) access, you are better off to close down the public endpoint entirely.

## 2. Azure services and features involved
Azure has a several services and features to privatize app service network traffic. We will focus on teh VNET integration feature and private link services (using private endpoints).

### 2.1. Regional VNET integration
#### What is regional VNET integration?
> The App Service VNET integration feature enables your apps to access resources in or through a virtual network. **Virtual network integration doesn't enable your app to be accessed privately.** ...Regional virtual network integration supports connecting to a virtual network in the same region and doesn't require a gateway.<sup>[1]</sup>

As above quote states, implementing the VNET integration feature on your app service only enables your app to communicate with resources in or through a virtual network. _"Through a virtual network"_ basically means that the app service traffic coming into the virtual network can be forwarded to any other network as long as access control lists (ACL) and routing permits it. The Microsoft documentstion lists a great del of possible scenarios. 

When enabling VNET integration you can control network traffic coming from your app through Azure route tables and network security groups (NSG).
- NSG is used to control network access via outbound security rules
- Azure route tables are used to reroute traffic to any other network connected to the virtual network the app service is integrating with, connection could be done by means of virtual network peering, virtual network gateways or Network Virtual Appliances (NVA). 

NVAs (e.g. firewall appliances) can do both access control and routing, they are commonly placed in a hub virtual network. Azure route tables are then used to route traffic from spokes towards the NVA. 

**In short**; VNET integration allows traffic **from your app service** **to** reach resources in **your virtual network**, one way only (session can only be initiated by the app service). Below diagram indicates the traffic flow direction VNET integration supports. 

![image](https://user-images.githubusercontent.com/99643485/154282544-c32110ee-cd1b-40ce-9921-23a89bb8e95f.png)

#### What requirements does regional VNET integration have?
There are some requirements when implementing regional VNET integration;
- [x] App service and virtual network need to reside in the **same Azure region**.
- [x] A **dedicated integration subnet** is needed within the virtual network with **minimum CIDR of /27** 
    - You'll want larger ranges when doing multiple integrations on the same subnet).
- [x] The integration subnet is delegated to **Microsoft.Web/serverFarms**
    - No resources other than app service plans can make use of the subnet.
- [x] Subnet has route tables and access control (NSG/NVA) set so that it can succesfully reach resources within the virtual network.
    - In a default setup with one VNET, this would not be necesarry, but environents are often custom-build, consult your network engineer.

### 2.2. Private link service



 1. 🔗 <small> https://docs.microsoft.com/en-us/azure/app-service/overview-vnet-integration.</small>


