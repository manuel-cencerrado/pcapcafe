---
title: "NemesIIS: one patch out of 1,329 that couldn't wait"
date: 2026-12-12T09:00:00+01:00
draft: false
tags: ["cybersecurity", "windows", "vulnerabilities", "patch-tuesday"]
summary: "Microsoft shipped a record 1,329 fixes. One of them, in ASP.NET on IIS, was being exploited the next day."
---

One day. That is how long it took from the patch to the first attacks.

**TL;DR:** CVE-2026-142748, nicknamed NemesIIS (CVSS 9.8), allows unauthenticated code execution on IIS servers running ASP.NET Framework. It was fixed on December 8 and exploited from December 9. Patching is only the first step.

{{< diagrama src="nemesiis.en.svg" alt="Timeline: December 8, patch; 9, exploitation and CISA listing; 10, 3,247 affected servers according to Huntress; then patch, reboot, rotate keys and hunt for intruders" >}}

## A huge Patch Tuesday

On December 8 Microsoft fixed **1,329 vulnerabilities**, bringing its 2026 total to 6,861. At release it flagged two as exploited: one in Azure API Management ([covered here]({{< relref "02-azure-apim-zero-day" >}})) and one in Exchange Server.

NemesIIS wasn't one of those two. It didn't stay off the list for long.

## What NemesIIS is

Adam Kues of Searchlight Cyber found it with help from OpenAI models. With a single crafted HTTP request, an attacker gets the server to compile and run their code.

**ASP.NET Core is not affected.** The problem is in classic ASP.NET on .NET Framework.

## What has been seen

According to Huntress, by December 10 there were 3,247 affected servers across about 2,945 organizations. Most attempts were reconnaissance commands, but they also found webshells, cryptominers and credential theft.

CISA added it to its Known Exploited Vulnerabilities catalog on December 9.

## What to do

1. Install the December 8 .NET Framework update and **reboot**.
2. **Rotate your ASP.NET machine keys** and service credentials. If they were stolen, the patch won't invalidate them.
3. Look for signs of intrusion, such as `w3wp.exe` spawning `cmd.exe` or `vbc.exe`.
4. If you confirm a compromise, isolate the server and preserve the IIS logs.

## My takeaway

Two things. Deadlines are now measured in hours, not weeks. And AI is finding bugs at a pace that forces you to prioritize: with over a thousand patches in a month, look first at what faces the internet and what is already being exploited.

## Sources

- [CyberScoop: December Patch Tuesday](https://cyberscoop.com/microsoft-december-2026-patch-tuesday-1329-vulnerabilities/)
- [Huntress: exploitation analysis and detection](https://huntress.com/blog/nemesiis-exploitation-iis-aspnet)
- [Dark Reading: NemesIIS under active exploitation](https://darkreading.com/vulnerabilities-threats/critical-microsoft-nemesiis-flaw-active-exploitation)
