---
name: cotacao
description: Shows the Brazilian real exchange rate for a currency (dollar, euro, pound and others) on a given day, from the Central Bank of Brazil's PTAX rates as published by the public BrasilAPI. Use when the user runs /leocastro:cotacao or asks how much a foreign currency is worth in reais.
---

Show the exchange rate between the Brazilian real (BRL) and another currency.

1. Work out the currency's three-letter code (for example USD, EUR, GBP, JPY, CHF, CAD, AUD). If
   the user named none, use USD. If you are not sure the currency is covered, check the list of
   currencies in BrasilAPI's exchange rate service (cambio), version 1.
2. Use the date the user named, in `YYYY-MM-DD` format. If they named none, use today's date.
3. Look up the rate for that code and date in BrasilAPI's exchange rate service (cambio), version
   1, with your web fetch tool. It is a free public service: a plain GET, with no key or login.
4. If the reply is an error or has no rates (a weekend, a holiday, or a day not published yet), try
   the previous day, up to 5 days back, and say which day you used.
5. The reply has several bulletins for the day. Use the last one (the closing rate, "FECHAMENTO PTAX",
   when there is one) and answer in the user's language with the buying and selling rate in reais,
   the bulletin type and its time.
6. If the user gave an amount, also convert it, and say the result uses the selling rate.

Say that these are the Central Bank of Brazil's PTAX reference rates, not the rate a bank or card
will charge. Send nothing to BrasilAPI except the currency code and the date.
