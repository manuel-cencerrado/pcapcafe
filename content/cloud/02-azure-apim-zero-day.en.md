---
title: "Azure API Management: the patch wasn't enough, rotate your secrets"
date: 2026-12-12T11:00:00+01:00
draft: false
tags: ["cloud", "azure", "vulnerabilities", "identity"]
summary: "A critical flaw in Azure API Management (CVE-2026-139934) was exploited before Microsoft fixed it. The fix is in, but stolen secrets still work."
---

Picture someone copying all your keys, and you then changing only the lock they came in through. Every other door still opens.

**TL;DR:** an authorization flaw in Azure API Management (CVE-2026-139934, CVSS 9.8) let an unauthenticated attacker get at secrets. Microsoft fixed its platform, but that **does not invalidate** anything already taken. If you run a classic tier, rotate.

## The front door to your APIs

API Management (APIM) is the front door many companies put in front of their APIs. To do its job it stores very sensitive things: subscription keys, identity provider secrets and *named values*.

The flaw let an attacker send crafted requests to an affected instance and perform administrative operations, including secrets management.

It affects the classic **Developer, Basic, Standard and Premium** tiers. The v2 and Consumption tiers are not affected.

{{< diagrama src="apim.en.svg" alt="Diagram: an unauthenticated attacker uses the APIM flaw to expose secrets; Microsoft patches on November 19, but anything already copied works until revoked" >}}

## Timeline

- **November 17:** Norwegian energy company Equinor reports an ongoing cyberattack.
- **November 19:** Microsoft fixes the platform. There is nothing to download.
- **November 20:** Norway's National Security Authority (NSM) warns of exploitation, naming Equinor and Skagerak Energi among those affected.
- **December 4:** US agency CISA adds it to its Known Exploited Vulnerabilities catalog.

## If you use APIM, do this

First, check the tier of your instances:

```bash
az apim list --query "[].{name:name, group:resourceGroup, sku:sku.name}" -o table
```

If any shows `Developer`, `Basic`, `Standard` or `Premium`:

1. Save your logs before touching anything.
2. Rotate the secrets stored in APIM and the Key Vault secrets it references.
3. Rotate subscription keys and identity provider secrets.
4. Review logs for access you don't recognize.

One important detail: changing the value in APIM does not kill the old credential. You have to revoke it where it was issued.

## My takeaway

In the cloud it's tempting to think that once the provider patches, the problem is gone. Here the provider fixes the **flaw**, but the **consequences** belong to the customer. That's the shared responsibility model in one very concrete case.

## Sources

- [BleepingComputer: CISA warns of the Azure flaw](https://www.bleepingcomputer.com/news/security/cisa-warns-of-microsoft-azure-vulnerability-exploited-in-attacks/)
- [Stingrai: timeline and rotation order](https://www.stingrai.io/blog/azure-api-management-zero-day-cve-2026-139934-check-fix)

**Next:** your cloud keys may also live in Terraform, and this week [HashiCorp had to switch its service off]({{< relref "03-hashicorp-terraform-brecha" >}}).
