<h1 align="center">subfinder-GUI</h1>

<h3 align="center">A simple web-based GUI for subdomain enumeration</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?style=flat-square&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/JavaScript-Frontend-f7df1e?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" />
  <img src="https://img.shields.io/badge/Status-Active-0ea5e9?style=flat-square" alt="Status" />
</p>

## 📜 Overview

**subfinder-GUI** is a graphical front end for subdomain discovery. Instead of running a
command-line tool, you enter a target domain in the browser and the Node.js server returns the
subdomains it finds.

The server combines two sources:

- a DNS `A` record lookup for the supplied domain, and
- the public [HackerTarget hostsearch](https://api.hackertarget.com/hostsearch/) API.

It is lightweight, has no database, and is intended for learners and security practitioners who
want a quick, visual way to enumerate subdomains.

## ✨ Features

- ✅ **Browser-based interface** — no CLI flags or arguments to remember.
- ✅ **Two enumeration sources** — DNS records plus a third-party hostsearch API.
- ✅ **Simple Node.js server** — Express serves the GUI and exposes a single `/enumerate` endpoint.
- ✅ **On-demand results** — submit a domain and view the returned list in the page.
- ✅ **Minimal setup** — a ready-to-run project is bundled in `subfinder-GUI.zip`.

## 🛠️ Tech Stack

- **Backend:** Node.js, Express, Axios
- **DNS lookups:** Node.js built-in `dns` module
- **Frontend:** HTML, CSS, vanilla JavaScript
- **Data source:** HackerTarget hostsearch API

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended) with `npm`
- An internet connection (the third-party lookup is online)

### Installation

Clone the repository:

```bash
git clone https://github.com/aaravshah1311/subfinder-GUI.git
cd subfinder-GUI
```

The runnable project, including its `public/` front end and `package.json`, is bundled in
`subfinder-GUI.zip`. Extract it and install the dependencies:

```bash
# Linux / macOS
unzip subfinder-GUI.zip
cd subdomain-finder
npm install

# Windows (PowerShell)
Expand-Archive .\subfinder-GUI.zip -DestinationPath .
cd subdomain-finder
npm install
```

### Usage

Start the server:

```bash
node app.js
```

Then open **http://localhost:8080** in your browser.

1. Enter the target domain (for example `example.com`).
2. Click **Find Subdomains**.
3. Review the discovered subdomains in the results area.

> The port is defined in `app.js` (`const port = 8080`). Change it there if 8080 is already in use.

## 🖥️ Supported Platforms

| OS          | Support     |
| ----------- | ----------- |
| 🐧 Linux    | Excellent   |
| 🖥️ Windows  | Excellent   |
| 🍏 macOS    | Excellent   |
| 📱 Android  | Not supported |

## ⚠️ Common Issues & Solutions

| Issue                     | Cause                              | Solution                                          |
| ------------------------- | ---------------------------------- | ------------------------------------------------- |
| ❌ "No subdomains found"  | The domain has no discoverable records | Try a different, larger domain                 |
| 🔄 "Server not running"   | Node.js is not installed           | Install Node.js and rerun `node app.js`           |
| 🚫 "Port already in use"  | Another service is using port 8080 | Change the port in `app.js` and restart           |
| 📭 API returns nothing    | Third-party API rate limit/outage  | Wait and retry; DNS results may still be returned |

## ❗ Disclaimer

⚠️ This tool is for ethical hacking and security research only. Only enumerate domains you own or
have explicit permission to test. Unauthorized scanning may violate laws and terms of service. Use
responsibly.

## 🤝 Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and follow the
[Code of Conduct](CODE_OF_CONDUCT.md).

## 📄 License

Released under the [MIT License](LICENSE).

## 👤 Author

**Aarav Shah**

- GitHub: [@aaravshah1311](https://github.com/aaravshah1311)
