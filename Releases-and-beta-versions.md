# Releases And Beta Versions

Do not publish to npm, create stable tags, or create GitHub Releases without explicit maintainer authorization.

Release rules:

- PR beta releases use the `beta` npm dist-tag.
- Alpha tag releases use the `alpha` npm dist-tag.
- Stable releases use npm Trusted Publishing when configured.
- `latest` must never be replaced by alpha or beta versions.

Before tagging, `package.json` must already contain the exact target version.

---

# Publications et versions bêta

Ne pas publier sur npm, créer de tag stable ou créer de GitHub Release sans autorisation explicite du mainteneur.

Règles de publication :

- les versions bêta de pull request utilisent le dist-tag npm `beta` ;
- les versions alpha taguées utilisent le dist-tag npm `alpha` ;
- les versions stables utilisent npm Trusted Publishing lorsque configuré ;
- `latest` ne doit jamais être remplacé par une version alpha ou bêta.

Avant de créer un tag, `package.json` doit déjà contenir exactement la version cible.
