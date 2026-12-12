---
name: feriados
description: Lists Brazil's national public holidays for a year, with the weekday of each, using the public BrasilAPI. Use when the user runs /leocastro:feriados or asks about Brazilian holidays, long weekends or "feriados prolongados".
---

List Brazil's national public holidays.

1. Use the year the user named. If they named none, use the current year. BrasilAPI covers the
   years 1900 to 2199; for any other year, say so and stop.
2. Look the year up in BrasilAPI's national holidays service (feriados), version 1, with your web
   fetch tool. It is a free public service: a plain GET of the year, with no key or login.
3. Answer in the user's language with a short table: date, weekday, holiday name.
4. After the table, point out the holidays that fall on a Tuesday or a Thursday (a likely long
   weekend, "feriado prolongado") and the ones that fall on a Saturday or a Sunday.
5. Say that these are national holidays only: state and city holidays are not included.

Send nothing to BrasilAPI except the year.
