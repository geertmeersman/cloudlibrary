<img src="https://github.com/geertmeersman/cloudlibrary/raw/main/custom_components/cloudlibrary/brand/logo.png"
     alt="cloudLibrary"
     align="right"
     style="width: 200px; margin-right: 10px;" />

# cloudLibrary for Home Assistant

A Home Assistant integration to monitor your **cloudLibrary** digital library account.

## Features

- 📚 Current borrowed items
- 📖 Borrowing history
- 🔖 Holds & saved items
- ⭐ Featured items
- 📧 Email settings
- 🔔 Notifications (unread & archived)

---

[![Maintainer](https://img.shields.io/badge/maintainer-Geert%20Meersman-green?style=for-the-badge&logo=github)](https://github.com/geertmeersman)
[![Buy me an Omer](https://img.shields.io/badge/Buy%20me%20an%20Omer-donate-yellow?style=for-the-badge&logo=buymeacoffee)](https://www.buymeacoffee.com/geertmeersman)

[![MIT License](https://img.shields.io/github/license/geertmeersman/cloudlibrary?style=flat-square)](https://github.com/geertmeersman/cloudlibrary/blob/master/LICENSE)
[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5.svg?style=flat-square)](https://github.com/hacs/integration)
[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg?style=flat-square)](https://my.home-assistant.io/redirect/hacs_repository/?owner=geertmeersman&repository=cloudlibrary&category=integration)

[![GitHub Issues](https://img.shields.io/github/issues/geertmeersman/cloudlibrary)](https://github.com/geertmeersman/cloudlibrary/issues)
[![Resolve Time](http://isitmaintained.com/badge/resolution/geertmeersman/cloudlibrary.svg)](http://isitmaintained.com/project/geertmeersman/cloudlibrary)
[![Open Issues](http://isitmaintained.com/badge/open/geertmeersman/cloudlibrary.svg)](http://isitmaintained.com/project/geertmeersman/cloudlibrary)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen.svg)](https://github.com/geertmeersman/cloudlibrary/pulls)

[![Validation Status](https://github.com/geertmeersman/cloudlibrary/actions/workflows/validate.yml/badge.svg)](https://github.com/geertmeersman/cloudlibrary/actions/workflows/validate.yml)
[![Python](https://img.shields.io/badge/Python-FFD43B?logo=python)](https://github.com/geertmeersman/cloudlibrary/search?l=python)
[![Latest Release](https://img.shields.io/github/v/release/geertmeersman/cloudlibrary?logo=github)](https://github.com/geertmeersman/cloudlibrary/releases)
[![Downloads (latest release)](https://img.shields.io/github/downloads/geertmeersman/cloudlibrary/latest/total)](https://github.com/geertmeersman/cloudlibrary/releases/latest)
[![Last Commit](https://img.shields.io/github/last-commit/geertmeersman/cloudlibrary)](https://github.com/geertmeersman/cloudlibrary/commits)

---

## Table of contents

- [cloudLibrary for Home Assistant](#cloudlibrary-for-home-assistant)
  - [Features](#features)
  - [Table of contents](#table-of-contents)
  - [Sensors](#sensors)
  - [Installation](#installation)
    - [Using the Home Assistant Marketplace (recommended)](#using-the-home-assistant-marketplace-recommended)
    - [Manual](#manual)
  - [Configuration](#configuration)
  - [Contributions are welcome!](#contributions-are-welcome)
  - [Troubleshooting](#troubleshooting)
    - [Enable debug logging](#enable-debug-logging)
    - [Disable debug logging and download logs](#disable-debug-logging-and-download-logs)
  - [Lovelace examples](#lovelace-examples)

## Sensors

| Sensor | Description |
|--------|-------------|
| `current` | Current borrowed items (details as attributes) |
| `history` | Borrowing history (details as attributes) |
| `holds` | Active holds (details as attributes) |
| `saved` | Saved items (details as attributes) |
| `featured` | Featured items (details as attributes) |
| `email` | Email notification settings |
| `notifications` | Unread and archived notifications |

## Installation

### Using the [Home Assistant Marketplace](https://www.home-assistant.io/integrations/marketplace/) (recommended)

**Click on this button:**

[![Open your Home Assistant instance and open the repository inside the Home Assistant Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg?style=flat-square)](https://my.home-assistant.io/redirect/hacs_repository/?owner=geertmeersman&repository=cloudlibrary&category=integration)

**or follow these steps:**

1. Simply search for `cloudLibrary` in the Home Assistant Marketplace and install it easily.
2. Restart Home Assistant
3. Go to **Settings > Devices & Services > Integrations** and add `cloudLibrary`.
4. Enter your cloudLibrary credentials.

### Manual Installation

1. Copy the `custom_components/cloudlibrary` directory to `config/custom_components/cloudlibrary` in your Home Assistant setup.
2. Restart Home Assistant.
3. Follow steps 3 and 4 from the Marketplace installation.

---

## Configuration

The integration requires 3 inputs:

- **Barcode**: Your cloudLibrary login barcode
- **PIN**: Your cloudLibrary PIN
- **Library ID**: Found in the URL when logged in: `https://ebook.yourcloudlibrary.com/library/<LIBRARY_ID>/mybooks/current`

---

## Contributions

Contributions are welcome! Please read the [Contribution Guidelines](CONTRIBUTING.md) before submitting a PR.

---

## Troubleshooting

### Enable Debug Logging

1. Go to **Settings > Devices & Services**.
2. Click the three dots for the cloudLibrary integration.
3. Select **Enable Debug Logging**.

![Enable Debug Logging](https://raw.githubusercontent.com/geertmeersman/cloudlibrary/main/images/screenshots/enable-debug-logging.gif)

### Disable Debug Logging & Download Logs

1. Follow the same steps as enabling, but select **Disable Debug Logging**.
2. You will be prompted to download the log file. Please provide this when reporting issues.

![Disable Debug Logging](https://raw.githubusercontent.com/geertmeersman/cloudlibrary/main/images/screenshots/disable-debug-logging.gif)

---

## Lovelace examples

![current-books](https://raw.githubusercontent.com/geertmeersman/cloudlibrary/main/images/screenshots/current_books.png)

<details><summary>Show markdown code</summary>

```yaml
type: markdown
title: Current books
content: >-
  <table> {% for item in
  states.sensor.cloudlibrary_current.attributes.patron_items -%}
      <tr>
          <td width="140">
              <img height="180px" alt="{{ item.title }}" src="{{ item.imageLink }}">
          </td>
          <td valign="top">
              <strong>{{ item.title }}</strong><br>
              {% for author in item.contributors -%}
                  {% if 'name' in author -%}
                      <u>{{ author.name }}</u>&nbsp;
                  {% endif -%}
              {% endfor -%}
              <br><br>
              {% if item.borrowedDate != None -%}
                  Borrowed on <strong>{{ item.borrowedDate }}</strong><br>
              {% endif -%}
              {% if item.returnedDate != None -%}
                  Returned on <strong>{{ item.returnedDate }}</strong><br>
              {% endif -%}
              {% if item.dueDate != None -%}
                  Due on <strong>{{ item.dueDate }}</strong><br>
              {% endif -%}
              {% if item.holdAvailableDate != None -%}
                  Available on <strong>{{ item.holdAvailableDate }}</strong><br>
              {% endif -%}
          </td>
      </tr>
  {% endfor %} </table>
```

</details>
