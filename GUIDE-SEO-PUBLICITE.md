# Coffrage Titanium : mise en ligne, Google et publicités

## 1. Mettre le site en ligne (GitHub Pages)
1. Dézipper `Coffrage-Titanium-site-v1.7.0.zip`.
2. Dans le dépôt `thierrybab.github.io`, supprimer l'ancien `index.html` et l'ancien dossier `img`, puis déposer TOUT le contenu du zip (dossiers inclus : `dalles-monolithiques`, `murs-de-fondation`, `dalles-structurales`, `realisations`, `zones-desservies`, `soumission`, `confidentialite`, `merci`, `img`, plus `404.html`, `sitemap.xml`, `robots.txt`, icônes).
3. Chaque page a maintenant sa vraie adresse, par exemple `https://thierrybab.github.io/murs-de-fondation/`.

## 2. Nom de domaine (à faire avant de lancer les publicités)
- Acheter `coffragetitanium.com` (ou `.ca`), puis dans GitHub : Settings > Pages > Custom domain.
- Me donner l'adresse finale : je régénère le site (adresses canoniques, sitemap, balises) avec ce domaine.

## 3. Google Search Console (gratuit)
1. search.google.com/search-console > ajouter la propriété (l'adresse du site).
2. Valider (la méthode « balise HTML » ou DNS pour un domaine).
3. Sitemaps > ajouter `sitemap.xml`.
4. Inspection d'URL > « Demander une indexation » pour l'accueil, les 3 services, la soumission.

## 4. Fiche d'établissement Google (le plus important pour le local)
- business.google.com : nom « Coffrage Titanium », catégorie « Entrepreneur en coffrage de béton » ou « Entrepreneur général », téléphone (450) 516-3534, site web, zone de service (villes de la page Zones), photos de chantiers, heures.
- Entreprise sans local ouvert au public : choisir « zone de service » et masquer l'adresse.
- Demander des avis aux clients satisfaits (lien direct d'avis dans la fiche).

## 5. Suivi des publicités (déjà préparé dans le site)
Dans `index.html`, chercher `var TRK={ga:"",gads:"",gadsLead:"",pixel:""}` et remplir :
- `ga` : identifiant Google Analytics 4 (`G-XXXXXXXXXX`).
- `gads` : identifiant Google Ads (`AW-XXXXXXXXX`).
- `gadsLead` : étiquette de conversion (`AW-XXXXXXXXX/xxxxxxxx`), créée dans Google Ads > Objectifs > Conversions > « Envoi de formulaire ».
- `pixel` : identifiant du pixel Meta (nombre).
Tant que ces champs sont vides, rien n'est chargé et aucune bannière n'apparaît. Une fois remplis, une bannière de témoins (Loi 25) s'affiche et les outils ne se chargent qu'après « Accepter ».
Événements envoyés : page vue, `generate_lead` / `Lead` (formulaire envoyé), `click_to_call` / `Contact` (clic sur le téléphone). Après un envoi, le visiteur arrive sur `/merci/` (page non indexée, utile comme objectif par URL).
Les paramètres `gclid`, `fbclid` et `utm_*` sont enregistrés et ajoutés à chaque soumission (champ « source » dans Forminit), pour savoir quelle publicité a produit la demande.

## 6. Conseils pour les publicités
- Google Ads (recherche) : envoyer chaque annonce vers la page qui correspond (ex. « coffrage mur de fondation Laval » > `/murs-de-fondation/`). Cibler les villes de la zone, ajouter l'extension d'appel, exclure les mots comme « formation », « emploi », « bricolage ».
- Meta : campagne « Prospects » vers `/soumission/`, avec des photos de vrais chantiers. Adresses UTM, par exemple `/soumission/?utm_source=meta&utm_medium=paid&utm_campaign=dalles`.
- Mesurer le coût par soumission, pas les clics.
- Avant de dépenser : tester le formulaire de bout en bout et vérifier qu'un courriel arrive.

## 7. Encore à compléter
Adresse, heures, courriel confirmé, membres APCHQ/RECQ à confirmer, quelques vrais témoignages, texte de confidentialité à faire relire (modèle général, pas un avis juridique).
