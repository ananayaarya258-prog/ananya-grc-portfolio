# What is PCI DSS?
 
**PCI DSS** stands for **Payment Card Industry Data Security Standard**. It is a global security standard followed by all organizations that store, process, or transmit cardholder data, to protect personal card data from cybercriminals.
 
## The Scenario

![ZenPay Networks current network architecture](01-pci-dss-network-segmentation/image1/network-architecture.png)

- **Company:** ZenPay Networks, an e-commerce platform provider
- **Annual Card Transactions:** ~2.4 million
- **Current State:** Pursuing PCI DSS v4.0 compliance
 
The company processes credit card payments through its web application and has implemented what it believes is network segmentation. Your role is to assess whether this segmentation genuinely reduces PCI scope or creates a false sense of security.
 
## Current Network Architecture
 
![ZenPay Networks current network architecture](images/network-architecture.png)
 
## Existing Documentation Claims
 
The company's current documentation states:
 
- "The CDE is fully segmented from the corporate network"
- "Only authorized systems can communicate with the CDE"
- "Administrative access requires going through the jump host"
- "All CDE traffic is logged and monitored"
 
