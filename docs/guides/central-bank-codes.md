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

Tax and customs authorities have their own [list of codes](https://allratestoday.com/tax-authority-rates-api/).

## Europe

| Central bank | Country | Currency | Code | Updated (UTC) | Package |
|---|---|---|---|---|---|
| Bank of Albania | Albania | ALL | `boa` | Daily, 12:15 | `@allratestoday/bank-of-albania-exchange-rate` |
| National Bank of the Republic of Belarus | Belarus | BYN | `nbrb` | Daily, 11:16 | `@allratestoday/nbrb-exchange-rate` |
| Central Bank of Bosnia and Herzegovina | Bosnia and Herzegovina | BAM | `cbbh` | Daily, 07:08 | `@allratestoday/cbbh-exchange-rate` |
| Bulgarian National Bank | Bulgaria | EUR | `bnb` | Daily, 14:16 | `@allratestoday/bnb-exchange-rate` |
| Czech National Bank | Czech Republic | CZK | `cnb` | Daily, 14:08 | `@allratestoday/czech-national-bank-exchange-rate` |
| Danmarks Nationalbank | Denmark | DKK | `dnb` | Daily, 14:16 | `@allratestoday/danmarks-nationalbank-exchange-rate` |
| European Central Bank | Eurozone | EUR | `ecb` | Daily, 14:07 | `@allratestoday/ecb-exchange-rate` |
| Deutsche Bundesbank | Germany | EUR | `bundesbank` | Daily, – | – |
| Magyar Nemzeti Bank | Hungary | HUF | `mnb` | Daily, 09:09 | `@allratestoday/magyar-nemzeti-bank-exchange-rate` |
| Central Bank of Iceland | Iceland | ISK | `cbi` | Daily, 16:15 | `@allratestoday/central-bank-of-iceland-exchange-rate` |
| Banca d'Italia | Italy | EUR | `bdi` | Daily, 15:15 | `@allratestoday/bdi-exchange-rate` |
| Bank of Lithuania | Lithuania | EUR | `lb` | Daily, 12:18 | `@allratestoday/bank-of-lithuania-exchange-rate` |
| National Bank of Moldova | Moldova | MDL | `nbm` | Daily, 02:09 | `@allratestoday/nbm-exchange-rate` |
| National Bank of North Macedonia | North Macedonia | MKD | `nbrm` | Daily, 02:09 | `@allratestoday/nbrm-exchange-rate` |
| Norges Bank | Norway | NOK | `norges` | Daily, 14:08 | `@allratestoday/norges-bank-exchange-rate` |
| Narodowy Bank Polski | Poland | PLN | `nbp` | Daily, 11:07 | `@allratestoday/nbp-exchange-rate` |
| National Bank of Romania | Romania | RON | `bnr` | Daily, 10:08 | `@allratestoday/bnr-exchange-rate` |
| Bank of Russia | Russia | RUB | `cbr` | Daily, 14:14 | `@allratestoday/cbr-exchange-rate` |
| National Bank of Serbia | Serbia | RSD | `nbs` | Daily, 06:09 | `@allratestoday/national-bank-of-serbia-exchange-rate` |
| Banco de España | Spain | EUR | `bde` | Daily, – | – |
| Sveriges Riksbank | Sweden | SEK | `riksbank` | Daily, 16:14 | `@allratestoday/riksbank-exchange-rate` |
| Swiss National Bank | Switzerland | CHF | `snb` | Daily, 12:14 | `@allratestoday/snb-exchange-rate` |
| Central Bank of Türkiye | Türkiye | TRY | `tcmb` | Daily, 13:14 | `@allratestoday/tcmb-exchange-rate` |
| National Bank of Ukraine | Ukraine | UAH | `nbu` | Daily, 13:15 | `@allratestoday/nbu-exchange-rate` |
| Bank of England | United Kingdom | GBP | `boe` | Daily, 06:48 | `@allratestoday/boe-exchange-rate` |

## Americas

| Central bank | Country | Currency | Code | Updated (UTC) | Package |
|---|---|---|---|---|---|
| Central Bank of Argentina | Argentina | ARS | `bcra` | Daily, 22:08 | `@allratestoday/bcra-exchange-rate` |
| Central Bank of Barbados | Barbados | BBD | `cbbd` | Daily, 12:18 | `@allratestoday/central-bank-of-barbados-exchange-rate` |
| Central Bank of Belize | Belize | BZD | `cbbz` | Daily, 15:17 | `@allratestoday/central-bank-of-belize-exchange-rate` |
| Banco Central de Bolivia | Bolivia | BOB | `bcbol` | Daily, 20:22 | `@allratestoday/banco-central-de-bolivia-exchange-rate` |
| Banco Central do Brasil (PTAX) | Brazil | BRL | `bcb` | Daily, 17:08 | `@allratestoday/bcb-exchange-rate` |
| Bank of Canada | Canada | CAD | `boc` | Daily, 21:07 | `@allratestoday/boc-exchange-rate` |
| Central Bank of Chile | Chile | CLP | `bcch` | Daily, 21:09 | `@allratestoday/central-bank-of-chile-exchange-rate` |
| Superintendencia Financiera de Colombia | Colombia | COP | `sfc` | Daily, 00:08 | `@allratestoday/colombia-trm-exchange-rate` |
| Banco Central de Costa Rica | Costa Rica | CRC | `bccr` | Daily, 20:49 | `@allratestoday/bccr-exchange-rate` |
| Banco Central de Cuba | Cuba | CUP | `bccu` | Daily, 03:11 | `@allratestoday/banco-central-de-cuba-exchange-rate` |
| Banco Central de la República Dominicana | Dominican Republic | DOP | `bcrd` | Daily, 22:09 | `@allratestoday/bcrd-exchange-rate` |
| Eastern Caribbean Central Bank | Eastern Caribbean | XCD | `eccb` | Daily, – | `@allratestoday/eastern-caribbean-central-bank-exchange-rate` |
| Banco de Guatemala | Guatemala | GTQ | `banguat` | Daily, 06:08 | `@allratestoday/banguat-exchange-rate` |
| Bank of Guyana | Guyana | GYD | `bogy` | Daily, – | `@allratestoday/bank-of-guyana-exchange-rate` |
| Banque de la République d'Haïti | Haiti | HTG | `brh` | Daily, 14:18 | `@allratestoday/brh-exchange-rate` |
| Banco Central de Honduras | Honduras | HNL | `bch` | Daily, 06:09 | `@allratestoday/bch-exchange-rate` |
| Bank of Jamaica | Jamaica | JMD | `bojm` | Daily, 17:11 | `@allratestoday/bank-of-jamaica-exchange-rate` |
| Banco de México | Mexico | MXN | `banxico` | Daily, 21:08 | `@allratestoday/banxico-exchange-rate` |
| Banco Central de Nicaragua | Nicaragua | NIO | `bcn` | Daily, 19:03 | `@allratestoday/bcn-exchange-rate` |
| Banco Central del Paraguay | Paraguay | PYG | `bcp` | Daily, 21:08 | `@allratestoday/bcp-exchange-rate` |
| Central Reserve Bank of Peru | Peru | PEN | `bcrp` | Daily, 10:08 | `@allratestoday/bcrp-exchange-rate` |
| Central Bank of Suriname | Suriname | SRD | `cbvs` | Daily, – | `@allratestoday/central-bank-of-suriname-exchange-rate` |
| Central Bank of The Bahamas | The Bahamas | BSD | `cbob` | Daily, – | `@allratestoday/central-bank-of-the-bahamas-exchange-rate` |
| Central Bank of Trinidad and Tobago | Trinidad and Tobago | TTD | `cbtt` | Daily, 21:10 | `@allratestoday/cbtt-exchange-rate` |
| US Federal Reserve (H.10) | United States | USD | `fed` | Weekly, 10:07 | `@allratestoday/fed-exchange-rate` |
| Central Bank of Uruguay | Uruguay | UYU | `bcu` | Daily, 20:09 | `@allratestoday/bcu-exchange-rate` |
| Central Bank of Venezuela | Venezuela | VES | `bcv` | Daily, 02:37 | `@allratestoday/central-bank-of-venezuela-exchange-rate` |

## Asia

| Central bank | Country | Currency | Code | Updated (UTC) | Package |
|---|---|---|---|---|---|
| Da Afghanistan Bank | Afghanistan | AFN | `dab` | Daily, – | – |
| Central Bank of Armenia | Armenia | AMD | `cba` | Daily, 12:17 | `@allratestoday/cba-exchange-rate` |
| Central Bank of Azerbaijan | Azerbaijan | AZN | `cbar` | Daily, 09:08 | `@allratestoday/cbar-exchange-rate` |
| Bangladesh Bank | Bangladesh | BDT | `bb` | Daily, 21:12 | `@allratestoday/bangladesh-bank-exchange-rate` |
| Royal Monetary Authority of Bhutan | Bhutan | BTN | `rma` | Daily, 13:06 | `@allratestoday/rma-bhutan-exchange-rate` |
| National Bank of Cambodia | Cambodia | KHR | `nbc` | Daily, 10:09 | `@allratestoday/nbc-cambodia-exchange-rate` |
| People's Bank of China (CFETS) | China | CNY | `pboc` | Daily, 02:07 | `@allratestoday/pboc-exchange-rate` |
| State Administration of Foreign Exchange (SAFE) | China | USD | `safe` | Monthly | – |
| National Bank of Georgia | Georgia | GEL | `nbg` | Daily, 14:16 | `@allratestoday/nbg-exchange-rate` |
| Hong Kong Association of Banks (HKAB) | Hong Kong | HKD | `hkab` | Daily, – | `@allratestoday/hkab-exchange-rate` |
| Hong Kong Monetary Authority | Hong Kong | HKD | `hkma` | Monthly | `@allratestoday/hkma-exchange-rate` |
| Reserve Bank of India | India | INR | `rbi` | Daily, 09:08 | `@allratestoday/rbi-exchange-rate` |
| Bank Indonesia | Indonesia | IDR | `bi` | Daily, 04:08 | `@allratestoday/bank-indonesia-exchange-rate` |
| Bank of Japan | Japan | JPY | `boj` | Daily, 10:08 | `@allratestoday/boj-exchange-rate` |
| National Bank of Kazakhstan | Kazakhstan | KZT | `nbk` | Daily, 07:08 | `@allratestoday/nbk-exchange-rate` |
| National Bank of the Kyrgyz Republic | Kyrgyzstan | KGS | `nbkr` | Daily, 10:10 | `@allratestoday/nbkr-exchange-rate` |
| Bank of the Lao PDR | Laos | LAK | `bol` | Daily, 13:45 | `@allratestoday/bank-of-laos-exchange-rate` |
| Monetary Authority of Macao | Macao | MOP | `amcm` | Daily, 04:09 | `@allratestoday/amcm-exchange-rate` |
| Bank Negara Malaysia | Malaysia | MYR | `bnm` | Daily, 06:07 | `@allratestoday/bnm-exchange-rate` |
| Maldives Monetary Authority | Maldives | MVR | `mma` | Daily, 04:10 | `@allratestoday/maldives-monetary-authority-exchange-rate` |
| Bank of Mongolia | Mongolia | MNT | `bom` | Daily, 09:08 | `@allratestoday/bank-of-mongolia-exchange-rate` |
| Central Bank of Myanmar | Myanmar | MMK | `cbm` | Daily, 12:17 | `@allratestoday/cbm-exchange-rate` |
| Nepal Rastra Bank | Nepal | NPR | `nrb` | Daily, 04:09 | `@allratestoday/nrb-exchange-rate` |
| State Bank of Pakistan | Pakistan | PKR | `sbp` | Daily, 18:54 | `@allratestoday/sbp-exchange-rate` |
| Bangko Sentral ng Pilipinas | Philippines | PHP | `bsp` | Daily, 12:06 | `@allratestoday/bsp-exchange-rate` |
| Monetary Authority of Singapore | Singapore | SGD | `mas` | Daily, 07:08 | `@allratestoday/mas-exchange-rate` |
| Bank of Korea | South Korea | KRW | `bok` | Daily, 02:08 | `@allratestoday/bok-exchange-rate` |
| Central Bank of Sri Lanka | Sri Lanka | LKR | `cbsl` | Daily, 05:07 | `@allratestoday/cbsl-exchange-rate` |
| Central Bank of the Republic of China (Taiwan) | Taiwan | TWD | `cbc` | Daily, 09:09 | `@allratestoday/taiwan-central-bank-exchange-rate` |
| National Bank of Tajikistan | Tajikistan | TJS | `nbt` | Daily, 00:09 | `@allratestoday/national-bank-of-tajikistan-exchange-rate` |
| Bank of Thailand | Thailand | THB | `bot` | Daily, 11:16 | `@allratestoday/bank-of-thailand-exchange-rate` |
| Central Bank of Turkmenistan | Turkmenistan | TMT | `cbt` | Daily, 04:10 | `@allratestoday/central-bank-of-turkmenistan-exchange-rate` |
| Central Bank of Uzbekistan | Uzbekistan | UZS | `cbu` | Daily, 05:09 | `@allratestoday/cbu-exchange-rate` |
| State Bank of Vietnam | Vietnam | VND | `sbv` | Daily, 02:10 | `@allratestoday/sbv-exchange-rate` |

## Middle East

| Central bank | Country | Currency | Code | Updated (UTC) | Package |
|---|---|---|---|---|---|
| Central Bank of Bahrain | Bahrain | BHD | `cbb` | Daily, 08:08 | `@allratestoday/cbb-exchange-rate` |
| Central Bank of Iran | Iran | IRR | `cbir` | Daily, 17:51 | `@allratestoday/central-bank-of-iran-exchange-rate` |
| Central Bank of Iraq | Iraq | IQD | `cbiq` | Daily, 10:10 | `@allratestoday/central-bank-of-iraq-exchange-rate` |
| Bank of Israel | Israel | ILS | `boi` | Daily, 14:15 | `@allratestoday/bank-of-israel-exchange-rate` |
| Central Bank of Jordan | Jordan | JOD | `cbj` | Daily, 12:16 | `@allratestoday/cbj-exchange-rate` |
| Central Bank of Kuwait | Kuwait | KWD | `cbk` | Daily, 10:08 | `@allratestoday/cbk-exchange-rate` |
| Banque du Liban | Lebanon | LBP | `bdl` | Daily, – | – |
| Central Bank of Oman | Oman | OMR | `cbo` | Daily, 06:10 | `@allratestoday/cbo-exchange-rate` |
| Palestine Monetary Authority | Palestine | ILS | `pma` | Daily, 08:08 | `@allratestoday/palestine-monetary-authority-exchange-rate` |
| Qatar Central Bank | Qatar | QAR | `qcb` | Daily, 08:09 | `@allratestoday/qcb-exchange-rate` |
| Saudi Central Bank (SAMA) | Saudi Arabia | SAR | `sama` | Daily, 17:10 | `@allratestoday/sama-exchange-rate` |
| Central Bank of the UAE | United Arab Emirates | AED | `cbuae` | Daily, 15:16 | `@allratestoday/cbuae-exchange-rate` |

## Africa

| Central bank | Country | Currency | Code | Updated (UTC) | Package |
|---|---|---|---|---|---|
| Bank of Algeria | Algeria | DZD | `bda` | Daily, 10:10 | `@allratestoday/bank-of-algeria-exchange-rate` |
| National Bank of Angola | Angola | AOA | `bna` | Daily, 12:17 | `@allratestoday/bna-exchange-rate` |
| Bank of Botswana | Botswana | BWP | `bob` | Daily, 08:10 | `@allratestoday/bob-exchange-rate` |
| Banque de la République du Burundi | Burundi | BIF | `brb` | Daily, – | `@allratestoday/bank-of-burundi-exchange-rate` |
| Banco de Cabo Verde | Cabo Verde | CVE | `bcvcv` | Daily, – | `@allratestoday/banco-de-cabo-verde-exchange-rate` |
| Bank of Central African States (BEAC) | Central Africa (CEMAC) | XAF | `beac` | Daily, 09:10 | `@allratestoday/beac-exchange-rate` |
| Banque Centrale du Congo | DR Congo | CDF | `bcc` | Daily, 08:10 | `@allratestoday/banque-centrale-du-congo-exchange-rate` |
| Central Bank of Egypt | Egypt | EGP | `cbe` | Daily, 11:14 | `@allratestoday/cbe-exchange-rate` |
| National Bank of Ethiopia | Ethiopia | ETB | `nbe` | Daily, 07:09 | `@allratestoday/national-bank-of-ethiopia-exchange-rate` |
| Central Bank of The Gambia | Gambia | GMD | `cbg` | Daily, 09:09 | `@allratestoday/central-bank-of-the-gambia-exchange-rate` |
| Bank of Ghana | Ghana | GHS | `bog` | Daily, 17:09 | `@allratestoday/bank-of-ghana-exchange-rate` |
| Banque Centrale de la République de Guinée | Guinea | GNF | `bcrg` | Daily, – | – |
| Central Bank of Kenya | Kenya | KES | `cbke` | Daily, 17:17 | `@allratestoday/central-bank-of-kenya-exchange-rate` |
| Central Bank of Liberia | Liberia | LRD | `cblr` | Daily, – | `@allratestoday/central-bank-of-liberia-exchange-rate` |
| Central Bank of Libya | Libya | LYD | `cbl` | Daily, 07:10 | `@allratestoday/central-bank-of-libya-exchange-rate` |
| Central Bank of Madagascar (BFM) | Madagascar | MGA | `bfm` | Daily, 13:19 | `@allratestoday/central-bank-of-madagascar-exchange-rate` |
| Reserve Bank of Malawi | Malawi | MWK | `rbm` | Daily, 08:09 | `@allratestoday/rbm-exchange-rate` |
| Banque Centrale de Mauritanie | Mauritania | MRU | `bcm` | Daily, 00:09 | `@allratestoday/banque-centrale-de-mauritanie-exchange-rate` |
| Bank of Mauritius | Mauritius | MUR | `bmu` | Daily, 07:10 | `@allratestoday/bmu-exchange-rate` |
| Bank Al-Maghrib | Morocco | MAD | `bam` | Daily, 17:11 | `@allratestoday/bank-al-maghrib-exchange-rate` |
| Banco de Moçambique | Mozambique | MZN | `bdm` | Daily, 12:18 | `@allratestoday/bdm-exchange-rate` |
| Bank of Namibia | Namibia | NAD | `bon` | Daily, 06:09 | `@allratestoday/bank-of-namibia-exchange-rate` |
| Central Bank of Nigeria | Nigeria | NGN | `cbn` | Daily, 17:08 | `@allratestoday/cbn-exchange-rate` |
| National Bank of Rwanda | Rwanda | RWF | `bnrw` | Daily, 08:09 | `@allratestoday/national-bank-of-rwanda-exchange-rate` |
| Central Bank of Seychelles | Seychelles | SCR | `cbsc` | Daily, – | `@allratestoday/central-bank-of-seychelles-exchange-rate` |
| Bank of Sierra Leone | Sierra Leone | SLE | `bsl` | Daily, 16:16 | `@allratestoday/bank-of-sierra-leone-exchange-rate` |
| South African Reserve Bank | South Africa | ZAR | `sarb` | Daily, 10:08 | `@allratestoday/sarb-exchange-rate` |
| Banco Central de São Tomé e Príncipe | São Tomé and Príncipe | STN | `bcstp` | Daily, 10:10 | `@allratestoday/bcstp-exchange-rate` |
| Bank of Tanzania | Tanzania | TZS | `botz` | Daily, 07:10 | `@allratestoday/bank-of-tanzania-exchange-rate` |
| Central Bank of Tunisia | Tunisia | TND | `bct` | Daily, 14:16 | `@allratestoday/bct-exchange-rate` |
| Bank of Uganda | Uganda | UGX | `bou` | Daily, 07:10 | `@allratestoday/bou-exchange-rate` |
| Central Bank of West African States (BCEAO) | West Africa (WAEMU) | XOF | `bceao` | Daily, 17:11 | `@allratestoday/bceao-exchange-rate` |
| Bank of Zambia | Zambia | ZMW | `boz` | Daily, 08:09 | `@allratestoday/boz-exchange-rate` |
| Reserve Bank of Zimbabwe | Zimbabwe | ZWG | `rbz` | Daily, 06:09 | `@allratestoday/reserve-bank-of-zimbabwe-exchange-rate` |

## Oceania

| Central bank | Country | Currency | Code | Updated (UTC) | Package |
|---|---|---|---|---|---|
| Reserve Bank of Australia | Australia | AUD | `rba` | Daily, 06:07 | `@allratestoday/rba-exchange-rate` |
| Reserve Bank of Fiji | Fiji | FJD | `rbf` | Daily, 10:10 | `@allratestoday/reserve-bank-of-fiji-exchange-rate` |
| Reserve Bank of New Zealand | New Zealand | NZD | `rbnz` | Daily, 10:20 | `@allratestoday/rbnz-exchange-rate` |
| Central Bank of Samoa | Samoa | WST | `cbsws` | Daily, – | `@allratestoday/central-bank-of-samoa-exchange-rate` |
| Central Bank of Solomon Islands | Solomon Islands | SBD | `cbsi` | Daily, – | `@allratestoday/central-bank-of-solomon-islands-exchange-rate` |
| National Reserve Bank of Tonga | Tonga | TOP | `nrbt` | Daily, – | `@allratestoday/national-reserve-bank-of-tonga-exchange-rate` |
| Reserve Bank of Vanuatu | Vanuatu | VUV | `rbv` | Daily, – | `@allratestoday/reserve-bank-of-vanuatu-exchange-rate` |

## International

| Central bank | Country | Currency | Code | Updated (UTC) | Package |
|---|---|---|---|---|---|
| Bank for International Settlements | International | USD | `bis` | Weekly | `@allratestoday/bis-exchange-rate` |
| International Monetary Fund | International | USD | `imf` | Daily, 23:55 | `@allratestoday/imf-exchange-rate` |
| UN Operational Rates of Exchange | International | USD | `unore` | Fortnightly | – |
