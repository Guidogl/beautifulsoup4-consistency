# BeautifulSoup patterns — deep reference

Target: bs4 4.12+ with a deliberately chosen parser. Read this when a SKILL.md rule needs
justification or when tree behavior surprises you.

## 1. Parser selection

| Parser | Install | Speed | Leniency behavior |
| --- | --- | --- | --- |
| `"html.parser"` | stdlib | medium | lenient, minimal fixing; keeps source structure closely |
| `"lxml"` | `pip install lxml` | fastest | aggressive normalization (adds html/body, fixes nesting) |
| `"lxml-xml"` / `"xml"` | lxml | fastest | XML mode: case-sensitive, namespaces, no HTML fixing |
| `"html5lib"` | `pip install html5lib` | slowest | exactly what browsers build (spec algorithm) |

- Divergence shows on *broken* markup: unclosed `<li>`, stray `</td>`, misnested tags.
  If scraping a messy site must match what a browser sees, use `html5lib`; otherwise pick
  lxml (speed) or html.parser (zero deps) and pin it project-wide.
- XML documents must use the XML parser — HTML parsers lowercase tags and drop
  self-closing semantics, silently breaking `<Order><Item/></Order>` queries.
- Fragments: HTML parsers may wrap or relocate elements (`<td>` without a table is
  dropped by lxml). Parse fragments with `html.parser` or wrap them in the needed context.

## 2. Search API

### find / find_all filters

```python
import re

soup.find_all("a")                                   # by tag
soup.find_all(["h1", "h2"])                          # any of
soup.find_all(href=True)                             # attribute presence
soup.find_all("a", href=re.compile(r"^/products/")) # regex on attribute
soup.find_all("div", class_="card")                  # class (multi-valued match)
soup.find_all(attrs={"data-id": "42"})               # names that clash w/ kwargs
soup.find_all(string=re.compile("Out of stock"))     # text nodes (returns strings!)
soup.find_all(lambda t: t.name == "p" and not t.attrs)  # callable
soup.find_all("li", limit=10)
soup.find_all("li", recursive=False)                 # direct children only
```

- `string=` results are `NavigableString`s, not tags — `.parent` to get the element.
- `class_="btn"` matches any element whose class *list* contains `btn`. To match an exact
  set, compare `set(tag.get("class", []))`.
- `find` ≡ `find_all(..., limit=1)[0] or None` — the None is the part people forget.

### CSS selectors (select / select_one)

Powered by `soupsieve`, full CSS4 selectors:

```python
soup.select("table#prices tbody > tr")
soup.select("a[href^='https://']:not(.internal)")
soup.select("li:nth-child(odd)")
soup.select_one("meta[property='og:title']")
```

Not supported: jQuery extensions (`:contains` works via soupsieve's `:-soup-contains()`
if needed — prefer find with string=). `select` always returns a list (possibly empty);
`select_one` returns `None` on miss.

### Choosing between them

- Structure/descent/position → CSS.
- Regex, callables, attribute presence, text matching, `recursive=False` → find family.
- Mixing is fine across purposes; what the skill forbids is using both arbitrarily for
  the same kind of query in one codebase.

## 3. Navigation

| Accessor | Returns | Note |
| --- | --- | --- |
| `.contents` / `.children` | list / iterator of *all* nodes | includes whitespace NavigableStrings and Comments |
| `.descendants` | all nodes, depth-first | same caveat |
| `.parent` / `.parents` | enclosing elements | `.parents` ends at the soup object |
| `.next_sibling` / `.previous_sibling` | adjacent *node* | usually a "\n" text node first! |
| `.find_next_sibling("tr")` | adjacent *element* matching | the safe sibling accessor |
| `.next_element` | next node in document order | crosses tag boundaries |

The sibling trap, concretely:

```python
row.next_sibling           # often "\n"
row.next_sibling.next_sibling   # fragile
row.find_next_sibling("tr")     # correct
```

## 4. Text extraction

| Accessor | Behavior |
| --- | --- |
| `.string` | the single text child, or **None** if 0 or 2+ children |
| `.strings` | generator of all text nodes |
| `.stripped_strings` | same, whitespace-stripped, empties dropped |
| `.get_text()` | all text concatenated |
| `.get_text(" ", strip=True)` | joined with separator, stripped — the workhorse |
| `.text` | property alias of `.get_text()` — fine, but parameterless |

Tables, canonically:

```python
rows = [
    [cell.get_text(strip=True) for cell in tr.find_all(["td", "th"])]
    for tr in table.select("tr")
]
```

(For data analysis, `pandas.read_html` is often the better tool — say so when relevant.)

## 5. Attributes

- `tag["id"]` raises `KeyError`; `tag.get("id")` returns `None`; `tag.attrs` is the dict.
- Multi-valued attributes (`class`, `rel`) come back as **lists**; most others as strings.
  `" ".join(tag.get("class", []))` to reconstruct.
- `tag.get("href")` may be relative — resolve with `urllib.parse.urljoin(base_url, href)`
  before storing; forgetting this is the classic broken-links bug in scrapers.

## 6. Modifying the tree

```python
for ad in soup.select(".ad, script, style"):
    ad.decompose()                    # remove + free

tag.unwrap()                          # keep children, drop the tag
tag.replace_with(new_tag_or_string)
new = soup.new_tag("a", href="/x"); new.string = "link"
tag.append(new); tag.insert(0, soup.new_string("prefix"))
```

- `extract()` removes and *returns* the node (reusable); `decompose()` destroys it.
- Clean-text pipelines: decompose `script`/`style` first, then `get_text(" ", strip=True)`.
- Serialize with `str(soup)` or `soup.prettify()` (prettify inserts whitespace — don't
  round-trip content where whitespace is significant).

## 7. Encoding

- Feed **bytes** when you have them: `BeautifulSoup(resp.content, "lxml")` lets bs4 use
  the declared `<meta charset>` and chardet-style detection (`from_encoding=` to force).
- `requests`: `resp.text` uses the HTTP header charset and falls back to ISO-8859-1 —
  mojibake (`â€™`) means decode happened wrong upstream; prefer `resp.content` into bs4.
- Output: `soup.encode("utf-8")` / `str(soup)` is unicode; `soup.original_encoding`
  tells you what was detected.

## 8. Performance

- `SoupStrainer` parses only matching elements — big docs, narrow extraction:

  ```python
  from bs4 import SoupStrainer
  links = BeautifulSoup(html, "lxml", parse_only=SoupStrainer("a", href=True))
  ```

- lxml parser ≫ html.parser ≫ html5lib for speed; for very large batch jobs consider
  `lxml.html` + XPath directly and say so.
- Compile regexes used in filters once, outside loops.

## 9. Review checklist

1. Constructor without an explicit parser → pin it.
2. `.find(...).text` / chained subscripts off possibly-None → guard or select_one+check.
3. `tag["attr"]` on optional attributes → `.get`.
4. `.string` on container elements; `.text` joins without separator.
5. `findAll`/bs3 camelCase; `text=` → `string=`.
6. `next_sibling` arithmetic → `find_next_sibling(name)`.
7. Relative hrefs stored without urljoin.
8. Scraping JS-rendered content with bs4 → flag, switch tools.
9. Full-class-string matching → class list semantics.
10. Fragment parsing through lxml table-dropping → html.parser or full document.
