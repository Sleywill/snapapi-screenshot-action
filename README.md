# SnapAPI Screenshot Action

Capture screenshots, generate PDFs, and extract web data in your GitHub Actions workflows using [SnapAPI](https://snapapi.pics).

## Features
- 📸 Screenshots of any URL or HTML
- 📄 PDF generation
- 📱 Device emulation (iPhone, iPad, desktop...)
- 🌙 Dark mode support
- 🚫 Ad & cookie banner blocking
- 🆓 Free tier: 200 captures/month

## Quick Start

Get a free API key at [snapapi.pics](https://snapapi.pics) (no credit card), add it as `SNAPAPI_KEY` in your repository secrets.

```yaml
- name: Screenshot homepage
  uses: Sleywill/snapapi-screenshot-action@v1
  with:
    api-key: ${{ secrets.SNAPAPI_KEY }}
    url: 'https://your-site.com'
    full-page: 'true'
    output: 'homepage.png'
```

## Use Cases

### Visual regression testing

```yaml
- name: Screenshot before deployment
  uses: Sleywill/snapapi-screenshot-action@v1
  with:
    api-key: ${{ secrets.SNAPAPI_KEY }}
    url: 'https://staging.your-site.com'
    output: 'before.png'

- name: Upload screenshot artifact
  uses: actions/upload-artifact@v4
  with:
    name: screenshots
    path: '*.png'
```

### Screenshot on every PR

```yaml
name: PR Screenshot
on: [pull_request]

jobs:
  screenshot:
    runs-on: ubuntu-latest
    steps:
      - uses: Sleywill/snapapi-screenshot-action@v1
        with:
          api-key: ${{ secrets.SNAPAPI_KEY }}
          url: 'https://${{ github.event.pull_request.head.sha }}.preview.your-site.com'
          full-page: 'true'
          output: 'pr-preview.png'
      - uses: actions/upload-artifact@v4
        with:
          name: pr-screenshot
          path: pr-preview.png
```

### PDF generation

```yaml
- uses: Sleywill/snapapi-screenshot-action@v1
  with:
    api-key: ${{ secrets.SNAPAPI_KEY }}
    url: 'https://your-site.com/report'
    format: 'pdf'
    output: 'report.pdf'
```

### Mobile screenshot

```yaml
- uses: Sleywill/snapapi-screenshot-action@v1
  with:
    api-key: ${{ secrets.SNAPAPI_KEY }}
    url: 'https://your-site.com'
    device: 'iphone-15-pro'
    output: 'mobile.png'
```

## All Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `api-key` | SnapAPI key (required) | - |
| `url` | URL to capture | - |
| `html` | Raw HTML to render | - |
| `format` | `png`, `jpeg`, `webp`, `pdf` | `png` |
| `full-page` | Capture full page | `false` |
| `device` | Device preset | - |
| `dark-mode` | Dark mode | `false` |
| `block-ads` | Block ads | `true` |
| `block-cookie-banners` | Block cookie popups | `true` |
| `width` | Viewport width | `1280` |
| `height` | Viewport height | `800` |
| `output` | Output file path | `screenshot.png` |
| `wait-for` | CSS selector to wait for | - |

## Free Tier

[Sign up free](https://snapapi.pics) — 200 captures/month, no credit card required.

API docs: [snapapi.pics/docs.html](https://snapapi.pics/docs.html)
