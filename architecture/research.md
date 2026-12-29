# Research: Temperature Converter

## Who has the problem
The request names one person on a phone or laptop who is checking a recipe or a weather report and needs a temperature converted between Celsius and Fahrenheit. The request does not say how often this happens or what it costs them today in time, mistakes or ruined recipes. No research shows the problem is frequent or costly. That evidence is missing, not negative.

## How they solve it today
- Typing the conversion into a search engine: returns a converted value inline; price not public (unsourced, not in the request)
- Phone calculator or a mental formula (×9/5 + 32): manual arithmetic, error-prone; free (unsourced, not in the request)
- Existing converter websites and apps: same function, often with ads or tracking; price not public (unsourced, not in the request)
- Doing nothing or estimating: guesses the temperature; no price, cost is the risk of error (unsourced, not in the request)

## Market signals
- None found: no search was run and the request gives no market trend, regulation or number about the market.

## Evidence
- E1: The intended user is one person on a phone or laptop checking a recipe or a weather report (confidence: medium; source: the request)
- E2: The product converts between Celsius and Fahrenheit only, live as the person types (confidence: high; source: the request)
- E3: The product runs entirely in the browser with no accounts, storage, backend or tracking (confidence: high; source: the request)
- E4: Success is defined as 100% of 10 reference values matching to within 0.1 degree (confidence: high; source: the request)
- E5: The product is a static page built from the web template and deploys to dev and staging only (confidence: high; source: the request)
- E6: The first-year feature budget is $25 and the data class is general (confidence: high; source: the request)
- E7: People make costly mistakes converting temperatures by hand today (confidence: low; source: unsourced)
- E8: Search engines already answer this conversion inline, which makes a dedicated page a convenience rather than a necessity (confidence: low; source: unsourced)

## Assumptions
- A1: We believe a converter that updates as the person types meets the need better than a convert button; test: in a 5-person hallway test on phone and laptop before the staging release, at least 4 get a correct answer in under 10 seconds without help.
- A2: We believe correctness is the outcome that matters most to this user; test: all 10 reference values (including −40, 0, 37, 100 and decimal and negative inputs) match to 0.1 degree in an automated test on every pull request, from the first build.
- A3: We believe the page works for this user without any storage or tracking; test: on review of the staging build before sign-off, the page makes no network requests after load and sets no cookies or local storage.
- A4: We believe the static page fits within the $25 first-year budget; test: actual hosting and build cost tracked monthly stays under $25 by month 12.
- A5: We believe the page is usable on a phone and meets WCAG 2.1 AA (VX-9); test: an automated accessibility check plus a manual screen-reader and keyboard pass on staging find zero AA failures before staging sign-off.

## Open questions
- How often does the target person need this conversion, and what goes wrong today when they convert by hand or estimate?
- Why would they use this page instead of a search engine's inline answer or their phone? What is the differentiator: no ads, no tracking, offline use, speed?
- Which 10 reference values make up the correctness test, and who owns that list?
- How should invalid input (empty, letters, a lone minus sign) and extreme values (below absolute zero) behave?
- How many decimal places should the output show? Is the 0.1-degree tolerance also the display precision?
- Since deployment stops at staging, how will the intended person ever reach the page? Is production deliberately out of scope?
- Should Kelvin or other scales ever be in scope, or is Celsius/Fahrenheit a firm boundary?

## Sources
- None: no search was run, per the instruction; the only input was the person's request, cited above as "the request".