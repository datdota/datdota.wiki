Before starting using the API, please read, understand and agree to the Terms of Service on the [About Page](http://datdota.com/about).

The general goal with the API is that you’ll be able to take almost every page on the site and squeeze an '/api' between the host name and the existing path to get the API equivalent. This means you can meander around finding the data you want with the web version, and easily convert this into a URL to get the data from programmatically.

An example:
- (normal site version) http://datdota.com/drafts?default=true
- (api version) http://datdota.com/api/drafts?default=true

All the existing filters/parameters will work as is — and the API version should use the recently deployed caching layer for speedy responses (where possible). In some cases the data outputted isn’t immediately obvious what it’s represented  —  so you can mostly just compare to the normal site to work out what’s what. This is mostly unavoidable to keep the (already large) responses down in size; or just to make the site's frontend rendering easier.

All of the responses should be application/json, with a 200 HTTP response code. Any User-Agent should work, even though we're hosted on Cloudflare we allow all User-Agent's.

Here’s a list of the queries that are live (in addition to some underlying class objects):

```
noxville@axe:~$ cat UrlMappings.groovy | grep API | cut -d '"' -f 2
/api/players/performances
/api/players/unique-heroes
/api/players/squads
/api/players/hero-combos
/api/players/teams
/api/players/records
/api/casters
/api/items/averages
/api/drafts
/api/ratings
/api/teams/performances
/api/heroes/elo
/api/heroes/head-to-head-elo
/api/heroes/elo-by-phase
/api/heroes/performances
/api/factions/overviews
/api/trivia/streaks
/api/trivia/best-runs
/api/win-expectancy/$feature
```

For pages that you'd like API-ified, please let us know by opening a pull request, or asking on the datdota discord server.