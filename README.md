# SAE Hygiène informatique — Ransomware

Site pédagogique en français consacré aux rançongiciels (ransomwares). Il présente leur fonctionnement, des conseils de prévention et des premières mesures à prendre en cas d'incident.

> Ce projet a été réalisé dans le cadre d'une SAE d'hygiène informatique. Son contenu est fourni à titre informatif et ne remplace pas l'accompagnement de professionnels qualifiés ni les consignes des autorités compétentes.

## Sommaire

- [Objectifs](#objectifs)
- [Contenu du site](#contenu-du-site)
- [Technologies](#technologies)
- [Lancer le site](#lancer-le-site)
- [Structure du projet](#structure-du-projet)
- [Sources](#sources)
- [Contribuer](#contribuer)

## Objectifs

Le site vise à sensibiliser particuliers et organisations aux risques liés aux rançongiciels. Il aide à :

- comprendre ce qu'est un rançongiciel et les grandes étapes d'une attaque ;
- découvrir des exemples de familles de rançongiciels ;
- adopter des pratiques qui contribuent à réduire les risques ;
- retrouver des repères pour réagir à un incident et consulter des ressources spécialisées.

## Contenu du site

La navigation du site comporte les pages suivantes :

| Page | Fichier | Contenu |
| --- | --- | --- |
| Accueil | [`index.html`](index.html) | Présentation du sujet et accès aux autres pages. |
| Comprendre | [`pages/comprendre.html`](pages/comprendre.html) | Définition, objectifs des attaquants, cibles, exemples et déroulement général d'une attaque. |
| Prévenir | [`pages/prevenir.html`](pages/prevenir.html) | Bonnes pratiques : mises à jour, antivirus et pare-feu, vigilance face aux courriels, sauvegardes et gestion des comptes. |
| Réagir | [`pages/reagir.html`](pages/reagir.html) | Premières étapes présentées en cas d'incident, dont l'isolement d'une machine et la conservation des preuves. |
| Sources | [`pages/sources.html`](pages/sources.html) | Liens vers des organismes et ressources de cybersécurité. |

## Technologies

- HTML pour le contenu et la structure des pages ;
- CSS pour la mise en forme, dans [`css/style.css`](css/style.css) ;
- Font Awesome pour les icônes, chargé depuis un CDN.

Le projet ne nécessite ni framework, ni compilation, ni installation de dépendances. Une connexion Internet est nécessaire pour charger les icônes Font Awesome.

## Lancer le site

### Ouvrir directement dans un navigateur

Ouvrez le fichier [`index.html`](index.html) dans votre navigateur. Les liens de navigation permettent ensuite d'accéder aux autres pages.

### Utiliser un serveur local (facultatif)

Depuis le dossier du projet, démarrez le serveur HTTP intégré à Python :

```powershell
py -m http.server 8000
```

Puis ouvrez <http://localhost:8000> dans votre navigateur. Pour arrêter le serveur, utilisez `Ctrl+C` dans le terminal.

## Structure du projet

```text
.
├── index.html
├── README.md
├── .gitignore
├── css/
│   └── style.css
└── pages/
    ├── comprendre.html
    ├── prevenir.html
    ├── reagir.html
    └── sources.html
```

## Sources

La page [Sources](pages/sources.html) référence notamment les organismes suivants :

- [ANSSI — Agence nationale de la sécurité des systèmes d'information](https://www.cyber.gouv.fr/)
- [CISA — Cybersecurity and Infrastructure Security Agency](https://www.cisa.gov/)
- [ENISA — Agence de l'Union européenne pour la cybersécurité](https://www.enisa.europa.eu/)
- [Europol](https://www.europol.europa.eu/)

Les informations et les statistiques sur les cybermenaces évoluent. Consultez les publications originales et vérifiez leur date avant de vous y référer.

## Contribuer

Pour proposer une modification :

1. créez une branche à partir de `main` ;
2. modifiez les pages ou les styles concernés ;
3. vérifiez les liens et ouvrez le site dans un navigateur ;
4. ouvrez une pull request en décrivant vos changements.

## Dépôt

Le code source est hébergé sur GitHub : <https://github.com/hannielyao86-hue/sae-hygiene-informatique>.
