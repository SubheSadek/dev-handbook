# 🛠️ Commands & Instructions

Commands, setups and fixes I use in development, written down once so I don't have to look them up again.

---

## 📚 Index

| Category | Note | What it covers |
|---|---|---|
| 💻 Local dev | [ngrok](local-dev/ngrok.md) | Open a local site such as `helpdesk.test` on a public https URL |
| 🌿 Git | [Hotfix from a production tag](git/hotfix-from-production-tag.md) | Release an urgent fix while `main` holds work that isn't ready for production |
| 🖥️ Server | [Move an app to a new domain](server/move-app-to-new-domain.md) | Point a pm2 + nginx app at a new domain with no downtime, then retire the old one |

## 📁 Structure

```text
dev-handbook/
├── README.md        # this page: the index of every note
├── TEMPLATE.md      # starting point for a new note
├── local-dev/       # one folder per category
│   └── ngrok.md     # one file per topic
├── git/
│   └── hotfix-from-production-tag.md
├── server/
│   └── move-app-to-new-domain.md
└── private/         # git-ignored: notes with real hostnames, paths or tokens
```

## ➕ Adding a note

1. Copy [`TEMPLATE.md`](TEMPLATE.md) into a category folder, for example `docker/compose.md`. Create the folder if the category is new.
2. Fill in the sections and delete the ones that don't apply.
3. Add a row to the [Index](#-index), grouped with its category.
