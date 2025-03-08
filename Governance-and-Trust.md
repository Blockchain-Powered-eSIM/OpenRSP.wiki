# Governance Of Secure Elements
>
>Using embedded Secure Elements inside the smartphone is a matter of business agreements and governance, not a technological issue.

### 1. Embedded Secure Element
- Owned by smartphone manufacturer
- eSE management controlled by smartphone manufacturer
- Secure provisioning addressed using Secure Element Issuer Trusted Service manager (SEI-TSM) server

### 2. Embedded SIM
- Owned by smartphone manufacturer
- Root Certificate of GSMA pre-installed and profile download contralled by the GSMA
- Secure Provisioning done with Subscription Manager Data Preparation(SM-DP) server

### 3. Embedded SIM with SAM(Secured Application for Mobile)
- Owned by smartphone manufacturer
- Root Certificate Of Member State pre-installed
- Secure provisioning done with Secured Application for Mobile Service Manager (SAM-SM)

---

>[!NOTE]
>Industries who found the way to access secure elements so far are,  
>Mobile Network Operator. 
>Banks and Payment Providers. 
>Transports.  
>Car Makers. 

# Trust in eSIMs

- Based on Chain of Trust in X.509 certificates
- Hierarchical structure used to verify the authenticity of digital certificates.  
- Begins with a Root Certificate Authority (Root CA), which is inherently trusted and widely distributed in systems and browsers.  
- The Root CA issues and signs certificates for Intermediate Certificate Authorities (Intermediate CAs), which in turn issue certificates to End-Entities (Leaf Certificates), such as websites or users.  
- To establish trust, each certificate in the chain must be verified by the certificate above it, with the process starting from the end-entity’s certificate and moving up to the intermediate and root certificates.
- If any part of this chain is invalid, revoked, or tampered with, the entire chain is considered untrusted, which compromises the security of the system.

> :newspaper: The GSMA is the root CA in the chain of trust based on x.509 certs and the shift of trust is moving from GSMA to EU Union and Root CA.