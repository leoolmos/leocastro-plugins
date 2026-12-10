---
name: ddd
description: Tells which Brazilian state and cities use a phone area code (DDD), using the public BrasilAPI. Use when the user runs /leocastro:ddd or asks where a Brazilian phone number's area code is from.
---

Find where a Brazilian area code (DDD) is from.

1. Take the two-digit DDD from what the user gave. If they gave a whole phone number, use only its
   area code (the two digits after an optional `+55` or leading `0`) and never send the rest of
   the number anywhere. If there is no two-digit code, ask for one and stop.
2. Fetch `https://brasilapi.com.br/api/ddd/v1/<DDD>` with your web fetch tool (a plain GET; no key
   or login is needed).
3. If the reply is a 404 or an error, say the DDD does not exist.
4. Otherwise answer in the user's language with the state and the number of cities, and list the
   main cities. List all of them only when there are 15 or fewer, or when the user asks.

Send nothing to BrasilAPI except the two-digit DDD.
