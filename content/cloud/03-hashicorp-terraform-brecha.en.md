---
title: "HashiCorp switches off HCP Terraform after an intrusion"
date: 2026-12-12T10:00:00+01:00
draft: false
tags: ["cloud", "terraform", "devsecops", "supply-chain"]
summary: "First the CI system, four days later the hosted service. HCP Terraform is still down and some customers were affected."
---

What if the thing that gets breached is the tool that builds your infrastructure, the one holding all the keys?

**TL;DR:** HashiCorp suspended HCP Terraform on December 9 after finding unauthorized access. On the 11th it confirmed a "small subset" of customers were affected. As of December 12 there is no return date.

## What happened

Terraform lets you define infrastructure as code. HCP Terraform (formerly Terraform Cloud) is the hosted version, and to deploy into your cloud it needs credentials.

{{< diagrama src="terraform.en.svg" alt="Timeline: December 5, malicious CI workflows; 7, bulletin HCSEC-2026-64; 9, unauthorized access and HCP Terraform suspended; 11, affected customers notified" >}}

Four days separate the first incident from the service suspension.

HashiCorp **has not said** whether the CI incident and the HCP Terraform one are connected.

## What's at risk

HCP Terraform can hold state files, variables, provider credentials and tokens. The bulletin does not say whether any of that data was accessed.

The company does state that self-managed deployments are not affected and that it found no evidence its signing key was compromised.

## What to do if you use Terraform

- Check whether you received a notice from HashiCorp.
- Inventory the credentials in variables and state, and consider rotating them.
- Review your cloud audit logs for actions that don't match your deployments.
- Pin provider versions with `.terraform.lock.hcl` and pause automatic upgrades:

```bash
terraform init -lockfile=readonly
```

## My takeaway

The tool that deploys your infrastructure holds, by definition, the keys to it. It deserves the same protection as an administrator: short-lived credentials instead of static keys, and least privilege.

## Sources

- [HashiCorp bulletin HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-11-2026/78844) (includes indicators of compromise)
- [The Hacker News: customers affected](https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html)
- [Scalr: timeline and recommendations](https://scalr.com/learning-center/hashicorp-ci-breach-what-terraform-users-should-do)

**Next:** meanwhile, on Windows, [a flaw with thousands of servers hit within two days]({{< relref "04-nemesiis-patch-tuesday" >}}).
