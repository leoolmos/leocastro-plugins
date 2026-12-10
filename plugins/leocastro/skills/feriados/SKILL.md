---
name: feriados
description: Lists Brazil's national public holidays for a year, with the weekday of each, using the public BrasilAPI. Use when the user runs /leocastro:feriados or asks about Brazilian holidays, long weekends or "feriados prolongados".
---

List Brazil's national public holidays.

1. Use the year the user named. If they named none, use the current year. BrasilAPI covers the
   years 1900 to 2199; for any other year, say so and stop.
2. Fetch `https://brasilapi.com.br/api/feriados/v1/<year>` with your web fetch tool (a plain GET;
   no key or login is needed).
3. Answer in the user's language with a short table: date, weekday, holiday name.
4. After the table, point out the holidays that fall on a Tuesday or a Thursday (a likely long
   weekend, "feriado prolongado") and the ones that fall on a Saturday or a Sunday.
5. Say that these are national holidays only: state and city holidays are not included.

Send nothing to BrasilAPI except the year.
