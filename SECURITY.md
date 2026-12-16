# Politique de sécurité
Dernière mise à jour : 2026-12-16

## 1. Présentation et principes
Ce dépôt héberge [nathan-belhache.github.io](https://nathan-belhache.github.io/), un site statique (GitHub Pages) dont le seul rôle est de rediriger les visiteurs vers les fiches RNCP de [France Compétences](https://www.francecompetences.fr/).
Son fonctionnement est volontairement simple :
- Aucun code côté serveur, aucune base de données ni aucun compte utilisateur ;
- Les destinations sont définies directement dans les fichiers HTML et ne dépendent d'aucun paramètre fourni par le visiteur ;
- La mesure d'audience fait intervenir un service tiers (Cloudflare).
La sécurité du projet s'appuie sur des bonnes pratiques issues notamment des normes ISO/CEI 2700x et des recommandations du NIST, adaptées à sa nature et à sa taille. Les exigences légales applicables, notamment en matière de protection des données personnelles, sont prises en compte le cas échéant.
Ces références constituent des guides de bonnes pratiques et ne représentent ni une déclaration de conformité intégrale ni une certification.

## 2. Périmètre
**Dans le périmètre :**
- Les pages de redirection (`rncp*.html`) et la page d'accueil ;
- Le détournement d'une redirection vers une destination non légitime ;
- Les redirections ouvertes exploitables (*open redirects*), les injections HTML/JavaScript (XSS) et autres exécutions de code non autorisées ;
- La publication accidentelle de secrets ou de données personnelles ;
- La compromission du dépôt, de ses paramètres d'accès ou de son mécanisme de publication.
**Hors périmètre :**
- Les vulnérabilités propres à GitHub, Cloudflare ou France Compétences, à signaler à leurs responsables respectifs ;
- Les limitations techniques de GitHub Pages, notamment les en-têtes HTTP qui ne peuvent pas y être configurés ;
- Les rapports d'outils automatisés sans preuve d'un impact exploitable ;
- Le déni de service, l'ingénierie sociale, les tests physiques et le spam ;
- Les tests visant des infrastructures ou des utilisateurs tiers.

## 3. Mesures de sécurité
Compte tenu de la simplicité du projet, les mesures suivantes constituent les principaux engagements de sécurité :
- **Accès :** le compte GitHub du mainteneur est protégé par une authentification multifacteur (MFA). Les accès et permissions sont limités au strict nécessaire.
- **Intégrité :** les destinations sont définies statiquement, utilisent HTTPS et correspondent aux fiches officielles attendues. Aucune destination ne peut être contrôlée par le visiteur.
- **Développement :** les modifications sont vérifiées avant publication. Aucun secret ne doit être publié dans le dépôt.
- **Publication :** seule la branche `main` constitue la version de production. Lorsqu'ils sont utilisés, les workflows GitHub Actions disposent uniquement des permissions nécessaires à leur fonctionnement.
- **Restauration :** l'historique Git permet de retrouver une version antérieure saine en cas de modification malveillante ou d'erreur ;
- **Gestion des modifications :** toute proposition de modification du dépôt doit faire l'objet d'une Pull Request. Les contributeurs sont invités à utiliser le modèle [`pull_request_template.md`](https://github.com/nathan-belhache/nathan-belhache.github.io/blob/main/.github/pull_request_template.md), qui rappelle les vérifications attendues avant intégration. Toute fusion dans `main` reste soumise à l'approbation du mainteneur.
La sécurité des services tiers dépend également des mesures mises en œuvre par leurs fournisseurs.

## 4. Versions supportées
Le dépôt est versionné avec Git. Seule la version publiée depuis `main` bénéficie d'un suivi de sécurité.
| Version | Supportée |
|---|---|
| Branche `main` | :white_check_mark: |
| Autres branches, forks et anciens commits | :x: |

## 5. Signaler une vulnérabilité
**Merci de ne pas ouvrir d'issue publique pour signaler une vulnérabilité.**
Utilisez le signalement privé de GitHub :
1. Ouvrez l'onglet **Security** du dépôt, puis cliquez sur **Report a vulnerability** ;
2. Vous pouvez également utiliser directement [ce lien](https://github.com/nathan-belhache/nathan-belhache.github.io/security/advisories/new) ;
3. Si aucun de ces moyens ne fonctionne, contactez-moi à l'adresse suivante : nathan.belhache@gmail.com.
Décrivez brièvement le problème : page concernée, étapes de reproduction, impact estimé et preuve de concept si possible.
Si le signalement privé n'est pas disponible, ouvrez une [issue](https://github.com/nathan-belhache/nathan-belhache.github.io/issues/new) sans aucun détail technique, uniquement pour demander un canal de contact privé.

## 6. Traitement et divulgation
Ce projet est maintenu par une seule personne, sur son temps libre. Les délais ci-dessous sont des objectifs et non des garanties.
| Étape | Délai visé |
|---|---|
| Accusé de réception | Sous 7 jours |
| Première analyse | Sous 14 jours |
| Point d'avancement | Au moins tous les 14 jours |
| Correction d'une vulnérabilité confirmée | Sous 30 jours, plus rapidement si l'impact est élevé |
En cas de vulnérabilité confirmée, le correctif est publié sur `main` après vérification. Un avis de sécurité GitHub peut également être publié. La personne ayant effectué le signalement peut être créditée, sauf demande d'anonymat.
En cas de refus, une explication est communiquée dans la mesure du possible. Un signalement peut être réexaminé si des éléments complémentaires sont apportés.
La divulgation coordonnée est privilégiée : merci de ne pas divulguer publiquement une vulnérabilité avant la publication d'un correctif. Si aucun correctif n'est disponible après 90 jours, une divulgation publique peut être envisagée après en avoir informé le mainteneur.
Aucune récompense (quelle qu'elle soit) n'est proposée.

## 7. Recherche de bonne foi et révision
Le mainteneur considère favorablement les recherches de sécurité effectuées de bonne foi et s'engage à ne pas engager de poursuites à l'encontre des personnes respectant les limites définies ci-dessous, dans la mesure de ses droits et de son contrôle sur le projet.
Toute recherche doit :
- Se limiter au strict nécessaire pour démontrer la vulnérabilité ;
- Ne pas perturber le fonctionnement du site ;
- Ne pas cibler les infrastructures de GitHub, Cloudflare ou France Compétences, ni des utilisateurs ou sites tiers ;
- Ne pas accéder aux données d'autres personnes ni les modifier ;
- Respecter les conditions d'utilisation des services concernés.
Cette politique ne constitue pas une autorisation de tester des infrastructures appartenant à des tiers.
Elle est révisée en cas de modification significative du projet, d'incident de sécurité important ou d'évolution des pratiques et exigences applicables.
---
**Contact de sécurité :** nathan.belhache@gmail.com ;
**Dépôt :** https://github.com/nathan-belhache/nathan-belhache.github.io.
