# Werkmap — Germany company atlas

A fun project for exploring German companies, startups, research, education, and jobs by federal state. Built as a vanilla HTML, CSS, and JavaScript prototype. Open `index.html` while online; the interactive state map loads simplified GeoJSON.

- The atlas currently contains a curated list of 211 employer and organization entries across all 16 federal states, including 34 labeled startups. It includes all 40 DAX constituents in the composition current through the December 2026 review, plus a broader selection of IT, AI, robotics, mechatronics, startups, universities, research institutes, and hospitals; it is not an exhaustive business register. A few employers with multiple locations have more than one entry.
- Click a federal state to open its company list; click a company to view its profile, career link, news and company note. City chips filter the companies shown for that state.
- Opening links go to the employer's official careers portal. The site does not scrape or guarantee that a specific vacancy is open at that moment.
- Category animation videos and homepage logo are local assets in `animation/`. Robotics uses the robot arm, medical uses the heart, research uses the scientist, education uses the coding animation, and other sectors use the closest matching local animation. Videos play only after choosing a state.
- Latest news is requested from Google News RSS through RSS2JSON using JSON fetch (not executable JSONP). Requests are throttled and cached locally for 24 hours. CORS or rate limits can prevent news from loading; the profile then says “No news available right now.”
- Interest counters are stored locally on this device. Funding/company notes are reference snapshots, not a verified live feed.

## Company list sources

The list is manually curated and includes IT/software firms and smaller startups alongside established employers. Startup entries are labeled in the state company pane. To expand it responsibly, use directories as discovery sources, then check the company location and career URL against the employer's official site:

- [Germany Industry Map by Robonn](https://github.com/robonn-club/industry-map) is an open, MIT-licensed map describing a manually checked cross-state set of companies and research institutes.
- Recent additions include small and mid-sized employers discovered through the Germany Industry Map, regional startup ecosystem directories, and company announcements. Locations and job links were checked against company pages; openings can change, so the linked employer page is the current source.
- Current regional sources include the [Bitkom Länderindex 2026](https://www.bitkom.org/Laenderindex/2026), which reports startup formations across all 16 states, and [Germany Trade & Invest's 2025 startup overview](https://www.gtai.de/en/invest/2025-marked-impressive-leap-in-german-start-ups-1968774). These are discovery and ecosystem sources, not an exhaustive company register.
- [Startupdetector](https://www.startupdetector.de/) tracks German startups from company register data and is useful for discovering newer firms.
- The DAX coverage is based on the 40-company composition effective 22 June 2026. STOXX's [December 3, 2026 review announcement](https://stoxx.com/stoxx-announces-scheduled-adjustments-to-dax-blue-chip-indices-dec-3-2026/) states that there are no DAX adjustments in the review effective December 21, 2026. See also the [DAX roster and review notes](https://stockbok.com/funds/dax-40/) and [official STOXX DAX overview](https://stoxx.com/index/dax/). Constituents can change in future reviews.
- [Germany Trade & Invest: federal states](https://www.gtai.de/en/invest/business-location-germany/federal-states) and local IHK / economic development directories help find established regional employers, including smaller firms.
- The company's own imprint, location pages, and careers portal are the final checks for address and openings.
- Added small IT and startup employers using their own career pages, including [Parloa](https://www.parloa.com/company/careers/), [Wandelbots](https://wandelbots.jobs.personio.com/), [DIGIMONDO](https://www.digimondo.com/en/careers), [connic](https://connic.co/careers), [DATATRONiQ](https://datatroniq.com/en/career/), [Think Ahead](https://think-ahead.tech/en/careers), [Portalliz](https://portalliz.com/careers), [Wingcopter](https://wingcopter.com/career/), [getquin](https://getquin.jobs.personio.com/), [DISQU](https://www.disqu.de/en/jobs/), [Olive Robotics](https://olive-robotics.com/company/career/), and [Logicc](https://logicc.jobs.personio.com/?language=en).
- The 2026 DAX completion and new technology-company entries link to employer career portals, including [Fresenius Medical Care](https://jobs.freseniusmedicalcare.com/jobs?filter%5Bcountry%5D%5B0%5D=Germany), [QIAGEN](https://www.qiagen.com/en-gb/careers), [Brenntag](https://corporate.brenntag.com/de/karriere/), [KUKA](https://www.kuka.com/en-us/company/careers/vacancies), [Festo](https://jobs.festo.com/), [Beckhoff](https://www.beckhoff.com/en-en/company/job-opportunities/), [WITTENSTEIN](https://www.wittenstein-group.com/de-de/karriere/stellenangebote), [IONOS](https://jobs.ionos.de/career/all-jobs), [TeamViewer](https://jobs.jobvite.com/teamviewer-gmbh/jobs), and [Schwarz Digits](https://schwarz-digits.de/en/career/). Career links open the employers' job portals; specific vacancies can change.

The atlas is a curated selection, not an exhaustive official company register. The career audit in `career-link-audit.csv` covers the original 134 distinct employer URLs checked on 2026-12-11: 121 responded successfully, 8 blocked automated requests, 4 were unreachable, and 1 returned HTTP 400. The career destinations added in this expansion link to employer career pages or job portals, but have not been included in that bulk HTTP audit CSV. Blocked/unreachable in the original audit means the check could not verify the page, not that it is invalid. News requests are made only when a company profile is opened, and cached for 24 hours.

Map data credit: simplified German state-boundary GeoJSON from [isellsoap/deutschlandGeoJSON](https://github.com/isellsoap/deutschlandGeoJSON), Unlicense. The map requires an internet connection to load that file.

The home bar also offers persistent light/dark mode and English/Deutsch UI language settings. Contact link: vishnubenoit@gmail.com.

## Security and public release

- This is a static client-side prototype with no login, backend, or API secret. Browser-only preferences, news cache, and interest counters use local storage.
- News responses are treated as untrusted text; links must use HTTPS. The page no longer executes a third-party JSONP script.
- Vercel response headers and a restrictive Content Security Policy are configured in `vercel.json`; verify equivalent headers if using another host.
- Direct news-provider requests may fail because of CORS or rate limits; reliable public news needs a same-origin serverless proxy.
- No license is included. Before publishing, verify you may redistribute the animation assets and choose a license if you want others to reuse the source.
- The email address is intentionally displayed in the site and may receive spam. External font, map-data, and news requests expose visitors' IP address and basic request metadata to those providers.
- A static scan found no API keys or credential patterns in the project files. The local Git repository has no commits or remotes, so there is no commit history to inspect yet.
