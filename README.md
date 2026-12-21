# BagueEdit Pro — mode d'emploi

Logiciel en un seul fichier (`index.html`) pour générer les bagues de
repérage (Sterlings) à partir de schémas électriques de signalisation ferroviaire, puis exporter le
fichier Excel au format du modèle `Sterlings.xlsx` (imprimante Sterling
M1 Pro 5) ou imprimer directement.

Dernière mise à jour : 21 décembre 2026.

## Démarrage

1. Ouvrez le lien du logiciel, ou le fichier `index.html`, dans un navigateur
   (Chrome, Edge, Firefox…).
   Aucune installation. Une connexion internet est nécessaire pour l'analyse IA
   et pour charger la librairie d'export Excel.
   ⚠️ Ouvrez le fichier téléchargé dans un vrai navigateur : dans un aperçu
   intégré (par exemple l'aperçu d'une messagerie), les appels à Gemini sont
   bloqués (« Failed to fetch »).
2. Pour tester sans clé : menu **Fichier → Démo (folio 2509)** — les 4 lignes
   du folio traité 2509 se chargent — puis **Valider → Excel** pour vérifier
   le fichier produit.

## Sur smartphone

Le logiciel s'adapte au téléphone (860 px et moins) sans changer
l'affichage PC : navigation par onglets **Schéma / Tableau / Assistant**
(un seul panneau à la fois), menus pleine largeur, tableau des Sterlings
en cartes modifiables au doigt, champs en 16 px (pas de zoom automatique
du navigateur). Sur le schéma : un doigt pour tracer la zone ou déplacer,
deux doigts pour zoomer. Après une analyse, l'onglet **Tableau**
s'affiche automatiquement avec le résultat. La clé API et le choix du
modèle ne s'affichent que dans l'onglet **Assistant**, pour laisser
toute la place au schéma et au tableau.

## Obtenir une clé API Gemini

1. Allez sur https://aistudio.google.com/apikey et connectez-vous avec un
   compte Google (le menu **Aide → Obtenir une clé Gemini** du logiciel
   explique aussi la marche à suivre).
2. Cliquez **Create API key** (« Créer une clé API »).
3. Copiez la clé et collez-la dans le champ **Clé API Gemini** en haut à droite
   de BagueEdit Pro. Laissez le modèle par défaut `gemini-3.8-flash`.

⚠️ L'abonnement Gemini grand public (~25 €/mois) ne donne **pas** accès à
l'API : la clé API est séparée et se paie à l'usage. La clé est stockée
uniquement dans votre navigateur (localStorage) et n'est envoyée qu'à Google.
Chaque utilisateur du logiciel met sa propre clé — ne partagez jamais la vôtre.

## Coût estimé

Lire un schéma (image + réponse) coûte de l'ordre de **quelques centimes**
avec `gemini-3.8-flash` (le modèle par défaut). À chaque analyse, le logiciel
envoie aussi trois petites photos de référence des contacts M/R/T : le
surcoût est négligeable. Même des centaines de schémas par mois restent dans
les quelques euros. Un modèle plus économique (`gemini-3.5-flash-lite`) est
sélectionnable en haut à droite. Vérifiez les tarifs en vigueur sur
https://ai.google.dev/pricing — Google propose aussi un niveau gratuit avec
des limites journalières, suffisant pour tester.

## Utilisation

1. **Importer** un ou plusieurs schémas (JPG/PNG, glisser-déposer ou clic).
   Navigation entre schémas avec ◀ ▶.
2. **Se déplacer dans le schéma** : la molette zoome toujours (centré sur le
   curseur), glisser déplace le schéma, pincement tactile pour zoomer,
   boutons +/−, curseur de zoom, **Ajuster**, **Plein écran**.
3. Choisir le mode d'analyse :
   - **Zone** : tracez un rectangle sur la partie à traiter (recommandé pour
     les grands folios : image plus nette, analyse plus fiable et moins chère) ;
   - **Schéma entier** : envoie l'image complète ;
   - **Défiler** : navigation libre dans le schéma (glisser pour déplacer,
     molette pour zoomer).
4. Cliquez **Analyser → Sterlings**. Les lignes s'ajoutent au tableau (on peut
   analyser plusieurs zones/schémas à la suite, tout s'accumule). Un contrôle
   automatique des règles tourne après chaque analyse : les lignes suspectes
   sont surlignées en rouge avec le détail dans l'assistant, sans correction
   automatique. Le même contrôle est disponible à la demande via
   **Outils → Contrôler les lignes (règles)**.
5. **Corrigez** le tableau directement (cellules modifiables, ✕ pour
   supprimer, + Ligne pour ajouter), ou demandez à l'**assistant IA** en
   langage naturel (« supprime la ligne 3 », « ajoute RB.26 / Cb P1-C4C.1/26 »…).
6. Saisissez le **nom du poste** (devient le nom de la feuille Excel), puis
   **Valider → Excel**, ou **Imprimer** pour imprimer directement avec la
   même mise en forme.

## Format de l'export et de l'impression

Reproduit la configuration du fichier modèle `Sterlings.xlsx` : feuille au nom
du poste, titre Calibri 20 gras, une ligne par fil avec les 4 colonnes
(avant/arrière tenant, avant/arrière aboutissant) en Calibri 8 **gras**,
centré, largeurs de colonnes 20,11 / 15,22 / 15,55 / 16,55, lignes de
18 pt (24 px) centrées verticalement, page en paysage, marges à 0. Les
Sterlings sont **toujours en gras**, dans l'export Excel comme dans
l'impression directe, pour rester lisibles sur les bagues. Les indications
très longues sont légèrement réduites plutôt que coupées.

L'impression directe passe par la boîte de dialogue d'impression du
navigateur : elle ne pilote pas la Sterling M1 Pro 5 comme son logiciel
dédié. Si la machine exige le fichier, gardez l'export Excel.

## Règles intégrées

Le prompt envoyé à Gemini contient les Règles V10 (V4 + V9 clarifiées par la
DTS 16a) : **seuls les fils rouges** (ou dans un cadre rouge) donnent des
Sterlings — noir, gris et jaune sont ignorés ; face avant = point local,
face arrière = « Cb NomCâble/numéro » ; miroir uniquement pour les fils
simples d'un même centre ; casse exacte ; NR/HS aux deux extrémités ; terre
BE/Masse pour ZPFU/ZPAU ; fils doublés ; nom d'étage ignoré (K2.RG.26 →
RG.26).

Contacts de relais : **M** = pivot où la lame est attachée (numéro collé,
ex. CC.M4), **R** = point fixe lame posée, **T** = point fixe lame écartée
(ex. R.Pd.63.T1). La lettre M/R/T n'est obligatoire que pour les contacts de
relais ; les autres repères en nom.chiffre (RA.30, SDCP2.1…) sont normaux.
Trois photos annotées de contacts sont intégrées au logiciel et envoyées à
Gemini à chaque analyse comme références visuelles.

Le moteur de règles des anciennes versions Python est porté dans le logiciel
et sert au contrôle automatique des lignes (faces vides, miroir, NR/HS, terre
sans numéro de paire, casse, doublons…). Il contrôle la forme des lignes,
pas le cheminement sur le schéma : il ne remplace pas la relecture.

## Bouton Suggestion (retours des utilisateurs)

Le bouton **« Suggestion et ajout d'un principe ou d'une règle »** (en haut,
à droite du menu Aide) permet à chaque utilisateur de proposer un ajout de
règle, une correction ou de signaler un bug. Le message part par e-mail au développeur, avec le type, le nom (optionnel), la date et un petit contexte
technique (modèle Gemini sélectionné, nombre de lignes du tableau) — jamais
la clé API de l'utilisateur.

Le bouton ouvre un e-mail pré-rempli (objet « Suggestion BagueEdit Pro ») dans le logiciel de messagerie de l'utilisateur, qui n'a plus qu'à l'envoyer.

## Erreurs et limites connues

- Tous les messages d'erreur sont en français, y compris les erreurs de
  l'API Gemini (clé refusée, quota dépassé, modèle introuvable…).
- Si Gemini est surchargé (erreur 503) ou le quota momentanément atteint
  (429), le logiciel relance automatiquement l'analyse (attentes de 5, 15
  puis 30 secondes), puis bascule une fois sur le modèle de secours
  (`gemini-3.5-flash-lite` si vous étiez sur `gemini-3.8-flash`, et
  inversement) avant d'afficher une erreur.
- L'IA peut se tromper sur un repère peu lisible : **vérifiez toujours le
  tableau avant d'imprimer** (les caractères incertains sont marqués « ?? »).
- Export Excel impossible hors-ligne (librairie chargée via CDN) : un message
  clair s'affiche dans ce cas.
- La clé API reste dans le navigateur de chaque utilisateur ; pensez à la
  retirer sur un poste partagé (effacer le champ puis valider).

## Barre de menus et raccourcis

Comme dans un logiciel de bureau, une barre de menus est en haut à gauche :

- **Fichier** : importer des schémas, schéma précédent/suivant, démo
  (folio 2509), exporter vers Excel, imprimer, vider le tableau ;
- **Édition** : ajouter une ligne, supprimer la dernière, trier le tableau,
  rechercher/remplacer dans toutes les cellules, copier le tableau ;
- **Affichage** : modes Zone / Schéma entier / Défiler (coche sur le mode
  actif), zoom, ajuster, plein écran ;
- **Outils** : analyser, envoyer une suggestion, choix du modèle Gemini
  (coche sur le modèle actif), contrôler les lignes (règles) ;
- **Aide** : mode d'emploi intégré, obtenir une clé Gemini (tutoriel),
  raccourcis clavier, à propos (règles V10, DTS 16a).

Raccourcis : `Ctrl+O` importer, `Ctrl+S` exporter, `Ctrl+P` imprimer,
`Ctrl+Entrée` analyser, `Ctrl+H` rechercher/remplacer, `Alt+A` ajouter une
ligne, `Alt+←/→` changer de schéma, `Ctrl++` / `Ctrl+−` zoom, `Ctrl+0`
ajuster, `Ctrl+Maj+F` plein écran, `F1` aide, `Échap` fermer le menu ou la
fenêtre ouverte.
