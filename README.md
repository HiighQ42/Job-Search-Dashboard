# Job Search Dashboard

**Kostenlose öffentliche Dashboard-Oberfläche mit privater Bewerbungsdatenbank auf GitHub.**

- **Öffentliche UI:** dieses Repository, ausschließlich `index.html`
- **Private Daten:** [HiighQ42/Job-Search-tracker](https://github.com/HiighQ42/Job-Search-tracker), insbesondere `jobs.csv`
- **Tägliche Jobsuche und Outlook-Synchronisierung:** bestehende ChatGPT-Automatisierung; sie schreibt in das private Repository, nicht in dieses öffentliche.

## Aktivierung

1. [Settings → Pages](https://github.com/HiighQ42/Job-Search-Dashboard/settings/pages) öffnen.
2. Unter **Build and deployment → Source** **GitHub Actions** wählen.
3. [Actions → Deploy public dashboard](https://github.com/HiighQ42/Job-Search-Dashboard/actions/workflows/pages.yml) öffnen und bei Bedarf **Run workflow** ausführen.
4. Nach erfolgreichem Deployment: **https://hiighq42.github.io/Job-Search-Dashboard/** öffnen.
5. [Fine-grained GitHub Token](https://github.com/settings/personal-access-tokens/new) erstellen: **nur** `HiighQ42/Job-Search-tracker`, **Contents: Read and write**, kurze Gültigkeit. Token **nur in der veröffentlichten Dashboard-Seite** eingeben, nicht in GitHub-Dateien, Issues oder Chat.
6. Im Dashboard auf **Verbinden** klicken; private Stellen werden über die GitHub API geladen. Ein Statuswechsel oder eine Notizänderung schreibt direkt in die private `jobs.csv`.

## Sicherheit

GitHub Pages ist öffentlich. Der Deployment-Workflow kopiert **nur index.html** in das veröffentlichte Artefakt. Private CSV-Dateien, E-Mails und Zugangsdaten sind **nicht** Teil dieses Repositories oder der veröffentlichten Website. Der Token wird clientseitig im `sessionStorage` des Browser-Tabs gehalten und direkt an die GitHub API gesendet. Jeder mit Zugriff auf das Gerät bzw. die Browsersitzung könnte den Token nutzen; nutze nur vertrauenswürdige Geräte und widerrufe Tokens bei Verdacht.

**Einschränkung:** Das ist eine statische Browser-Anwendung ohne eigenes Backend. Bei gleichzeitigen Änderungen durch ChatGPT und das Dashboard kann GitHub einen Schreibkonflikt melden. Dann die Seite aktualisieren und die Änderung wiederholen.

## Kosten

GitHub Pages für öffentliche Repositories ist im Rahmen der GitHub-Free-Nutzungsbedingungen kostenlos. Das private Datenrepository bleibt privat.
