---
title: "NemesIIS: un parche entre 1.329 que no podía esperar"
date: 2026-12-12T09:00:00+01:00
draft: false
tags: ["ciberseguridad", "windows", "vulnerabilidades", "patch-tuesday"]
summary: "Microsoft publicó un récord de 1.329 correcciones. Una de ellas, en ASP.NET sobre IIS, se empezó a explotar al día siguiente."
---

Un día. Es lo que pasó entre que saliera el parche y empezaran los ataques.

**TL;DR:** CVE-2026-142748, apodada NemesIIS (CVSS 9.8), permite ejecutar código sin autenticarse en servidores IIS con ASP.NET Framework. Se corrigió el 8 de diciembre y el 9 ya se estaba explotando. Parchear es solo el primer paso.

{{< diagrama src="nemesiis.es.svg" alt="Cronología: 8 de diciembre, parche; 9, explotación y alta en el catálogo de CISA; 10, 3.247 servidores afectados según Huntress; después, parchear, reiniciar, cambiar claves y buscar intrusos" >}}

## Un martes de parches descomunal

El 8 de diciembre Microsoft corrigió **1.329 vulnerabilidades**, y con ellas suma 6.861 en 2026. Al publicarlas señaló dos como explotadas: una en Azure API Management (la [contamos aquí]({{< relref "02-azure-apim-zero-day" >}})) y otra en Exchange Server.

NemesIIS no estaba entre esas dos. Duró poco fuera de la lista.

## Qué es NemesIIS

La descubrió Adam Kues, de Searchlight Cyber, con ayuda de modelos de OpenAI. Con una sola petición HTTP manipulada, un atacante consigue que el servidor compile y ejecute su código.

**ASP.NET Core no está afectado.** El problema está en el ASP.NET clásico, sobre .NET Framework.

## Lo que se ha visto

Según Huntress, a 10 de diciembre había 3.247 servidores afectados, de unas 2.945 organizaciones. La mayoría de intentos eran comandos de reconocimiento, pero también encontraron *webshells*, mineros de criptomonedas y robo de credenciales.

CISA la añadió a su catálogo de fallos explotados el 9 de diciembre.

## Qué hacer

1. Instala la actualización de .NET Framework del 8 de diciembre y **reinicia**.
2. **Cambia las *machine keys* de ASP.NET** y las credenciales del servicio. Si te las robaron, el parche no las invalida.
3. Busca señales de intrusión, por ejemplo que `w3wp.exe` haya lanzado `cmd.exe` o `vbc.exe`.
4. Si confirmas el compromiso, aísla el servidor y conserva los logs de IIS.

## Lo que me llevo

Dos cosas. Los plazos se miden ya en horas, no en semanas. Y la IA está encontrando fallos a un ritmo que obliga a priorizar: con más de mil parches en un mes, hay que mirar primero lo que está expuesto a internet y lo que ya se está explotando.

## Fuentes

- [CyberScoop: el Patch Tuesday de diciembre](https://cyberscoop.com/microsoft-december-2026-patch-tuesday-1329-vulnerabilities/)
- [Huntress: análisis de la explotación y detección](https://huntress.com/blog/nemesiis-exploitation-iis-aspnet)
- [Dark Reading: NemesIIS bajo explotación](https://darkreading.com/vulnerabilities-threats/critical-microsoft-nemesiis-flaw-active-exploitation)
