# Daily restaurant check: 2027-01-01

Read each restaurant's own website (no AI). 49 restaurants: 41 sites read, 8 couldn't be read.

**Prices:** every price and happy-hour time we show is still printed word for word at 18 places. The site now says "Verified 2027-01-01".

**Hours:** opening and closing times all found on the page at 38 places.

## Prices or happy-hour times no longer on the restaurant's page

Check these and update src/deals.json:

- **Desire Oyster Bar**: happy hour price
- **New Orleans Creole Cookery**: raw half dozen, chargrilled dozen
- **Mr. Ed's Oyster Bar**: raw half dozen, raw dozen, chargrilled half dozen, chargrilled dozen
- **Red Fish Grill**: raw dozen
- **Boil Seafood House**: happy hour price, happy hour times, raw half dozen, chargrilled half dozen, chargrilled dozen
- **Superior Seafood & Oyster Bar**: happy hour price
- **Monday Restaurant & Bar**: happy hour price
- **The Salted Pearl (St. Roch Market)**: happy hour price, happy hour times

## Pages that changed since the last check

- **Desire Oyster Bar**: [page](https://www.sonesta.com/hotels/la3949-royal-sonesta-new-orleans/dining/desire-oyster-bar)
- **Felix's Lakefront**: [page](https://felixs.com/)
- **New Orleans Creole Cookery**: [page](https://neworleanscreolecookery.com/)
- **Red Fish Grill**: [page](https://www.redfishgrill.com/)
- **Drago's**: [page](https://www.dragosrestaurant.com/hilton-riverside-new-orleans-menu)
- **Trenasse**: [page](https://trenasse.com/)
- **Sidecar Patio & Oyster Bar**: [page](https://sidecarnola.com/)
- **Maria's Oyster & Wine Bar**: [page](https://www.mariasoysterbar.com/)
- **Superior Seafood & Oyster Bar**: [page](https://superiorseafoodnola.com/)
- **Cooter Brown's**: [page](https://www.cooterbrowns.com/)
- **Monday Restaurant & Bar**: [page](https://mondaynola.com/)
- **Neyow's Creole Cafe**: [page](https://www.neworleans.neyows.com/)
- **The Blue Crab**: [page](https://thebluecrabnola.com/)
- **Holywater**: [page](https://crew.fun/holywater-nola)
- **Mosquito Supper Club**: [page](https://mosquitosupperclub.squarespace.com/)
- **Deanie's Seafood**: [page](https://deanies.com/)
- **Seawitch Restaurant & Oyster Bar**: [page](https://seawitch-nola.com/)

## Couldn't read (data left as it was)

- **Otis**: https://otisseafood.com/: page.goto: net::ERR_EMPTY_RESPONSE at https://otisseafood.com/
- **Acme Oyster House**: https://www.acmeoyster.com/: page.goto: net::ERR_EMPTY_RESPONSE at https://www.acmeoyster.com/
- **Basin Seafood & Spirits**: https://basinneworleans.com/: HTTP 404
- **Casamento's**: https://casamentosrestaurant.com/: page.goto: net::ERR_EMPTY_RESPONSE at https://casamentosrestaurant.com/; https://casamentosrestaurant.com/menu/: page.goto: net::ERR_EMPTY_RESPONSE at https://casamentosrestaurant.com/menu/
- **Porgy's Seafood Market**: https://porgysseafood.com/: the site showed a bot check (not bypassed)
- **Coterie Restaurant & Oyster Bar**: https://coterienola.com/: page.goto: net::ERR_CERT_COMMON_NAME_INVALID at https://coterienola.com/
- **Poseidon Oyster & Sushi Bar**: no own website on file
- **New Orleans Marriott lobby bar**: https://www.marriott.com/en-us/hotels/msyla-new-orleans-marriott/overview/: the site showed a bot check (not bypassed)

<details><summary>Hours we show that weren't found on the page (often just written differently)</summary>

- New Orleans Creole Cookery: 21:00
- The Salted Pearl (St. Roch Market): 11:00, 21:00, 22:00

</details>

