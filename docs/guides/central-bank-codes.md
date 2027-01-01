# Central bank codes

Every central bank table in the API has a short code. Use it in the URL, or pass it to an SDK. This page lists the code, the currency and the usual update time for each one.

```bash
curl "https://allratestoday.com/api/v1/central-bank/ecb/latest" \
  -H "Authorization: Bearer art_live_your_key"
```

With the JavaScript package the same code goes in as the first argument:

```ts
await cb.latest('ecb', { source: 'USD', target: 'EUR' });
```

How to read the tables:

- **Currency** is the home currency of the table.
- **Updated** is the usual time in UTC when a new table appears in the API. Most central banks skip weekends and local holidays, so check `rate_date` in the response. A dash means there is no fixed time.
- **Package** is the npm package for that one bank. Where there is none, use [`@allratestoday/central-bank`](../sdk/central-bank-javascript.md) with the code.
- The bank name opens its page, with the latest table, history and examples.

Tax and customs authorities have their own [list of codes](https://allratestoday.com/tax-authority-rates-api/).

## Europe

| Central bank | Country | Currency | Code | Updated (UTC) | Package |
|---|---|---|---|---|---|
| [Bank of Albania](https://allratestoday.com/central-bank-rates-api/boa/) | Albania | ALL | `boa` | Daily, 12:15 | [`bank-of-albania-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-of-albania-exchange-rate) |
| [National Bank of the Republic of Belarus](https://allratestoday.com/central-bank-rates-api/nbrb/) | Belarus | BYN | `nbrb` | Daily, 11:16 | [`nbrb-exchange-rate`](https://www.npmjs.com/package/@allratestoday/nbrb-exchange-rate) |
| [Central Bank of Bosnia and Herzegovina](https://allratestoday.com/central-bank-rates-api/cbbh/) | Bosnia and Herzegovina | BAM | `cbbh` | Daily, 07:08 | [`cbbh-exchange-rate`](https://www.npmjs.com/package/@allratestoday/cbbh-exchange-rate) |
| [Bulgarian National Bank](https://allratestoday.com/central-bank-rates-api/bnb/) | Bulgaria | EUR | `bnb` | Daily, 14:16 | [`bnb-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bnb-exchange-rate) |
| [Czech National Bank](https://allratestoday.com/central-bank-rates-api/cnb/) | Czech Republic | CZK | `cnb` | Daily, 14:08 | [`czech-national-bank-exchange-rate`](https://www.npmjs.com/package/@allratestoday/czech-national-bank-exchange-rate) |
| [Danmarks Nationalbank](https://allratestoday.com/central-bank-rates-api/dnb/) | Denmark | DKK | `dnb` | Daily, 14:16 | [`danmarks-nationalbank-exchange-rate`](https://www.npmjs.com/package/@allratestoday/danmarks-nationalbank-exchange-rate) |
| [European Central Bank](https://allratestoday.com/central-bank-rates-api/ecb/) | Eurozone | EUR | `ecb` | Daily, 14:07 | [`ecb-exchange-rate`](https://www.npmjs.com/package/@allratestoday/ecb-exchange-rate) |
| [Deutsche Bundesbank](https://allratestoday.com/central-bank-rates-api/bundesbank/) | Germany | EUR | `bundesbank` | Daily, – | – |
| [Magyar Nemzeti Bank](https://allratestoday.com/central-bank-rates-api/mnb/) | Hungary | HUF | `mnb` | Daily, 09:09 | [`magyar-nemzeti-bank-exchange-rate`](https://www.npmjs.com/package/@allratestoday/magyar-nemzeti-bank-exchange-rate) |
| [Central Bank of Iceland](https://allratestoday.com/central-bank-rates-api/cbi/) | Iceland | ISK | `cbi` | Daily, 16:15 | [`central-bank-of-iceland-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-iceland-exchange-rate) |
| [Banca d'Italia](https://allratestoday.com/central-bank-rates-api/bdi/) | Italy | EUR | `bdi` | Daily, 15:15 | [`bdi-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bdi-exchange-rate) |
| [Bank of Lithuania](https://allratestoday.com/central-bank-rates-api/lb/) | Lithuania | EUR | `lb` | Daily, 12:18 | [`bank-of-lithuania-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-of-lithuania-exchange-rate) |
| [National Bank of Moldova](https://allratestoday.com/central-bank-rates-api/nbm/) | Moldova | MDL | `nbm` | Daily, 02:09 | [`nbm-exchange-rate`](https://www.npmjs.com/package/@allratestoday/nbm-exchange-rate) |
| [National Bank of North Macedonia](https://allratestoday.com/central-bank-rates-api/nbrm/) | North Macedonia | MKD | `nbrm` | Daily, 02:09 | [`nbrm-exchange-rate`](https://www.npmjs.com/package/@allratestoday/nbrm-exchange-rate) |
| [Norges Bank](https://allratestoday.com/central-bank-rates-api/norges/) | Norway | NOK | `norges` | Daily, 14:08 | [`norges-bank-exchange-rate`](https://www.npmjs.com/package/@allratestoday/norges-bank-exchange-rate) |
| [Narodowy Bank Polski](https://allratestoday.com/central-bank-rates-api/nbp/) | Poland | PLN | `nbp` | Daily, 11:07 | [`nbp-exchange-rate`](https://www.npmjs.com/package/@allratestoday/nbp-exchange-rate) |
| [National Bank of Romania](https://allratestoday.com/central-bank-rates-api/bnr/) | Romania | RON | `bnr` | Daily, 10:08 | [`bnr-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bnr-exchange-rate) |
| [Bank of Russia](https://allratestoday.com/central-bank-rates-api/cbr/) | Russia | RUB | `cbr` | Daily, 14:14 | [`cbr-exchange-rate`](https://www.npmjs.com/package/@allratestoday/cbr-exchange-rate) |
| [National Bank of Serbia](https://allratestoday.com/central-bank-rates-api/nbs/) | Serbia | RSD | `nbs` | Daily, 06:09 | [`national-bank-of-serbia-exchange-rate`](https://www.npmjs.com/package/@allratestoday/national-bank-of-serbia-exchange-rate) |
| [Banco de España](https://allratestoday.com/central-bank-rates-api/bde/) | Spain | EUR | `bde` | Daily, – | – |
| [Sveriges Riksbank](https://allratestoday.com/central-bank-rates-api/riksbank/) | Sweden | SEK | `riksbank` | Daily, 16:14 | [`riksbank-exchange-rate`](https://www.npmjs.com/package/@allratestoday/riksbank-exchange-rate) |
| [Swiss National Bank](https://allratestoday.com/central-bank-rates-api/snb/) | Switzerland | CHF | `snb` | Daily, 12:14 | [`snb-exchange-rate`](https://www.npmjs.com/package/@allratestoday/snb-exchange-rate) |
| [Central Bank of Türkiye](https://allratestoday.com/central-bank-rates-api/tcmb/) | Türkiye | TRY | `tcmb` | Daily, 13:14 | [`tcmb-exchange-rate`](https://www.npmjs.com/package/@allratestoday/tcmb-exchange-rate) |
| [National Bank of Ukraine](https://allratestoday.com/central-bank-rates-api/nbu/) | Ukraine | UAH | `nbu` | Daily, 13:15 | [`nbu-exchange-rate`](https://www.npmjs.com/package/@allratestoday/nbu-exchange-rate) |
| [Bank of England](https://allratestoday.com/central-bank-rates-api/boe/) | United Kingdom | GBP | `boe` | Daily, 06:48 | [`boe-exchange-rate`](https://www.npmjs.com/package/@allratestoday/boe-exchange-rate) |

## Americas

| Central bank | Country | Currency | Code | Updated (UTC) | Package |
|---|---|---|---|---|---|
| [Central Bank of Argentina](https://allratestoday.com/central-bank-rates-api/bcra/) | Argentina | ARS | `bcra` | Daily, 22:08 | [`bcra-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bcra-exchange-rate) |
| [Central Bank of Barbados](https://allratestoday.com/central-bank-rates-api/cbbd/) | Barbados | BBD | `cbbd` | Daily, 12:18 | [`central-bank-of-barbados-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-barbados-exchange-rate) |
| [Central Bank of Belize](https://allratestoday.com/central-bank-rates-api/cbbz/) | Belize | BZD | `cbbz` | Daily, 15:17 | [`central-bank-of-belize-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-belize-exchange-rate) |
| [Banco Central de Bolivia](https://allratestoday.com/central-bank-rates-api/bcbol/) | Bolivia | BOB | `bcbol` | Daily, 20:22 | [`banco-central-de-bolivia-exchange-rate`](https://www.npmjs.com/package/@allratestoday/banco-central-de-bolivia-exchange-rate) |
| [Banco Central do Brasil (PTAX)](https://allratestoday.com/central-bank-rates-api/bcb/) | Brazil | BRL | `bcb` | Daily, 17:08 | [`bcb-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bcb-exchange-rate) |
| [Bank of Canada](https://allratestoday.com/central-bank-rates-api/boc/) | Canada | CAD | `boc` | Daily, 21:07 | [`boc-exchange-rate`](https://www.npmjs.com/package/@allratestoday/boc-exchange-rate) |
| [Central Bank of Chile](https://allratestoday.com/central-bank-rates-api/bcch/) | Chile | CLP | `bcch` | Daily, 21:09 | [`central-bank-of-chile-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-chile-exchange-rate) |
| [Superintendencia Financiera de Colombia](https://allratestoday.com/central-bank-rates-api/sfc/) | Colombia | COP | `sfc` | Daily, 00:08 | [`colombia-trm-exchange-rate`](https://www.npmjs.com/package/@allratestoday/colombia-trm-exchange-rate) |
| [Banco Central de Costa Rica](https://allratestoday.com/central-bank-rates-api/bccr/) | Costa Rica | CRC | `bccr` | Daily, 20:49 | [`bccr-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bccr-exchange-rate) |
| [Banco Central de Cuba](https://allratestoday.com/central-bank-rates-api/bccu/) | Cuba | CUP | `bccu` | Daily, 03:11 | [`banco-central-de-cuba-exchange-rate`](https://www.npmjs.com/package/@allratestoday/banco-central-de-cuba-exchange-rate) |
| [Banco Central de la República Dominicana](https://allratestoday.com/central-bank-rates-api/bcrd/) | Dominican Republic | DOP | `bcrd` | Daily, 22:09 | [`bcrd-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bcrd-exchange-rate) |
| [Eastern Caribbean Central Bank](https://allratestoday.com/central-bank-rates-api/eccb/) | Eastern Caribbean | XCD | `eccb` | Daily, – | [`eastern-caribbean-central-bank-exchange-rate`](https://www.npmjs.com/package/@allratestoday/eastern-caribbean-central-bank-exchange-rate) |
| [Banco de Guatemala](https://allratestoday.com/central-bank-rates-api/banguat/) | Guatemala | GTQ | `banguat` | Daily, 06:08 | [`banguat-exchange-rate`](https://www.npmjs.com/package/@allratestoday/banguat-exchange-rate) |
| [Bank of Guyana](https://allratestoday.com/central-bank-rates-api/bogy/) | Guyana | GYD | `bogy` | Daily, – | [`bank-of-guyana-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-of-guyana-exchange-rate) |
| [Banque de la République d'Haïti](https://allratestoday.com/central-bank-rates-api/brh/) | Haiti | HTG | `brh` | Daily, 14:18 | [`brh-exchange-rate`](https://www.npmjs.com/package/@allratestoday/brh-exchange-rate) |
| [Banco Central de Honduras](https://allratestoday.com/central-bank-rates-api/bch/) | Honduras | HNL | `bch` | Daily, 06:09 | [`bch-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bch-exchange-rate) |
| [Bank of Jamaica](https://allratestoday.com/central-bank-rates-api/bojm/) | Jamaica | JMD | `bojm` | Daily, 17:11 | [`bank-of-jamaica-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-of-jamaica-exchange-rate) |
| [Banco de México](https://allratestoday.com/central-bank-rates-api/banxico/) | Mexico | MXN | `banxico` | Daily, 21:08 | [`banxico-exchange-rate`](https://www.npmjs.com/package/@allratestoday/banxico-exchange-rate) |
| [Banco Central de Nicaragua](https://allratestoday.com/central-bank-rates-api/bcn/) | Nicaragua | NIO | `bcn` | Daily, 19:03 | [`bcn-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bcn-exchange-rate) |
| [Banco Central del Paraguay](https://allratestoday.com/central-bank-rates-api/bcp/) | Paraguay | PYG | `bcp` | Daily, 21:08 | [`bcp-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bcp-exchange-rate) |
| [Central Reserve Bank of Peru](https://allratestoday.com/central-bank-rates-api/bcrp/) | Peru | PEN | `bcrp` | Daily, 10:08 | [`bcrp-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bcrp-exchange-rate) |
| [Central Bank of Suriname](https://allratestoday.com/central-bank-rates-api/cbvs/) | Suriname | SRD | `cbvs` | Daily, – | [`central-bank-of-suriname-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-suriname-exchange-rate) |
| [Central Bank of The Bahamas](https://allratestoday.com/central-bank-rates-api/cbob/) | The Bahamas | BSD | `cbob` | Daily, – | [`central-bank-of-the-bahamas-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-the-bahamas-exchange-rate) |
| [Central Bank of Trinidad and Tobago](https://allratestoday.com/central-bank-rates-api/cbtt/) | Trinidad and Tobago | TTD | `cbtt` | Daily, 21:10 | [`cbtt-exchange-rate`](https://www.npmjs.com/package/@allratestoday/cbtt-exchange-rate) |
| [US Federal Reserve (H.10)](https://allratestoday.com/central-bank-rates-api/fed/) | United States | USD | `fed` | Weekly, 10:07 | [`fed-exchange-rate`](https://www.npmjs.com/package/@allratestoday/fed-exchange-rate) |
| [Central Bank of Uruguay](https://allratestoday.com/central-bank-rates-api/bcu/) | Uruguay | UYU | `bcu` | Daily, 20:09 | [`bcu-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bcu-exchange-rate) |
| [Central Bank of Venezuela](https://allratestoday.com/central-bank-rates-api/bcv/) | Venezuela | VES | `bcv` | Daily, 02:37 | [`central-bank-of-venezuela-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-venezuela-exchange-rate) |

## Asia

| Central bank | Country | Currency | Code | Updated (UTC) | Package |
|---|---|---|---|---|---|
| [Da Afghanistan Bank](https://allratestoday.com/central-bank-rates-api/dab/) | Afghanistan | AFN | `dab` | Daily, – | – |
| [Central Bank of Armenia](https://allratestoday.com/central-bank-rates-api/cba/) | Armenia | AMD | `cba` | Daily, 12:17 | [`cba-exchange-rate`](https://www.npmjs.com/package/@allratestoday/cba-exchange-rate) |
| [Central Bank of Azerbaijan](https://allratestoday.com/central-bank-rates-api/cbar/) | Azerbaijan | AZN | `cbar` | Daily, 09:08 | [`cbar-exchange-rate`](https://www.npmjs.com/package/@allratestoday/cbar-exchange-rate) |
| [Bangladesh Bank](https://allratestoday.com/central-bank-rates-api/bb/) | Bangladesh | BDT | `bb` | Daily, 21:12 | [`bangladesh-bank-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bangladesh-bank-exchange-rate) |
| [Royal Monetary Authority of Bhutan](https://allratestoday.com/central-bank-rates-api/rma/) | Bhutan | BTN | `rma` | Daily, 13:06 | [`rma-bhutan-exchange-rate`](https://www.npmjs.com/package/@allratestoday/rma-bhutan-exchange-rate) |
| [National Bank of Cambodia](https://allratestoday.com/central-bank-rates-api/nbc/) | Cambodia | KHR | `nbc` | Daily, 10:09 | [`nbc-cambodia-exchange-rate`](https://www.npmjs.com/package/@allratestoday/nbc-cambodia-exchange-rate) |
| [People's Bank of China (CFETS)](https://allratestoday.com/central-bank-rates-api/pboc/) | China | CNY | `pboc` | Daily, 02:07 | [`pboc-exchange-rate`](https://www.npmjs.com/package/@allratestoday/pboc-exchange-rate) |
| [State Administration of Foreign Exchange (SAFE)](https://allratestoday.com/central-bank-rates-api/safe/) | China | USD | `safe` | Monthly | – |
| [National Bank of Georgia](https://allratestoday.com/central-bank-rates-api/nbg/) | Georgia | GEL | `nbg` | Daily, 14:16 | [`nbg-exchange-rate`](https://www.npmjs.com/package/@allratestoday/nbg-exchange-rate) |
| [Hong Kong Association of Banks (HKAB)](https://allratestoday.com/central-bank-rates-api/hkab/) | Hong Kong | HKD | `hkab` | Daily, – | [`hkab-exchange-rate`](https://www.npmjs.com/package/@allratestoday/hkab-exchange-rate) |
| [Hong Kong Monetary Authority](https://allratestoday.com/central-bank-rates-api/hkma/) | Hong Kong | HKD | `hkma` | Monthly | [`hkma-exchange-rate`](https://www.npmjs.com/package/@allratestoday/hkma-exchange-rate) |
| [Reserve Bank of India](https://allratestoday.com/central-bank-rates-api/rbi/) | India | INR | `rbi` | Daily, 09:08 | [`rbi-exchange-rate`](https://www.npmjs.com/package/@allratestoday/rbi-exchange-rate) |
| [Bank Indonesia](https://allratestoday.com/central-bank-rates-api/bi/) | Indonesia | IDR | `bi` | Daily, 04:08 | [`bank-indonesia-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-indonesia-exchange-rate) |
| [Bank of Japan](https://allratestoday.com/central-bank-rates-api/boj/) | Japan | JPY | `boj` | Daily, 10:08 | [`boj-exchange-rate`](https://www.npmjs.com/package/@allratestoday/boj-exchange-rate) |
| [National Bank of Kazakhstan](https://allratestoday.com/central-bank-rates-api/nbk/) | Kazakhstan | KZT | `nbk` | Daily, 07:08 | [`nbk-exchange-rate`](https://www.npmjs.com/package/@allratestoday/nbk-exchange-rate) |
| [National Bank of the Kyrgyz Republic](https://allratestoday.com/central-bank-rates-api/nbkr/) | Kyrgyzstan | KGS | `nbkr` | Daily, 10:10 | [`nbkr-exchange-rate`](https://www.npmjs.com/package/@allratestoday/nbkr-exchange-rate) |
| [Bank of the Lao PDR](https://allratestoday.com/central-bank-rates-api/bol/) | Laos | LAK | `bol` | Daily, 13:45 | [`bank-of-laos-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-of-laos-exchange-rate) |
| [Monetary Authority of Macao](https://allratestoday.com/central-bank-rates-api/amcm/) | Macao | MOP | `amcm` | Daily, 04:09 | [`amcm-exchange-rate`](https://www.npmjs.com/package/@allratestoday/amcm-exchange-rate) |
| [Bank Negara Malaysia](https://allratestoday.com/central-bank-rates-api/bnm/) | Malaysia | MYR | `bnm` | Daily, 06:07 | [`bnm-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bnm-exchange-rate) |
| [Maldives Monetary Authority](https://allratestoday.com/central-bank-rates-api/mma/) | Maldives | MVR | `mma` | Daily, 04:10 | [`maldives-monetary-authority-exchange-rate`](https://www.npmjs.com/package/@allratestoday/maldives-monetary-authority-exchange-rate) |
| [Bank of Mongolia](https://allratestoday.com/central-bank-rates-api/bom/) | Mongolia | MNT | `bom` | Daily, 09:08 | [`bank-of-mongolia-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-of-mongolia-exchange-rate) |
| [Central Bank of Myanmar](https://allratestoday.com/central-bank-rates-api/cbm/) | Myanmar | MMK | `cbm` | Daily, 12:17 | [`cbm-exchange-rate`](https://www.npmjs.com/package/@allratestoday/cbm-exchange-rate) |
| [Nepal Rastra Bank](https://allratestoday.com/central-bank-rates-api/nrb/) | Nepal | NPR | `nrb` | Daily, 04:09 | [`nrb-exchange-rate`](https://www.npmjs.com/package/@allratestoday/nrb-exchange-rate) |
| [State Bank of Pakistan](https://allratestoday.com/central-bank-rates-api/sbp/) | Pakistan | PKR | `sbp` | Daily, 18:54 | [`sbp-exchange-rate`](https://www.npmjs.com/package/@allratestoday/sbp-exchange-rate) |
| [Bangko Sentral ng Pilipinas](https://allratestoday.com/central-bank-rates-api/bsp/) | Philippines | PHP | `bsp` | Daily, 12:06 | [`bsp-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bsp-exchange-rate) |
| [Monetary Authority of Singapore](https://allratestoday.com/central-bank-rates-api/mas/) | Singapore | SGD | `mas` | Daily, 07:08 | [`mas-exchange-rate`](https://www.npmjs.com/package/@allratestoday/mas-exchange-rate) |
| [Bank of Korea](https://allratestoday.com/central-bank-rates-api/bok/) | South Korea | KRW | `bok` | Daily, 02:08 | [`bok-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bok-exchange-rate) |
| [Central Bank of Sri Lanka](https://allratestoday.com/central-bank-rates-api/cbsl/) | Sri Lanka | LKR | `cbsl` | Daily, 05:07 | [`cbsl-exchange-rate`](https://www.npmjs.com/package/@allratestoday/cbsl-exchange-rate) |
| [Central Bank of the Republic of China (Taiwan)](https://allratestoday.com/central-bank-rates-api/cbc/) | Taiwan | TWD | `cbc` | Daily, 09:09 | [`taiwan-central-bank-exchange-rate`](https://www.npmjs.com/package/@allratestoday/taiwan-central-bank-exchange-rate) |
| [National Bank of Tajikistan](https://allratestoday.com/central-bank-rates-api/nbt/) | Tajikistan | TJS | `nbt` | Daily, 00:09 | [`national-bank-of-tajikistan-exchange-rate`](https://www.npmjs.com/package/@allratestoday/national-bank-of-tajikistan-exchange-rate) |
| [Bank of Thailand](https://allratestoday.com/central-bank-rates-api/bot/) | Thailand | THB | `bot` | Daily, 11:16 | [`bank-of-thailand-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-of-thailand-exchange-rate) |
| [Central Bank of Turkmenistan](https://allratestoday.com/central-bank-rates-api/cbt/) | Turkmenistan | TMT | `cbt` | Daily, 04:10 | [`central-bank-of-turkmenistan-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-turkmenistan-exchange-rate) |
| [Central Bank of Uzbekistan](https://allratestoday.com/central-bank-rates-api/cbu/) | Uzbekistan | UZS | `cbu` | Daily, 05:09 | [`cbu-exchange-rate`](https://www.npmjs.com/package/@allratestoday/cbu-exchange-rate) |
| [State Bank of Vietnam](https://allratestoday.com/central-bank-rates-api/sbv/) | Vietnam | VND | `sbv` | Daily, 02:10 | [`sbv-exchange-rate`](https://www.npmjs.com/package/@allratestoday/sbv-exchange-rate) |

## Middle East

| Central bank | Country | Currency | Code | Updated (UTC) | Package |
|---|---|---|---|---|---|
| [Central Bank of Bahrain](https://allratestoday.com/central-bank-rates-api/cbb/) | Bahrain | BHD | `cbb` | Daily, 08:08 | [`cbb-exchange-rate`](https://www.npmjs.com/package/@allratestoday/cbb-exchange-rate) |
| [Central Bank of Iran](https://allratestoday.com/central-bank-rates-api/cbir/) | Iran | IRR | `cbir` | Daily, 17:51 | [`central-bank-of-iran-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-iran-exchange-rate) |
| [Central Bank of Iraq](https://allratestoday.com/central-bank-rates-api/cbiq/) | Iraq | IQD | `cbiq` | Daily, 10:10 | [`central-bank-of-iraq-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-iraq-exchange-rate) |
| [Bank of Israel](https://allratestoday.com/central-bank-rates-api/boi/) | Israel | ILS | `boi` | Daily, 14:15 | [`bank-of-israel-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-of-israel-exchange-rate) |
| [Central Bank of Jordan](https://allratestoday.com/central-bank-rates-api/cbj/) | Jordan | JOD | `cbj` | Daily, 12:16 | [`cbj-exchange-rate`](https://www.npmjs.com/package/@allratestoday/cbj-exchange-rate) |
| [Central Bank of Kuwait](https://allratestoday.com/central-bank-rates-api/cbk/) | Kuwait | KWD | `cbk` | Daily, 10:08 | [`cbk-exchange-rate`](https://www.npmjs.com/package/@allratestoday/cbk-exchange-rate) |
| [Banque du Liban](https://allratestoday.com/central-bank-rates-api/bdl/) | Lebanon | LBP | `bdl` | Daily, – | – |
| [Central Bank of Oman](https://allratestoday.com/central-bank-rates-api/cbo/) | Oman | OMR | `cbo` | Daily, 06:10 | [`cbo-exchange-rate`](https://www.npmjs.com/package/@allratestoday/cbo-exchange-rate) |
| [Palestine Monetary Authority](https://allratestoday.com/central-bank-rates-api/pma/) | Palestine | ILS | `pma` | Daily, 08:08 | [`palestine-monetary-authority-exchange-rate`](https://www.npmjs.com/package/@allratestoday/palestine-monetary-authority-exchange-rate) |
| [Qatar Central Bank](https://allratestoday.com/central-bank-rates-api/qcb/) | Qatar | QAR | `qcb` | Daily, 08:09 | [`qcb-exchange-rate`](https://www.npmjs.com/package/@allratestoday/qcb-exchange-rate) |
| [Saudi Central Bank (SAMA)](https://allratestoday.com/central-bank-rates-api/sama/) | Saudi Arabia | SAR | `sama` | Daily, 17:10 | [`sama-exchange-rate`](https://www.npmjs.com/package/@allratestoday/sama-exchange-rate) |
| [Central Bank of the UAE](https://allratestoday.com/central-bank-rates-api/cbuae/) | United Arab Emirates | AED | `cbuae` | Daily, 15:16 | [`cbuae-exchange-rate`](https://www.npmjs.com/package/@allratestoday/cbuae-exchange-rate) |

## Africa

| Central bank | Country | Currency | Code | Updated (UTC) | Package |
|---|---|---|---|---|---|
| [Bank of Algeria](https://allratestoday.com/central-bank-rates-api/bda/) | Algeria | DZD | `bda` | Daily, 10:10 | [`bank-of-algeria-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-of-algeria-exchange-rate) |
| [National Bank of Angola](https://allratestoday.com/central-bank-rates-api/bna/) | Angola | AOA | `bna` | Daily, 12:17 | [`bna-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bna-exchange-rate) |
| [Bank of Botswana](https://allratestoday.com/central-bank-rates-api/bob/) | Botswana | BWP | `bob` | Daily, 08:10 | [`bob-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bob-exchange-rate) |
| [Banque de la République du Burundi](https://allratestoday.com/central-bank-rates-api/brb/) | Burundi | BIF | `brb` | Daily, – | [`bank-of-burundi-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-of-burundi-exchange-rate) |
| [Banco de Cabo Verde](https://allratestoday.com/central-bank-rates-api/bcvcv/) | Cabo Verde | CVE | `bcvcv` | Daily, – | [`banco-de-cabo-verde-exchange-rate`](https://www.npmjs.com/package/@allratestoday/banco-de-cabo-verde-exchange-rate) |
| [Bank of Central African States (BEAC)](https://allratestoday.com/central-bank-rates-api/beac/) | Central Africa (CEMAC) | XAF | `beac` | Daily, 09:10 | [`beac-exchange-rate`](https://www.npmjs.com/package/@allratestoday/beac-exchange-rate) |
| [Banque Centrale du Congo](https://allratestoday.com/central-bank-rates-api/bcc/) | DR Congo | CDF | `bcc` | Daily, 08:10 | [`banque-centrale-du-congo-exchange-rate`](https://www.npmjs.com/package/@allratestoday/banque-centrale-du-congo-exchange-rate) |
| [Central Bank of Egypt](https://allratestoday.com/central-bank-rates-api/cbe/) | Egypt | EGP | `cbe` | Daily, 11:14 | [`cbe-exchange-rate`](https://www.npmjs.com/package/@allratestoday/cbe-exchange-rate) |
| [National Bank of Ethiopia](https://allratestoday.com/central-bank-rates-api/nbe/) | Ethiopia | ETB | `nbe` | Daily, 07:09 | [`national-bank-of-ethiopia-exchange-rate`](https://www.npmjs.com/package/@allratestoday/national-bank-of-ethiopia-exchange-rate) |
| [Central Bank of The Gambia](https://allratestoday.com/central-bank-rates-api/cbg/) | Gambia | GMD | `cbg` | Daily, 09:09 | [`central-bank-of-the-gambia-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-the-gambia-exchange-rate) |
| [Bank of Ghana](https://allratestoday.com/central-bank-rates-api/bog/) | Ghana | GHS | `bog` | Daily, 17:09 | [`bank-of-ghana-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-of-ghana-exchange-rate) |
| [Banque Centrale de la République de Guinée](https://allratestoday.com/central-bank-rates-api/bcrg/) | Guinea | GNF | `bcrg` | Daily, – | – |
| [Central Bank of Kenya](https://allratestoday.com/central-bank-rates-api/cbke/) | Kenya | KES | `cbke` | Daily, 17:17 | [`central-bank-of-kenya-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-kenya-exchange-rate) |
| [Central Bank of Liberia](https://allratestoday.com/central-bank-rates-api/cblr/) | Liberia | LRD | `cblr` | Daily, – | [`central-bank-of-liberia-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-liberia-exchange-rate) |
| [Central Bank of Libya](https://allratestoday.com/central-bank-rates-api/cbl/) | Libya | LYD | `cbl` | Daily, 07:10 | [`central-bank-of-libya-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-libya-exchange-rate) |
| [Central Bank of Madagascar (BFM)](https://allratestoday.com/central-bank-rates-api/bfm/) | Madagascar | MGA | `bfm` | Daily, 13:19 | [`central-bank-of-madagascar-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-madagascar-exchange-rate) |
| [Reserve Bank of Malawi](https://allratestoday.com/central-bank-rates-api/rbm/) | Malawi | MWK | `rbm` | Daily, 08:09 | [`rbm-exchange-rate`](https://www.npmjs.com/package/@allratestoday/rbm-exchange-rate) |
| [Banque Centrale de Mauritanie](https://allratestoday.com/central-bank-rates-api/bcm/) | Mauritania | MRU | `bcm` | Daily, 00:09 | [`banque-centrale-de-mauritanie-exchange-rate`](https://www.npmjs.com/package/@allratestoday/banque-centrale-de-mauritanie-exchange-rate) |
| [Bank of Mauritius](https://allratestoday.com/central-bank-rates-api/bmu/) | Mauritius | MUR | `bmu` | Daily, 07:10 | [`bmu-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bmu-exchange-rate) |
| [Bank Al-Maghrib](https://allratestoday.com/central-bank-rates-api/bam/) | Morocco | MAD | `bam` | Daily, 17:11 | [`bank-al-maghrib-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-al-maghrib-exchange-rate) |
| [Banco de Moçambique](https://allratestoday.com/central-bank-rates-api/bdm/) | Mozambique | MZN | `bdm` | Daily, 12:18 | [`bdm-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bdm-exchange-rate) |
| [Bank of Namibia](https://allratestoday.com/central-bank-rates-api/bon/) | Namibia | NAD | `bon` | Daily, 06:09 | [`bank-of-namibia-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-of-namibia-exchange-rate) |
| [Central Bank of Nigeria](https://allratestoday.com/central-bank-rates-api/cbn/) | Nigeria | NGN | `cbn` | Daily, 17:08 | [`cbn-exchange-rate`](https://www.npmjs.com/package/@allratestoday/cbn-exchange-rate) |
| [National Bank of Rwanda](https://allratestoday.com/central-bank-rates-api/bnrw/) | Rwanda | RWF | `bnrw` | Daily, 08:09 | [`national-bank-of-rwanda-exchange-rate`](https://www.npmjs.com/package/@allratestoday/national-bank-of-rwanda-exchange-rate) |
| [Central Bank of Seychelles](https://allratestoday.com/central-bank-rates-api/cbsc/) | Seychelles | SCR | `cbsc` | Daily, – | [`central-bank-of-seychelles-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-seychelles-exchange-rate) |
| [Bank of Sierra Leone](https://allratestoday.com/central-bank-rates-api/bsl/) | Sierra Leone | SLE | `bsl` | Daily, 16:16 | [`bank-of-sierra-leone-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-of-sierra-leone-exchange-rate) |
| [South African Reserve Bank](https://allratestoday.com/central-bank-rates-api/sarb/) | South Africa | ZAR | `sarb` | Daily, 10:08 | [`sarb-exchange-rate`](https://www.npmjs.com/package/@allratestoday/sarb-exchange-rate) |
| [Banco Central de São Tomé e Príncipe](https://allratestoday.com/central-bank-rates-api/bcstp/) | São Tomé and Príncipe | STN | `bcstp` | Daily, 10:10 | [`bcstp-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bcstp-exchange-rate) |
| [Bank of Tanzania](https://allratestoday.com/central-bank-rates-api/botz/) | Tanzania | TZS | `botz` | Daily, 07:10 | [`bank-of-tanzania-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-of-tanzania-exchange-rate) |
| [Central Bank of Tunisia](https://allratestoday.com/central-bank-rates-api/bct/) | Tunisia | TND | `bct` | Daily, 14:16 | [`bct-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bct-exchange-rate) |
| [Bank of Uganda](https://allratestoday.com/central-bank-rates-api/bou/) | Uganda | UGX | `bou` | Daily, 07:10 | [`bou-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bou-exchange-rate) |
| [Central Bank of West African States (BCEAO)](https://allratestoday.com/central-bank-rates-api/bceao/) | West Africa (WAEMU) | XOF | `bceao` | Daily, 17:11 | [`bceao-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bceao-exchange-rate) |
| [Bank of Zambia](https://allratestoday.com/central-bank-rates-api/boz/) | Zambia | ZMW | `boz` | Daily, 08:09 | [`boz-exchange-rate`](https://www.npmjs.com/package/@allratestoday/boz-exchange-rate) |
| [Reserve Bank of Zimbabwe](https://allratestoday.com/central-bank-rates-api/rbz/) | Zimbabwe | ZWG | `rbz` | Daily, 06:09 | [`reserve-bank-of-zimbabwe-exchange-rate`](https://www.npmjs.com/package/@allratestoday/reserve-bank-of-zimbabwe-exchange-rate) |

## Oceania

| Central bank | Country | Currency | Code | Updated (UTC) | Package |
|---|---|---|---|---|---|
| [Reserve Bank of Australia](https://allratestoday.com/central-bank-rates-api/rba/) | Australia | AUD | `rba` | Daily, 06:07 | [`rba-exchange-rate`](https://www.npmjs.com/package/@allratestoday/rba-exchange-rate) |
| [Reserve Bank of Fiji](https://allratestoday.com/central-bank-rates-api/rbf/) | Fiji | FJD | `rbf` | Daily, 10:10 | [`reserve-bank-of-fiji-exchange-rate`](https://www.npmjs.com/package/@allratestoday/reserve-bank-of-fiji-exchange-rate) |
| [Reserve Bank of New Zealand](https://allratestoday.com/central-bank-rates-api/rbnz/) | New Zealand | NZD | `rbnz` | Daily, 10:20 | [`rbnz-exchange-rate`](https://www.npmjs.com/package/@allratestoday/rbnz-exchange-rate) |
| [Central Bank of Samoa](https://allratestoday.com/central-bank-rates-api/cbsws/) | Samoa | WST | `cbsws` | Daily, – | [`central-bank-of-samoa-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-samoa-exchange-rate) |
| [Central Bank of Solomon Islands](https://allratestoday.com/central-bank-rates-api/cbsi/) | Solomon Islands | SBD | `cbsi` | Daily, – | [`central-bank-of-solomon-islands-exchange-rate`](https://www.npmjs.com/package/@allratestoday/central-bank-of-solomon-islands-exchange-rate) |
| [National Reserve Bank of Tonga](https://allratestoday.com/central-bank-rates-api/nrbt/) | Tonga | TOP | `nrbt` | Daily, – | [`national-reserve-bank-of-tonga-exchange-rate`](https://www.npmjs.com/package/@allratestoday/national-reserve-bank-of-tonga-exchange-rate) |
| [Reserve Bank of Vanuatu](https://allratestoday.com/central-bank-rates-api/rbv/) | Vanuatu | VUV | `rbv` | Daily, – | [`reserve-bank-of-vanuatu-exchange-rate`](https://www.npmjs.com/package/@allratestoday/reserve-bank-of-vanuatu-exchange-rate) |

## International

| Central bank | Country | Currency | Code | Updated (UTC) | Package |
|---|---|---|---|---|---|
| [Bank for International Settlements](https://allratestoday.com/central-bank-rates-api/bis/) | International | USD | `bis` | Weekly | [`bis-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bis-exchange-rate) |
| [International Monetary Fund](https://allratestoday.com/central-bank-rates-api/imf/) | International | USD | `imf` | Daily, 23:55 | [`imf-exchange-rate`](https://www.npmjs.com/package/@allratestoday/imf-exchange-rate) |
| [UN Operational Rates of Exchange](https://allratestoday.com/central-bank-rates-api/unore/) | International | USD | `unore` | Fortnightly | – |
