# Bali waste futures

An independent research prototype on what happens to Bali's uncollected household waste during the transition away from the Suwung dumpsite, and what it means for air quality, rivers and children's respiratory health in Denpasar and Badung.

*Versi Bahasa Indonesia: buka `id.html`. Prototipe riset independen tentang nasib sampah Bali yang tidak terangkut selama transisi dari TPA Suwung, dan dampaknya bagi kualitas udara, sungai dan kesehatan pernapasan anak di Denpasar dan Badung.*

## What the site does

- Projects child pneumonia cases linked to waste burning, plastic reaching rivers, PM2.5 and costs for 2026–2035 under different waste collection paths.
- Lets visitors change the assumptions that have not yet been measured in Bali: the share of uncollected waste that is burned or reaches rivers, how much smoke people breathe in, and when the waste-to-energy plant opens.
- Compares interim options (composting, more collection, waste-to-energy) on cost and on what else each one does.
- Shows live air quality readings from public monitors in Bali.

All figures are illustrative projections built from published data and stated assumptions. They are not forecasts or official figures. Results are shown as ranges, and deaths are deliberately left out because the uncertainty is too wide for a single public number.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The site in English |
| `id.html` | The site in Bahasa Indonesia |
| `config.js` | Settings: the AQICN token for live air readings and an optional contact email |

The site is plain HTML, CSS and JavaScript with no build step. It loads two fonts from Google Fonts and nothing else.

## Running it

- **On your computer:** open `index.html` in a browser.
- **On GitHub Pages:** in the repository's Settings → Pages, publish from the main branch, root folder.

## Live air readings

The air panel calls the [World Air Quality Index Project](https://aqicn.org/) API from the visitor's browser. Add a token in `config.js`:

```js
window.AQICN_TOKEN = "your-token";
```

The token is visible in the page source, which is how AQICN tokens are designed to be used. Readings are shown live and never stored, as AQICN's terms require. Credit: World Air Quality Index Project and the originating monitoring agencies.

## Method and sources

The model and its formulas are described in the "How this is calculated" section of the site, with links to every source. In short: uncollected waste comes from population, waste per person and collection coverage; PM2.5 from the US EPA SWEET open-burning factor; exposure from published urban intake fractions; child pneumonia from the Mehta et al. (2013) dose-response estimate applied to the SKI 2023 national health survey baseline; and river plastic from the Bali Partnership (2019) study.

## Corrections

Corrections and better data are welcome. Please open an issue in this repository.

## Independence

This is an independent research prototype. It is not affiliated with the Government of Indonesia, the Province of Bali, or any other institution.

## License

- Code (HTML, CSS, JavaScript): MIT License, see `LICENSE`.
- Text, figures and model outputs: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
- Third-party data remain under their own terms, including SIPSN, SKI 2023, US EPA SWEET and AQICN live data.
