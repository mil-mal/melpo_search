# Guide — Moteur de recherche Pagefind pour Melponum (Omeka S)

Ce dossier contient un mini-site de test **déjà indexé** avec Pagefind, pour que
vous puissiez vérifier tout de suite que ça fonctionne, avant de le publier et
de l'intégrer dans Omeka S.

## Contenu du dossier

```
melponum-pagefind/
├── index.html                    page d'accueil du site de test
├── recherche.html                la page avec la barre de recherche
├── pieces/
│   ├── farce-du-goutteux.html    contenu de test 1
│   └── gargantua-extrait.html    contenu de test 2
├── _pagefind/                    index déjà généré (ne pas modifier à la main)
└── .gitlab-ci.yml                fichier qui publiera le site automatiquement
```

Notez, dans `farce-du-goutteux.html` et `gargantua-extrait.html`, l'attribut
`data-pagefind-body` sur la `<div class="melponum">` : c'est ce qui dit à
Pagefind de n'indexer QUE ce bloc, en ignorant le menu et le pied de page.
C'est le point que vous vouliez sécuriser — il est déjà en place.

---

## Étape 1 — Tester en local

Pagefind a besoin d'être servi par un petit serveur web local (pas de simple
double-clic sur le fichier, ça ne fonctionnera pas à cause des restrictions de
sécurité du navigateur sur les fichiers locaux).

Si vous avez Python installé (présent par défaut sur Mac, et sur la plupart
des installations Windows récentes) :

```bash
cd melponum-pagefind
python -m http.server 8000
```

Puis ouvrez dans votre navigateur : `http://localhost:8000/recherche.html`

Tapez « Goutteux » ou « Gargantua » dans la barre : les résultats doivent
apparaître avec un extrait de texte surligné.

*(Si vous n'avez pas Python, dites-le-moi, je vous donne l'équivalent avec
Node.js ou une extension de navigateur type "Web Server for Chrome".)*

---

## Étape 2 — Créer le dépôt sur votre GitLab (université)

1. Connectez-vous à l'instance GitLab de votre université.
2. Cliquez sur **New project** → **Create blank project**.
3. Donnez un nom, par exemple `melponum-recherche`.
4. Choisissez **Visibility: Public** (nécessaire pour que GitLab Pages soit
   accessible sans authentification — sinon vos visiteurs devront se
   connecter, ce qu'on ne veut pas).
5. Ne cochez pas "Initialize repository with a README" (pour éviter un
   conflit avec les fichiers qu'on va importer).
6. Cliquez sur **Create project**.

---

## Étape 3 — Envoyer les fichiers avec GitHub Desktop

**Point important : GitHub Desktop peut cloner et gérer n'importe quel dépôt
Git, pas seulement ceux hébergés sur github.com** — y compris votre GitLab
universitaire. Seule la connexion se fait un peu différemment (pas de bouton
de connexion automatique GitLab dans GitHub Desktop, il faut utiliser un
jeton d'accès).

### 3.1 Créer un jeton d'accès GitLab (une seule fois)

1. Sur votre GitLab, allez dans **votre avatar (en haut à droite) → Edit
   profile → Access Tokens**.
2. Créez un nouveau jeton (Personal Access Token) avec le scope `write_repository`.
3. Copiez le jeton généré (il ne sera affiché qu'une seule fois — collez-le
   temporairement dans un fichier texte).

### 3.2 Cloner le dépôt vide dans GitHub Desktop

1. Dans GitHub Desktop, menu **File → Clone repository**.
2. Cliquez sur l'onglet **URL** (pas "GitHub.com").
3. Collez l'URL de votre dépôt GitLab, par exemple :
   `https://gitlab.univ-xxxx.fr/votre-compte/melponum-recherche.git`
4. Choisissez où l'enregistrer sur votre ordinateur, cliquez **Clone**.
5. Au premier `push`, GitHub Desktop vous demandera vos identifiants :
   - **Nom d'utilisateur** : votre identifiant GitLab
   - **Mot de passe** : collez le **jeton d'accès** créé à l'étape 3.1
     (pas votre vrai mot de passe GitLab)

### 3.3 Copier les fichiers du projet

Copiez **tout le contenu** de ce dossier `melponum-pagefind` (y compris le
dossier `_pagefind` et le fichier `.gitlab-ci.yml`) dans le dossier local que
GitHub Desktop vient de créer sur votre ordinateur.

⚠️ Le fichier `.gitlab-ci.yml` commence par un point : sur certains
systèmes il peut être masqué. Vérifiez qu'il est bien copié (activez
l'affichage des fichiers cachés si besoin).

### 3.4 Commit et Push

1. Dans GitHub Desktop, vous verrez la liste de tous les fichiers ajoutés.
2. En bas à gauche, écrivez un message de commit, par exemple :
   `Ajout du site de test et du moteur de recherche Pagefind`
3. Cliquez **Commit to main**.
4. Cliquez **Push origin** (en haut).

---

## Étape 4 — Vérifier la publication GitLab Pages

1. Sur votre GitLab, allez dans votre projet → **Build → Pipelines**.
2. Un pipeline doit se lancer automatiquement (grâce au `.gitlab-ci.yml`) —
   attendez qu'il passe au vert (ça prend 1 à 3 minutes, le temps
   d'installer Pagefind et de générer le site).
3. Une fois vert, allez dans **Deploy → Pages** : l'URL de votre site
   publié y est indiquée, du type :
   `https://votre-compte.gitlab-pages-instance.univ-xxxx.fr/melponum-recherche/`

Ouvrez cette URL + `recherche.html` à la fin pour tester en ligne, exactement
comme en local.

**Remarque :** le `.gitlab-ci.yml` régénère l'index Pagefind automatiquement
à chaque `push`, à partir des fichiers HTML présents dans le dépôt. Vous
n'avez donc pas besoin de relancer la commande `pagefind` vous-même à chaque
mise à jour : il suffit de mettre à jour vos fichiers `.html` dans le dépôt
et de repousser.

---

## Étape 5 — Intégrer dans Omeka S

Une fois l'URL GitLab Pages confirmée, deux options pour l'intégration dans
votre page Omeka S (bloc HTML) :

### Option A — Intégration directe (si Omeka S n'enlève pas les balises `<script>`)

```html
<link href="https://votre-compte.gitlab-pages-instance.univ-xxxx.fr/melponum-recherche/_pagefind/pagefind-ui.css" rel="stylesheet">
<script src="https://votre-compte.gitlab-pages-instance.univ-xxxx.fr/melponum-recherche/_pagefind/pagefind-ui.js"></script>

<div id="search"></div>
<script>
    window.addEventListener('DOMContentLoaded', () => {
        new PagefindUI({ element: "#search", showSubResults: true });
    });
</script>
```

### Option B — Intégration via iframe (plus fiable, à privilégier si l'option A échoue)

```html
<iframe src="https://votre-compte.gitlab-pages-instance.univ-xxxx.fr/melponum-recherche/recherche.html"
        style="width:100%; height:600px; border:none;"></iframe>
```

---

## Étape suivante : passer de ce site de test à votre vrai corpus Melponum

Pour indexer vos vraies pièces (au lieu des deux pages d'exemple) :

1. Ajoutez `data-pagefind-body` sur la `<div class="melponum">` de chacune de
   vos vraies pages Omeka S (ou dites-moi comment ces pages sont structurées,
   je regarde si c'est déjà en place).
2. Aspirez le site public avec `wget` ou HTTrack comme évoqué précédemment.
3. Remplacez le contenu de `pieces/` par vos vraies pages aspirées.
4. Faites un commit + push : le pipeline GitLab régénère l'index tout seul.

N'hésitez pas à me montrer le HTML réel d'une de vos pages de pièce Omeka S :
je peux vérifier directement où placer `data-pagefind-body` et ajuster tout
le paquet en conséquence.
