# Azure App Service privatization
> **Privatize**: to make private<br/> 
> Especially, to change from public to private control or ownership

This page will outline the services and features Azure offers for making an App Service privately accessible only. The outline focusses on a templated approach using Azure Resource Manager (ARM) Templates for deploying a new (private) App Service or converting an existing (public) App Service.

## 1. Why privatization?
Privatization is done to increase overall security of the solution the App Service is hosting. It decreases or removes network traffic bound to the App Service from traversing the Public Internet. This is especially desired when the App Service is hosting an application that only needs to be accessed from a customer's private network only. 

While there are ways of securing the public endpoint of an App Service by means of access restriction rules; if there is no need for public (inbound) access, you are better off to close down the public endpoint entirely.

## 2. Azure services and features involved
Azure has a several services and features to privatize App Service network traffic. We will focus on teh VNET integration feature and private link services (using private endpoints).

### 2.1. VNET Integration
> The App Service VNET integration feature enables your apps to access resources in or through a virtual network. **Virtual network integration doesn't enable your apps to be accessed privately.** <sup>[1](#f1)</sup>

d



d



d












d







d



d





d





d

 1. 🔗 <small id="f1"> https://docs.microsoft.com/en-us/azure/app-service/overview-vnet-integration.</small>


