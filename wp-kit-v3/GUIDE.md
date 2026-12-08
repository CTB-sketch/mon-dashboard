# Monter la page d'accueil v3 dans WordPress (Elementor gratuit + Fluent Forms)

Environ 1 heure. Fichiers : `1-page-accueil.html` (toute la page), `2-credit-impot-a-activer.html` (à garder pour plus tard), `3-traduction-en.html` + `.csv` (version anglaise), `images/`.

## 1. Images (5 min)
Médias > Ajouter, **ce mois-ci (décembre 2026)**, avec ces noms exacts :
`bruno.jpg`, `visio-eleve.jpg`, `copie-corrigee.jpg`, `logo-badge.png`.
Ouvre une image et vérifie que son adresse se termine par `/wp-content/uploads/2026/12/bruno.jpg`.
Si le mois ou le nom diffère (WordPress ajoute parfois `-1`), corrige les 6 adresses `/wp-content/uploads/2026/12/` dans le fichier 1.

## 2. Formulaire Fluent Forms (15 min)
Fluent Forms > Nouveau formulaire vierge, nommé « Demande de rappel ». Champs, dans cet ordre :

| Champ Fluent Forms | Libellé | Réglage |
|---|---|---|
| Nom (Name) | Votre prénom / Votre nom | prénom et nom obligatoires |
| E-mail | Votre e-mail | obligatoire |
| Téléphone, ou Texte simple s'il est grisé | Votre numéro (avec l'indicatif hors de France) | obligatoire |
| Cases à cocher | Quand préférez-vous être rappelé(e) ? (heure locale) | Midi, Fin d'après-midi, Soir, Week-end |
| Accord RGPD | J'accepte que mes coordonnées soient utilisées pour me recontacter au sujet de ma demande. | obligatoire |
| 6 × Champ caché | — | **Nom d'attribut** (Options avancées) : `niveau`, `profil`, `besoin`, `debut`, `lieu`, `formule` |

Bouton d'envoi : « Être rappelé(e) ».
Paramètres > Notifications e-mail : activer la notification admin vers `contact@coachtonbac.fr`, avec le corps `{all_data}`.
Note le **numéro du formulaire** (shortcode `[fluentform id="…"]`).

## 3. La page (15 min)
1. Pages > Ajouter : « Accueil » > **Modifier avec Elementor**.
2. Roue dentée (réglages de la page) > Mise en page : **Elementor Canvas** (la page a son propre en-tête et pied de page).
3. Glisse un widget **HTML** et colle **tout** le fichier `1-page-accueil.html`.
4. En dessous, glisse un widget **Shortcode** : `[fluentform id="…"]`. Onglet Avancé > Classes CSS : `ctb-slot-form`.
5. En dessous, un autre widget **Shortcode** : `[language-switcher]`. Classes CSS : `ctb-slot-lang`.
   (Le script place lui-même le formulaire dans l'étape 3 et le sélecteur FR | EN dans le pied de page.)
6. Enregistre en **brouillon**, puis Aperçu.
7. Réglages > TranslatePress > onglet **Sélecteur de langues** > **Floating** : décoche « Activer le sélecteur flottant » > Enregistrer les modifications. (Activé par défaut, il ajoute un 2<sup>e</sup> sélecteur en bas à droite, par-dessus le bouton rond du kit.)

## 4. Tester (10 min)
- Clique sur « Réserver un appel découverte » : le formulaire s'ouvre et passe les étapes 1 → 2 → 3.
- Envoie une demande test : l'écran « Merci » s'affiche ; l'e-mail arrive ; dans Fluent Forms > Entrées, les 6 champs cachés sont remplis.
- Teste sur ton téléphone ; teste le FR | EN en bas de page (tu dois rester au même endroit de la page).
- Si l'étape 3 affiche « Formulaire non connecté » : la classe `ctb-slot-form` manque sur le widget Shortcode.

## 5. Avant de publier (obligatoire)
- [ ] Remplacer les **exemples** : « +4 points » (hero), les 3 chiffres, les 3 avis, les 5 parcours d'élèves. Sinon, supprimer ces blocs : publier de faux avis ou de faux chiffres est une pratique commerciale trompeuse.
- [ ] Dates des stages : `[VACANCES CONCERNÉES]`.
- [ ] Liens Instagram / TikTok / LinkedIn (aujourd'hui `#`), titres des 3 derniers articles.
- [ ] Les pages `/mentions-legales/`, `/cgv/`, `/politique-de-confidentialite/` et `/blog/` existent à ces adresses.
- [ ] Réglages > Lecture : page d'accueil = « Accueil ».

## 6. Plus tard
- **Crédit d'impôt** : seulement si tu proposes des cours à domicile (les cours 100 % visio n'y ouvrent pas droit) et une fois la déclaration SAP validée sur NOVA. Colle le fichier 2 dans le widget HTML, juste avant la ligne `<!-- CRÉDIT D'IMPÔT : bloc retiré…`. La question « Où auraient lieu les cours ? », la question de la FAQ et le message de l'étape 3 apparaissent alors d'eux-mêmes (le champ caché `lieu` reste vide d'ici là).
- **Version anglaise** (environ 1 h 30) : ouvre `3-traduction-en.html` dans ton navigateur (mode d'emploi en haut), et en parallèle l'éditeur TranslatePress (barre d'admin > Traduction du site > English). Pour chaque ligne : survole la phrase > crayon > Copier l'anglais > coller dans English > Enregistrer > cocher « Fait ». Les lignes « bloc » se collent telles quelles, balises comprises. Le script passe tout seul en anglais : les étapes et messages du formulaire, les textes des images et le numéro (+33). Le titre SEO et la description ne se traduisent qu'avec TranslatePress Pro. Même liste en tableur : `3-traduction-en.csv`. Les images sont dans `images/`.
  Ce kit a été testé sur un vrai WordPress : WordPress 7.2, Elementor 4.4.3, Fluent Forms 6.2.18, TranslatePress 3.4.2.
- **Polices** : elles sont chargées depuis Google Fonts. Pour le RGPD, mieux vaut les héberger sur ton serveur (à faire ensemble).
