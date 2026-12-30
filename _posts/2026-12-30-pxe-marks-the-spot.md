---
layout: post
title: PXE Marks the Spot
date: 2026-12-30
tags:
  - credentials
  - passwords
  - active-directory
  - MDT
  - TFTP
---

## Introduction
On  a recent engagement, while attempting to gain a foothold in the domain, I came across a WDS server in the engagement scope. This blog post will showcase how I was able to exploit the WDS server from an unauthenticated perspective to gain credentialed access into the domain, and in this case domain privilege escalation.

---

### What is WDS?

Windows Deployment Services (WDS) enables organizations to deploy Windows operating systems over the network. It is commonly used in enterprise environments to provision new workstations, reimage existing systems, and standardize operating system deployments.

![](/assets/images/tftp1.png)
The basic structure of WDS is shown above. When a system leverages WDS for deployment, the process works as follows:

1. **PXE boot:** A computer boots from its network interface using the Preboot Execution Environment (PXE).
    
2. **DHCP discovery:** The computer obtains an IP address and discovers the network boot service.
    
3. **Boot Image Download:** The WDS server delivers the boot image (boot.wim) to the client over TFTP. This image contains the Windows Preinstallation Environment (WinPE).
    
4. **Deployment:** WinPE connects to the deployment infrastructure and retrieves the appropriate Windows installation image.
    
5. **Configuration:** Depending on the deployment configuration, the computer can automatically install applications, configure settings, and join Active Directory.

---
### No Creds, No Problem

WDS relies on TFTP to deliver boot images to PXE clients during the initial boot process. TFTP (Trivial File Transfer Protocol) operates over UDP port 69 and has no authentication mechanism. If you can reach the port, you can download anything it serves if you know the filename and path. This is by design, a PXE client has no operating system loaded yet and can't perform complex authentication like Kerberos or NTLM.

The risk here is WDS exposes its boot images at predictable default paths, and those images often contain embedded deployment credentials; domain join accounts, deployment share passwords, and local administrator credentials baked into answer files and bootstrap scripts. An attacker with network access can pull these images over TFTP and extract those credentials without ever authenticating to anything.

The manual method of downloading the file can be done via ```atftp```. 
![](/assets/images/tftp2.png)

![](/assets/images/tftp3.png)



### Modifications to wim_dump 

In a previous post, I covered how to extract these .wim files with ```wimlib-imagex```, which I will not cover again here. The purpose of this blog post is to showcase the risk when domain credentials are embedded in these files, but also to show the updated wim_dump tool, which performs these actions automatically once you have identified the WDS server. 

By running the following command, this will connect to the specified WDS server and attempt to search a list of default paths for .wim files over TFTP. If one or more are found, it will present a list to download one or all of them and search each file automatically for credentials. 

```
python3 wim_dump.py --tftp 192.168.56.11 --blksize 65464 --out test 
```
![](/assets/images/tftp4.png)

After selection the option, the file will be automatically downloaded and parsed for plaintext credentials. The credentials shown here are from my GOAD lab where I configured this and are not from a real engagement. This is an example to show which files may contain credentials.

When credentials are stored in these files and they are located in the default location it poses a serious risk to the network. An unauthenticated attacker can download these files and gather any plaintext credentials. In many cases, I've seen these accounts be overly privileged, including a Domain Admin. 

![](/assets/images/tftp5.png)

---

### Conclusion and Recommendations

As we've showcased in this blog post, a wim file found in one of these default locations can be freely downloaded from the WDS server without any authentication required. This can allow an attacker with network access to gain access to domain credentials all while staying under the radar, as this traffic is over UDP, no failed authentications and looks to be normal traffic. 

For organizations still running this infrastructure, the immediate priority should be removing hardcoded credentials from bootstrap.ini and CustomSettings.ini, restricting WDS to respond only to known prestaged clients, and isolating deployment infrastructure on a dedicated network segment. Any accounts used for domain join should be scoped to the minimum privileges necessary.

Microsoft has been signaling the end of this ecosystem for a while now. MDT was officially retired in January 2026 and no longer receives updates, fixes, or support. WDS itself is deprecated beginning with the next Server release, including PXE boot functionality. The recommended path forward is Windows Autopilot with Intune, which eliminates this attack surface entirely by removing the need for boot images, deployment shares, and unauthenticated file transfers. For organizations that still need on-premises imaging, Configuration Manager OSD (SCCM) remains a supported alternative.

`wim_dump.py` is up on GitHub: https://github.com/ab0x90/wim_dump