---
name: cep
description: Looks up a Brazilian postal code (CEP) and returns the street, neighbourhood, city and state, using the public BrasilAPI. Use when the user runs /leocastro:cep or asks which address a CEP belongs to.
---

Look up the Brazilian postal code (CEP) the user gave.

1. Keep only the digits of the CEP. It must have exactly 8 digits. If it doesn't, or the user gave
   none, ask for a valid CEP and stop.
2. Look the CEP up in BrasilAPI's CEP service, version 2, with your web fetch tool. It is a free
   public service: a plain GET of the 8 digits, with no key or login.
3. If the reply is a 404 or an error, say the CEP was not found and suggest checking the digits.
4. Otherwise answer in the user's language with the street, neighbourhood, city and state, and the
   CEP formatted as `00000-000`. Mention the coordinates only if the reply has them and the user
   asked for the location.

Send nothing to BrasilAPI except the CEP.
