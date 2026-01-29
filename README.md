# Geldtracker Legal Pages

Diese Dateien sind für GitHub Pages gedacht und enthalten die rechtlichen Dokumente für die Geldtracker App.

## Setup-Anleitung

### 1. Neues GitHub Repository erstellen

1. Gehe zu https://github.com/new
2. Repository-Name: `geldtracker-legal` (oder ein anderer Name)
3. Visibility: **Public** (erforderlich für GitHub Pages)
4. Klicke "Create repository"

### 2. Dateien hochladen

```bash
cd geldtracker-legal
git init
git add .
git commit -m "Initial legal pages"
git branch -M main
git remote add origin https://github.com/DEIN_USERNAME/geldtracker-legal.git
git push -u origin main
```

### 3. GitHub Pages aktivieren

1. Gehe zu Repository Settings → Pages
2. Source: "Deploy from a branch"
3. Branch: `main` / `/ (root)`
4. Klicke "Save"

### 4. Platzhalter ersetzen

Ersetze in allen HTML-Dateien die gelb markierten Platzhalter:
- `[Dein Name]` / `[Your Name]`
- `[Deine Adresse]` / `[Your Address]`
- `[Deine E-Mail]` / `[Your Email]`

### Resultierende URLs

Nach dem Setup sind deine Seiten erreichbar unter:
- **Startseite:** `https://DEIN_USERNAME.github.io/geldtracker-legal/`
- **Datenschutz (DE):** `https://DEIN_USERNAME.github.io/geldtracker-legal/privacy-policy.html`
- **Privacy (EN):** `https://DEIN_USERNAME.github.io/geldtracker-legal/privacy-policy-en.html`
- **AGB (DE):** `https://DEIN_USERNAME.github.io/geldtracker-legal/terms.html`
- **Terms (EN):** `https://DEIN_USERNAME.github.io/geldtracker-legal/terms-en.html`
- **Impressum:** `https://DEIN_USERNAME.github.io/geldtracker-legal/impressum.html`

## Für App Store Connect

Verwende diese URLs:
- **Privacy Policy URL:** `https://DEIN_USERNAME.github.io/geldtracker-legal/privacy-policy.html`
- **Support URL:** `https://DEIN_USERNAME.github.io/geldtracker-legal/`

## Dateien

| Datei | Beschreibung |
|-------|--------------|
| `index.html` | Startseite (DE) |
| `index-en.html` | Startseite (EN) |
| `privacy-policy.html` | Datenschutzerklärung (DE) |
| `privacy-policy-en.html` | Privacy Policy (EN) |
| `terms.html` | Nutzungsbedingungen (DE) |
| `terms-en.html` | Terms of Service (EN) |
| `impressum.html` | Impressum |
