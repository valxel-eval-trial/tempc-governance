# Temperature Converter

A person on a phone or laptop is reading a recipe or a weather report, and the temperature is in a scale they don't think in. In their words, they want to type a temperature and see it in the other scale, Celsius or Fahrenheit, as they type.

Today they might:
- read a search engine's inline answer,
- do the arithmetic (×9/5 + 32) on a calculator or in their head,
- use a converter site with ads and tracking, or
- guess.

We don't know how often this happens or what the mistakes cost them. That evidence is missing, not negative (E1, E7).

## Users

- U1: One person on a phone or laptop: checking a recipe or a weather report and needing one temperature converted between Celsius and Fahrenheit right away, with no account, no setup and no ads.

## Components

- convert (provider): holds the product's logic (parsing, input rules, the absolute-zero check, both conversions and one-decimal formatting) as pure functions that web calls in the person's browser, with no network endpoint (ADR-TEMPC-5), for U1 getting a correct conversion (PG1, A2)
- web (consumer): serves the static page and runs its UI, calling convert on every keystroke and showing the result or message accessibly, for U1 converting one temperature from a recipe or weather report as they type, with no account, setup or ads

The product architecture (architecture/product-architecture.md) is the reference for every feature's design; a design that departs from it proposes an amendment with an ADR.
