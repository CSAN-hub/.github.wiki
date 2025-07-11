# CR Réunions

## Visio 11/07

Pour la mise en production de CSAN il y a 2 points essentiels à finaliser :

* Trouver un Data Controller et un Data Protection Officier  : Jérôme propose de mettre le CNRS et son nom avec le mail de la plateforme SIGNE (scigne@iphc.cnrs.fr)
* SMTP : On avait pas de MX plan sur le compte OVH de csanhub.org, Martin rajoute un plan MX 5 à 6€ par an afin d'avoir un SMTP pour envoyer les mails d'alerte. **FAIT**
* Monitoring : création du mail alert@csanhub.org pour envoyer les alertes. Qui veut les recevoir ?

Il a été décider de migrer sur K8S pour améliorer la résilience et l'automatisation de l'admin. Fabrice va continuer le travail là-dessus et mettre en place un simulateur sur 2 VMs fournies par Jérôme.
* Fabrice kubernetise l'ensemble des services CSAN : notary, trivy et observabilité, Prom/Grafana avec alertes mails.

* CDD : pas de CDD in2p3 avant 2026. Key Graf : pas de sous. 