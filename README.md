# Calendar Lab

**A schedule companion for LATAM Airlines Brasil Captains, on iPhone.**
Calendar Lab reads the iFlightNeo roster from the iPhone calendar and writes a clear version to a separate calendar, with duty limits, standby, Red Eye and rest alerts, plus crew, hotel, AQD reports, holidays, ANAC licences and pay read from OCVT. The roster is processed on the device: no Calendar Lab server, no account, no ads, no tracking.

> This repository hosts the app's **public website and legal documents** only. The app's source code is private.

## Website

| Page | Português | English |
|---|---|---|
| Home | [Início](https://rasjrbr.github.io/Calendar-Lab/) | [Home](https://rasjrbr.github.io/Calendar-Lab/en/) |
| Privacy Policy (LGPD) | [Política de Privacidade](https://rasjrbr.github.io/Calendar-Lab/privacidade.html) | [Privacy Policy](https://rasjrbr.github.io/Calendar-Lab/en/privacy.html) |
| Terms of Use | [Termos de Uso](https://rasjrbr.github.io/Calendar-Lab/termos.html) | [Terms of Use](https://rasjrbr.github.io/Calendar-Lab/en/terms.html) |
| Support | [Suporte](https://rasjrbr.github.io/Calendar-Lab/suporte.html) | [Support](https://rasjrbr.github.io/Calendar-Lab/en/support.html) |

## Contact

Ricardo Riet Correia, publisher · [asdumont@gmail.com](mailto:asdumont@gmail.com)

Please do not open public issues containing personal data (CPF, roster screenshots, crew names). Use email instead.

## Disclaimer

Calendar Lab is an independent app. It is not affiliated with, sponsored by or endorsed by LATAM Airlines, IBS Software (iFlightNeo), ANAC or any other company mentioned. Its calculations are for information only; the official roster and company and ANAC rules always prevail.

---

### Maintaining this site

- Plain static HTML served by GitHub Pages from the `main` branch root. `.nojekyll` turns off Jekyll processing.
- All internal links are relative, so the site works unchanged at `rasjrbr.github.io/Calendar-Lab/` or at a future `calendar-lab.github.io/`. Only the absolute links in this README and in `404.html` (which GitHub serves at any missing path, so it cannot use relative links) would need updating.
- Portuguese pages are at the root and are the governing text. English pages are in `en/`. Keep both in sync and update the "Last updated" date on any legal change.
- The contact email appears in every page. To change it, replace `asdumont@gmail.com` across all files.
