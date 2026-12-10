# leocastro

Everyday Brazilian lookups for Claude, by Leo Castro. Ask for a postal code, this year's holidays,
where a phone area code is from, or how much a currency is worth in reais, and Claude answers from
[BrasilAPI](https://brasilapi.com.br), a free, open and public API that needs no key or account.

## Skills

| Skill | What it does | Example |
| --- | --- | --- |
| `/leocastro:cep` | Street, neighbourhood, city and state for a CEP | `/leocastro:cep 01310-100` |
| `/leocastro:feriados` | Brazil's national holidays for a year, with long weekends marked | `/leocastro:feriados 2027` |
| `/leocastro:ddd` | The state and cities that use a phone area code | `/leocastro:ddd 21` |
| `/leocastro:cotacao` | The Central Bank's PTAX rate for a currency in reais, and a conversion | `/leocastro:cotacao 100 USD` |
| `/leocastro:hello` | Confirms the plugin is installed | `/leocastro:hello` |

You can also just ask in plain words, such as "qual o endereço do CEP 01310-100?" or "quanto está
o euro hoje?".

## What it sends, and where

Each skill makes one plain HTTPS GET request to `https://brasilapi.com.br/api/...` with Claude's
web fetch tool, and sends only what the lookup needs: the 8-digit CEP, the year, the two-digit
area code (never the rest of a phone number), or the currency code and date. The plugin runs no
scripts, hooks or MCP servers, reads no files, stores nothing, and needs no setup, keys or login.

Exchange rates are the Central Bank of Brazil's PTAX reference rates, not what a bank or card
charges. Holidays are national only; state and city holidays are not included.

## Install

```
claude plugin marketplace add leoolmos/leocastro-plugins
claude plugin install leocastro@leocastro
```

## License

MIT, see `LICENSE` in the repository.
