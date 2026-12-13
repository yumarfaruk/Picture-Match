# Picture Match

A small web tool that suggests Wikimedia Commons pictures for a Wikipedia article.

## Problem
Many articles in smaller-language Wikipedias have no pictures, even when Commons or
other-language versions of the article have good ones. Finding them by hand means
searching several sites and checking licences.

## How it works
1. You enter a language code (e.g. `ha`) and an article title.
2. The tool reads the article and finds its Wikidata item, which identifies the subject
   regardless of language.
3. It collects candidate pictures from:
   - the Wikidata image (P18),
   - the item's Commons category (P373 or the Commons sitelink),
   - the same article in other languages (en, fr, ar, de, es, sw, pt, ru, tr, yo, ig);
     pictures used in more languages rank higher,
   - a Commons file search on the subject's name.
4. It removes pictures already in the article, icons, flags, SVGs, non-photo formats and
   images narrower than 400 px.
5. It shows thumbnails with the reason, licence and author, and a button that copies
   `[[File:...|thumb|caption]]` for pasting into the article.

The second button (Find articles needing pictures) samples random articles and lists those with no lead picture.

The tool is read-only. It never edits any wiki. The only thing stored in the browser is
the interface-language choice (localStorage).

## Limits
- Matching is by subject data, not by looking at the picture. A human must check that a
  picture is relevant and that its licence is acceptable.
- Articles without a Wikidata item only get the text search.
- It does not yet suggest which section a picture belongs in.


## Run locally
Open `index.html` in a browser. There is no build step and no server code: it calls the
public Wikimedia APIs (MediaWiki Action API and Wikidata) directly with `origin=*`.

## Licence
MIT. Pictures suggested by the tool keep their own Commons licences.
