---
title: "Azure API Management: parchear no bastaba, hay que rotar secretos"
date: 2026-12-12T11:00:00+01:00
draft: false
tags: ["cloud", "azure", "vulnerabilidades", "identidad"]
summary: "Un fallo crítico en Azure API Management (CVE-2026-139934) se explotó antes de que Microsoft lo corrigiera. El arreglo ya está aplicado, pero los secretos robados siguen sirviendo."
---

Imagina que alguien copia todas tus llaves y después cambias la cerradura por la que entró. Las demás puertas siguen abriéndose con ellas.

**TL;DR:** un fallo de autorización en Azure API Management (CVE-2026-139934, CVSS 9.8) permitía a alguien sin autenticar leer secretos. Microsoft lo corrigió en su plataforma, pero eso **no invalida** lo que ya se hubieran llevado. Si usas un nivel clásico, toca rotar.

## La puerta de entrada a tus APIs

API Management (APIM) es la puerta de entrada que muchas empresas ponen delante de sus APIs. Para hacer su trabajo guarda cosas muy sensibles: claves de suscripción, secretos de proveedores de identidad y los llamados *named values*.

El fallo permitía enviar peticiones manipuladas a una instancia afectada y hacer operaciones de administración, incluida la gestión de secretos.

Afecta a los niveles clásicos **Developer, Basic, Standard y Premium**. Los niveles v2 y Consumption quedan fuera.

{{< diagrama src="apim.es.svg" alt="Esquema: un atacante sin autenticar usa el fallo de APIM para exponer secretos; Microsoft parchea el 19 de noviembre, pero lo ya copiado sigue funcionando hasta que se revoca" >}}

## La cronología

- **17 de noviembre:** la energética noruega Equinor informa de un ciberataque en curso.
- **19 de noviembre:** Microsoft corrige la plataforma. No hay nada que descargar.
- **20 de noviembre:** la autoridad noruega de seguridad (NSM) avisa de la explotación. Entre los afectados cita a Equinor y Skagerak Energi.
- **4 de diciembre:** la agencia estadounidense CISA lo añade a su catálogo de vulnerabilidades explotadas.

## Si usas APIM, haz esto

Primero, mira en qué nivel están tus instancias:

```bash
az apim list --query "[].{nombre:name, grupo:resourceGroup, sku:sku.name}" -o table
```

Si alguna sale como `Developer`, `Basic`, `Standard` o `Premium`:

1. Guarda los logs antes de tocar nada.
2. Rota los secretos guardados en APIM y los de Key Vault a los que hace referencia.
3. Rota las claves de suscripción y los secretos de los proveedores de identidad.
4. Revisa los logs en busca de accesos que no reconozcas.

Un detalle importante: cambiar el valor en APIM no anula la credencial antigua. Hay que revocarla en el sistema que la emitió.

## Lo que me llevo

En cloud tendemos a pensar que, si el proveedor parchea, el problema desaparece. Aquí el proveedor arregla el **fallo**, pero las **consecuencias** son del cliente. Es el modelo de responsabilidad compartida en un caso muy concreto.

## Fuentes

- [BleepingComputer: CISA alerta del fallo en Azure](https://www.bleepingcomputer.com/news/security/cisa-warns-of-microsoft-azure-vulnerability-exploited-in-attacks/)
- [Stingrai: cronología y orden de rotación](https://www.stingrai.io/blog/azure-api-management-zero-day-cve-2026-139934-check-fix)

**Siguiente:** las claves de tu nube también pueden vivir en Terraform, y esta semana [HashiCorp ha tenido que apagar su servicio]({{< relref "03-hashicorp-terraform-brecha" >}}).
