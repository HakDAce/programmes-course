# Programmes course

Appli (PWA) des programmes d'entraînement course à pied de la famille. Chaque coureur voit uniquement son programme ; le coach voit tout le monde et importe les séances préparées avec Claude.

## Mise en route (une seule fois)

1. **Firebase** : console.firebase.google.com > Ajouter un projet (ex. `programmes-course`), Analytics inutile.
2. **Authentication** > Commencer > activer **E-mail/Mot de passe**.
3. **Firestore Database** > Créer (mode production, région `eur3` ou `europe-west1`).
4. **Règles** : coller `firestore.rules` en remplaçant `COACH_EMAIL` par l'e-mail du coach, puis Publier. L'appli reconnaît le coach grâce à ces règles : l'e-mail n'apparaît pas dans le dépôt public.
5. **Paramètres du projet** > Vos applications > Web (`</>`) > copier la config dans `config.js`.
6. **Authentication** > Paramètres > Domaines autorisés : ajouter `hakdace.github.io`.
7. **GitHub Pages** : Settings > Pages > Deploy from a branch > `main` / root.

## Utilisation

- Chaque proche ouvre l'appli, crée son compte (prénom, e-mail, mot de passe) et apparaît dans la vue coach.
- Le coach choisit le coureur > **Importer des séances** > colle le bloc JSON donné par Claude.
- Le coureur coche ses séances, note son ressenti (1-5) et laisse un mot au coach.
- **+ Ajouter une sortie** : import d'un fichier Garmin (.zip / .fit « fichier d'origine », .tcx, .gpx) ou saisie à la main. La sortie est reliée à la séance du jour (km, durée, allure, FC, D+ réels) ou enregistrée « hors programme ». Le parcours GPS s'affiche sur une carte (OpenStreetMap).

## Format d'import

```json
{
  "coureur": "Prénom",
  "profil": { "nom": "Prénom", "niveau": "débutant" },
  "seances": [
    { "id": "2027-01-05", "date": "2027-01-05", "semaine": "S1 · Découverte", "type": "facile",
      "km": 4, "titre": "Footing", "allure": "6:00-6:30", "cible": "< 140 bpm", "terrain": "Plat",
      "but": "Pourquoi cette séance", "consignes": "Allure où tu peux parler." }
  ],
  "supprimer": ["2027-01-03"]
}
```

`type` : `facile`, `ld`, `fartlek`, `soutenu`, `long`, `trail`. Champs facultatifs : `allure` (sert à estimer la durée), `duree`, `dplus` (m), `terrain`, `but`. Une séance avec un `id` existant est remplacée.

Difficulté ressentie : 1 = facile, 5 = très dur.

## Données Firestore

- `coureurs/{uid}` : nom, niveau, e-mail
- `coureurs/{uid}/seances/{id}` : écrites par le coach
- `coureurs/{uid}/suivi/{id}` : fait, ressenti, note (écrits par le coureur)
