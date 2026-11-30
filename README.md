# SORETEM TRANSPORT — Site bilingue

Site vitrine responsive réalisé en HTML5, CSS3 et JavaScript Vanilla, sans framework.

## Lancer le site

1. Décompresser le dossier `soretem-transport`.
2. Ouvrir `index.html` dans un navigateur récent.
3. Pour un aperçu local plus fiable, lancer un serveur statique depuis ce dossier (par exemple l'extension Live Server de VS Code).

Aucune installation npm n'est nécessaire.

## Pages incluses

- `index.html` : accueil
- `about.html` : à propos
- `services.html` : services
- `service-transport-national.html` : transport national
- `service-transport-transitaires.html` : solutions pour les transitaires
- `fleet.html` : flotte et moyens opérationnels
- `sectors.html` : secteurs d'activité
- `` : galerie avec lightbox
- `contact.html` : coordonnées, carte et formulaire de contact
- `quote.html` : demande de devis détaillée
- `legal.html` : mentions légales à compléter avec les informations officielles
- `privacy.html` : politique de confidentialité à valider selon les traitements réels

## Bilingue

Le sélecteur FR / EN est disponible dans l'en-tête. La langue est mémorisée dans le navigateur. Les textes sont centralisés dans `js/language.js`.

## Formulaires — important

Les formulaires sont validés côté navigateur et préparent un e-mail via `mailto:` vers `soretem.transport@gmail.com`. Ils ne transmettent pas les données à un serveur et ne confirment pas une réception par SORETEM. Pour un envoi automatique, connecter un backend ou un service de formulaires, puis remplacer la logique dans `js/forms.js`.

## Images et identité visuelle

Les photographies actuelles sont des visuels génériques chargés depuis Unsplash et illustrent le secteur. Elles ne représentent pas nécessairement les véhicules ou les opérations de SORETEM. Remplacer ces images par les photographies officielles de l'entreprise dès qu'elles sont disponibles.

Le logo typographique temporaire « ST » est construit en CSS. Remplacer ce bloc par le logo officiel fourni par SORETEM avant publication. Les logos des partenaires ne sont pas simulés : intégrer uniquement les fichiers authentifiés et autorisés.

## Informations à confirmer avant mise en ligne

- Photographies authentiques de la flotte, des opérations et des équipes.
- Nombre, marques, modèles et capacités des véhicules, si l'entreprise souhaite les publier.
- Logos et autorisations d'utilisation des partenaires.
- Modalités exactes de prise en charge, de livraison et de couverture.
- Coordonnées exactes de localisation à vérifier sur Google Maps.
- Mentions légales et politique de confidentialité validées par l'entreprise.
- Configuration d'un véritable service d'envoi des formulaires.

## SEO

Les fichiers `robots.txt` et `sitemap.xml` sont fournis comme base. Adapter le domaine canonique et les URL finales selon la configuration de l'hébergement. Pour un SEO bilingue avancé, prévoir des URL localisées `/fr/` et `/en/` ainsi que les balises `hreflang` et des métadonnées dédiées par langue.
