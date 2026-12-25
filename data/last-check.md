# Daily restaurant check: 2026-12-25

Read each restaurant's own website (no AI). 49 restaurants: 44 sites read, 5 couldn't be read.

**Prices:** every price and happy-hour time we show is still printed word for word at 18 places. The site now says "Verified 2026-12-25".

**Hours:** opening and closing times all found on the page at 38 places.

## Prices or happy-hour times no longer on the restaurant's page

Check these and update src/deals.json:

- **Otis**: happy hour price, happy hour times
- **Mr. Ed's Oyster Bar**: raw half dozen, raw dozen, chargrilled half dozen, chargrilled dozen
- **Desire Oyster Bar**: happy hour price
- **New Orleans Creole Cookery**: raw half dozen, chargrilled dozen
- **Red Fish Grill**: raw dozen
- **Drago's**: raw dozen, chargrilled dozen
- **Boil Seafood House**: happy hour price, happy hour times, raw half dozen, chargrilled half dozen, chargrilled dozen
- **Superior Seafood & Oyster Bar**: happy hour price
- **The Salted Pearl (St. Roch Market)**: happy hour price, happy hour times

## Pages that changed since the last check

- **Otis**: [page](https://otisseafood.com/.well-known/sgcaptcha/?r=%2F&y=ipr:20.169.76.187:1798230207.745)
- **Acme Oyster House**: [page](https://www.acmeoyster.com/.well-known/sgcaptcha/?r=%2F&y=ipr:20.169.76.187:1798230208.680)
- **Bourbon House**: [page](https://www.bourbonhouse.com/)
- **Desire Oyster Bar**: [page](https://www.sonesta.com/hotels/la3949-royal-sonesta-new-orleans/dining/desire-oyster-bar)
- **Red Fish Grill**: [page](https://www.redfishgrill.com/)
- **Drago's**: [page](https://www.dragosrestaurant.com/)
- **Sidecar Patio & Oyster Bar**: [page](https://sidecarnola.com/)
- **Casamento's**: [page](https://casamentosrestaurant.com/.well-known/sgcaptcha/?r=%2F&y=ipr:20.169.76.187:1798230326.497)
- **Monday Restaurant & Bar**: [page](https://mondaynola.com/)
- **Neyow's Creole Cafe**: [page](https://www.neworleans.neyows.com/)
- **The Blue Crab**: [page](https://thebluecrabnola.com/)
- **Holywater**: [page](https://crew.fun/holywater-nola)
- **Mosquito Supper Club**: [page](https://mosquitosupperclub.squarespace.com/)
- **Seawitch Restaurant & Oyster Bar**: [page](https://seawitch-nola.com/)

## Couldn't read (data left as it was)

- **Basin Seafood & Spirits**: https://basinneworleans.com/: HTTP 404
- **Porgy's Seafood Market**: https://porgysseafood.com/: the site showed a bot check (not bypassed)
- **Coterie Restaurant & Oyster Bar**: https://coterienola.com/: page.goto: net::ERR_CERT_COMMON_NAME_INVALID at https://coterienola.com/
- **Poseidon Oyster & Sushi Bar**: no own website on file
- **New Orleans Marriott lobby bar**: https://www.marriott.com/en-us/hotels/msyla-new-orleans-marriott/overview/: the site showed a bot check (not bypassed)

<details><summary>Hours we show that weren't found on the page (often just written differently)</summary>

- Otis: 11:00, 21:30, 22:00
- Acme Oyster House: 11:00, 22:00
- New Orleans Creole Cookery: 21:00
- Casamento's: 16:30, 20:30, 11:00, 14:00, 17:30, 21:00
- The Salted Pearl (St. Roch Market): 11:00, 21:00, 22:00

</details>

