Detect It Easy (DIE) is a file identification tool that analyzes executable files to detect packers, compilers, and programming languages used to create them.

Analyse the binary located `C:\Users\DFIRUser\Desktop\windows-update.exe`

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*fHesaOC07gcB2tZmLBJggQ.png)

**What is the architecture of the binary file windows-update.exe?**

There’s something unusual about this question. It asks for the architecture of the binary file. DiE identifies the architecture as *AMD64*; however, TryHackMe marks this answer as incorrect, stating the correct answer is *64-bit*. While I don’t wish to argue, I believe *AMD64* should be considered the correct answer.

**What is the hash (sha-256) of the file windows-update.exe?**

To answer this question, the **Advanced** checkbox needs to be selected.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*IWBzQZ8D7IjV7-Bs57zWbA.png)

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*GhMGM1kIOBa_v1TPGp-FfQ.png)

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*reY0wLQanIEKFr1TOrWrqg.png)

b2a88de3e3bcfae4a4b38fa36e884c586b5cb2c2c283e71fba59efdb9ea64bfc

**Identify the URL within the file to use it as an IOC**

Essentially, the question is asking you to use the **strings** command on the file. In many cases, running **strings** is a smart approach, as a file may contain valuable artifacts such as URLs and other useful information.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*vdAlC5xsRM7BkjFkkkajnA.png)

A version of the **strings** utility is embedded in DIE, which makes it an excellent and convenient tool.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*FGSNgZU1lxKNjNxyLzysbA.png)

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*jGVoT0WVteMTgjWXV3ZIpw.png)

The ability to search using regular expressions is incredibly powerful. For example, if I want to find all URLs mentioned in the data, I can search using the term **“http.”** In this case, the answer to the question is http://tryhatme.com/update/security-…

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*Po0V71I3q0ZZ--b0bnAPqg.png)

**With the URL identified, can you spot a domain that can be used as an IOC?**When a domain is found, it’s wise to narrow the search to that domain and look for related information.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*JFCyoeZo3bMSb4B2sYqnuQ.png)

In this case, the domain that can be used as an IOC (*Indicator of Compromise*) is responses.tryhatme.com

**Input the decoded flag from the suspicious domain**

To view all the information, you will need to use **demangle**.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*w85sCtMhrTqoKZ2zvwnCUw.png)

Using **demangle** triggers a popup window displaying the complete information. In this case, the string contains the Base64 code `VEhNe3lvdV9nMHRfc29tZV9JT0NzX2ZyaWVuZH0=`.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*CKpy4WWcbdmVHBDS2yc27A.png)

Decoding a Base64 string is straightforward, for example, using CyberChef or many other tools. In this case, the decoded value is `THM{you_g0t_some_IOCs_friend}`.

**What library related to socket communication is loaded by the binary?**

To answer this question, we need to use **Import**.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*LFhaGG5qmm26zgUBl2L0tw.png)

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*4oy5COSaOqQmn71zegYOjQ.png)

To determine which library is related to socket communication, a Google search is necessary, as DIE does not provide this information directly.

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*CMe2gmvmChhdZh9OfFJbAw.png)


## VirusTotal

DIE has a direct integration with [VirusTotal](https://www.virustotal.com/gui/home/upload). Be sure to use this convenient feature to incorporate this powerful platform into your malware analysis. In most CTFs, however, this option is usually unavailable because connections to external sources are restricted.

