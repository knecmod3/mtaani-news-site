# Mtaani News - Kenyan News Aggregator

[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen)](https://mtaaninews.pages.dev)
[![Deployed on Cloudflare Pages](https://img.shields.io/badge/deployed-Cloudflare%20Pages-orange)](https://pages.cloudflare.com)

## Overview

Mtaani News aggregates news from 85+ Kenyan sources including Daily Nation, The Standard, Citizen Digital, KBC, and diaspora media.

## Features

- 🔄 Auto-refresh every 2 minutes
- 📱 Fully responsive 4-column layout
- 🏷️ Categorized news (Politics, Business, Sports, Technology, Diaspora)
- 🐦 Share on Twitter & Facebook
- 📧 Newsletter subscription (localStorage)
- ⚡ Stale-while-revalidate caching

## Technology Stack

- HTML5 / CSS3 (vanilla, no frameworks)
- JavaScript (ES6+)
- RSS2JSON API for feed fetching
- Cloudflare Pages (hosting)
- LocalStorage for client-side caching

## Performance Metrics

| Metric                   | Value  |
| ------------------------ | ------ |
| First Contentful Paint   | < 0.6s |
| Largest Contentful Paint | < 1.2s |
| Time to Interactive      | < 1.5s |
| Cumulative Layout Shift  | < 0.02 |

## Sources

Mtaani News fetches from 85+ RSS feeds including:

### Kenyan Mainstream Media

- Daily Nation
- The Standard
- Business Daily
- Citizen Digital
- KBC
- Capital FM
- The Star

### International Sources Reporting on Kenya

- BBC News Africa
- Al Jazeera Africa
- Reuters Africa
- France24 Africa

### Diaspora Media

- Diaspora Messenger
- Kenyan Diaspora News
- US Kenyan News
- Kenya London News

### Bloggers & Opinion

- Techweez
- Potentash
- Kenyan Wall Street
- Kahawa Tungu
- And 60+ more

## Deployment

This site is deployed on [Cloudflare Pages](https://pages.cloudflare.com) with:

- Unlimited bandwidth
- Global CDN
- Automatic HTTPS
- Continuous deployment from GitHub

## License

MIT License - Free for anyone to use, modify, and distribute.

## Contact

- Twitter: [@MtaaniNews](https://twitter.com/MtaaniNews)
- Email: contact@mtaaninews.pages.dev

---

_Keeping Kenya informed, one headline at a time._ 🦁
