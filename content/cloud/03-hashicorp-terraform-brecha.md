---
title: "HashiCorp apaga HCP Terraform tras una intrusión"
date: 2026-12-12T10:00:00+01:00
draft: false
tags: ["cloud", "terraform", "devsecops", "cadena-de-suministro"]
summary: "Primero fue el sistema de integración continua y cuatro días después el servicio en la nube. HCP Terraform sigue caído y algunos clientes se han visto afectados."
---

¿Y si lo que cae es la herramienta que construye tu infraestructura, la que tiene las llaves de todo?

**TL;DR:** HashiCorp suspendió HCP Terraform el 9 de diciembre tras detectar un acceso no autorizado. El día 11 confirmó que afectó a un "pequeño subconjunto" de clientes. A 12 de diciembre no hay fecha de vuelta.

## Qué ha pasado

Terraform permite definir infraestructura como código. HCP Terraform (antes Terraform Cloud) es su versión alojada, y para desplegar en tu nube necesita credenciales.

{{< diagrama src="terraform.es.svg" alt="Cronología: 5 de diciembre, flujos maliciosos en la integración continua; 7, boletín HCSEC-2026-64; 9, acceso no autorizado y suspensión de HCP Terraform; 11, aviso a los clientes afectados" >}}

Cuatro días separan el primer incidente de la suspensión del servicio.

HashiCorp **no ha aclarado** si el incidente de integración continua y el de HCP Terraform están relacionados.

## Qué está en riesgo

HCP Terraform puede guardar ficheros de estado, variables, credenciales de proveedores y *tokens*. El boletín no dice si alguien llegó a acceder a esos datos.

La empresa sí indica que las versiones autogestionadas no están afectadas y que no ha encontrado pruebas de que su clave de firma se haya comprometido.

## Qué hacer si usas Terraform

- Comprueba si has recibido un aviso de HashiCorp.
- Haz inventario de las credenciales en variables y en el estado, y plantéate rotarlas.
- Revisa los logs de auditoría de tu nube en busca de acciones que no cuadren con tus despliegues.
- Fija las versiones de los proveedores con el fichero `.terraform.lock.hcl` y pausa las actualizaciones automáticas:

```bash
terraform init -lockfile=readonly
```

## Lo que me llevo

La herramienta que despliega tu infraestructura tiene, por definición, las llaves de tu infraestructura. Merece el mismo nivel de protección que un administrador: credenciales temporales en lugar de claves fijas y los mínimos permisos posibles.

## Fuentes

- [Boletín de HashiCorp HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-11-2026/78844) (incluye indicadores de compromiso)
- [The Hacker News: clientes afectados](https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html)
- [Scalr: cronología y recomendaciones](https://scalr.com/learning-center/hashicorp-ci-breach-what-terraform-users-should-do)

**Siguiente:** mientras tanto, en Windows, [un fallo con miles de servidores atacados en dos días]({{< relref "04-nemesiis-patch-tuesday" >}}).
