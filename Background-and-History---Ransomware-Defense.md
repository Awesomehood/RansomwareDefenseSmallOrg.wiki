What are the historical and technical underpinnings of your topic? What has gone before?  Discuss major categories of your topic and provide some historical context for each of them.  For instance, if you have a cryptographic element of your topic you may wish to discuss key cryptographic milestones that have bearing on your project.  Make sure to refer to your sources in this document.

Categorized - Major topics, themes associated

Description, Background, and History for each major topic or associated theme

Include sourcing

## Major Topics within Ransomware Defense
`What existing technology does your project rely on and who is currently doing similar work?`

One example of a company doing similar work is Dell Technologies. They offer a Cyber Resiliency Assessment to help the user "understand where their cyber risks and vulnerabilities are and receive actionable recommendations". They offer products such as Dell SafeData and Dell SafeGuard (powered by VMware Carbon Black). They offer Managed Detection and Response (powered by Secureworks Taegis XDR). They also offer a recovery solution called Dell EMC PowerProtect Cyber Recovery Solution. [Source](https://www.delltechnologies.com/en-us/data-protection/cyber-resiliency-assessment.htm?gacd=9650523-1033-5761040-266691960-0&dgc=st&gclid=CjwKCAiA78aNBhAlEiwA7B76p94y3l594X5gRoxnq-vtEbtpNBXaXO4Lu2UyQ55AeBmE_Oof27qxUxoCEJcQAvD_BwE&gclsrc=aw.ds&nclid=o6WLcWtanoSVPEIRlY50KT6JG7_A2ZvM3YYHrTmFc0AaG0sjhLtMCJxalZoM8ROG).
### Programs detecting suspicious links/attachments/emails
* Description

> * Anti-Malware/Anti-Ransomware/Anti-Virus programs work to detect malicious programs, remove them, and/or recover lost files/data. They are generally all grouped together as malware, ransomware, and viruses usually end up on a user's computer in extremely similar fashions.

* Background
> * Post-1987, anti-virus software evolved as viruses did. Viruses started being used in emails, or macros in word process applications. They were able to embed executable objects in non-executable file formats. Anti-virus softwares evolved to squash the new vulnerabilities. As of 2013 and onward, the anti-virus industry has focused more on detecting and stopping zero-day attacks. 
* History
> * Some of the first anti-virus products were released in 1987. One of them was for the Atari ST platform. There was another called Ultimate Virus Killer. John McAfee founded the McAfee company in 1987 and in the same year, released the first version of VirusScan. 
* Example
> * Bitdefender is an antivirus software, with a big emphasis on ransomware. Their ransomware defense is able to monitor emails, block network threats, and (according to them) even get your files back after being affected by ransomware. It is one of many in the sea of options available for antiviruses, but it seems to have the most robust ransomware detection, as it offers one of the widest range of tools regarding ransomware detection and prevention.
* Sources
  * [Bitdefender Example](https://www.bitdefender.com/company/)
  * [Background/History](https://en.wikipedia.org/wiki/Antivirus_software)
### People detecting suspicious links/attachments/emails
* Description
> * Unlike programs detecting things, people must also be wary and alert of any possible phishing emails, scams, etc. that could lead to their computer getting infected by a malicious software. Many ransomware attacks and computer infections happen because of human error, i.e., the user clicked on something they shouldn't have and it downloaded a malicious software.
* Background
> * As viruses evolved to be included largely in phishing emails and scam emails, people have learned little by little, overtime, to be aware of the dangers of viruses hidden in what would seem like acceptable emails/files. More and more have pushed to educate people on this awareness. 
* History
> * This topic has existed ever since viruses have existed, as early as 1971 (the first known computer virus called the Creeper Virus). It's a simple matter of people being aware of the danger of possibly having malicious files on their system. The earliest viruses had not yet been created to spread via things like phishing emails and online scams, however. 
* Sources
  * [Anti-Virus Software](https://en.wikipedia.org/wiki/Antivirus_software#1980%E2%80%931990_period_(early_days)).
### Data/system/file recovery using backups

* Why backups are important

One of the main aspects of Ransomware mitigation is utilizing backups correctly. If you are hit by a ransomware attack, backups can be necessary to avoid long term downtimes should decryption strategy fail. 

* Backup rules

Common backup policy involves having multiple copies of data, as well as having your data held in multiple locations. A common rule is the 3-2-1 rule for backups. Having 3 copies of your data, 2 media types of your backup, and 1 backup stored in an offline location. 

*Backup types*

* Full-Backup

> * Every single file and folder is backed up.

* Incremental Backup

> * Only stores changes made since the previous backup 

* Differential backup 

> * Similar to incremental backup, 

* Mirror Backup

> * Backups are mirrored to the actual data, so whenever a file is deleted or removed it changed on the backup. 


### Decryption programs
* Description 
> * Decryption programs have existed as early as encryption itself. One of the possible uses for decryption programs is to counter ransomware after getting hit by a ransomware attack. Most, if not all ransomware, focuses on encrypting important documents. It is possible to counter some ransomware by side-stepping the indicator of compromise and decrypting your files yourself.
* Background & History
> * Encryption has technically existed ever since Ancient Egypt and advanced as society advanced. Where encryption exists, decryption does as well. Some of the more notable steps encryption has taken has been during the two world wars where technology advanced. Machines like the German Enigma machine were big leaps in cryptography. 
* Example
> * NoMoreRansom is a website containing a list of decryption tools. This list alone is a good example of how far cryptography has come and how many different types there are.
* Sources
  * [NoMoreRansom](https://www.nomoreransom.org/en/decryption-tools.html)
  * [Encryption](https://en.wikipedia.org/wiki/Encryption#History)
### The first major ransomware cases
* Description
>  * Ransomware started off slowly after it's first inception, and then became much more popular in the late 2000's and 2010's when bitcoin was conceived and gained popularity. Around 2015, criminals using Ransomware are noticed to have begun targeting Small/Medium businesses instead of consumers. 
* History
> * The first major ransomware case was in the year 1989, when biologist Joseph L. Popp created ransomware that was distributed through diskettes. It locked file names, and had a ransom-note demanding that victims send $189 to a PO box located in Panama should they want their data back. This ransomware was not a serious threat, and tools were created very quickly to decrypt the files. The spread of Ransomware evolved in 2006, where GPcode (among others) appeared through email. The email had a malicious attachment that installed ransomware which utilized a RSA asymmetric encryption, making it much more difficult to crack than symmetrically encrypted ransomware. In 2008, bitcoin emerged which lead to a better system for malicious actors to receive payment for their ransoms. Ransomware grew more and more sophisticated as time went on, a notable example being Cryptolocker. In 2013, Cryptolocker spread through compromised websites and email attachments, utilizing asymmetric encryption and command-and-control servers, giving the attackers significant control over the process. Cryptolocker 2.0 releases that same year, which encrypted more personal file types and accepted only bitcoin payment. Different Ransomware variants continued to appear throughout the decade, evolving continuously.  
* Sources
> * [Ransomware Timeline](https://www.knowbe4.com/ransomware)
## Current State of Ransomware Defense
> Ransomware currently is the biggest threat it's ever been. Global costs of Ransomware attacks are estimated to be as high as $20 billion USD by the end of the 2021. As such, Ransomware defense has had to become a relevant thought for organizations of all sizes. The FBI currently recommends against businesses paying Ransoms to their attackers, meaning that defense and mitigation is the viable way to address ransomware currently. Consistent backups and incident response planning are becoming more common for organizations to have an understanding of. 
* Sources
  * [Ransomware Costs](https://cybersecurityventures.com/global-ransomware-damage-costs-predicted-to-reach-20-billion-usd-by-2021/)