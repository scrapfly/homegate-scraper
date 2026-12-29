<p align="center">
  <a href="https://scrapfly.io/scrapers/homegate"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Homegate Scraper for Python. Property listings and search." width="100%">
  </picture></a>
</p>

# Homegate Scraper for Python

Copy the results URL for your chosen region into `scrape_search`. Use `scrape_properties` for the homes you want to inspect.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-homegate-ch-real-estate-property-data) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/homegate-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [homegate.py](homegate.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_properties` | `urls` | None |
| `scrape_search` | `url`, `scrape_all_pages` | `max_scrape_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"url": "URL", "scrape_all_pages": false, "max_scrape_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "listingType": {
        "type": ["object", "null"],
        "properties": {"type": {"type": ["string", "null"]}}
      },
      "listing": {
        "type": ["object", "null"],
        "properties": {
          "address": {
            "type": ["object", "null"],
            "properties": {
              "geoCoordinates": {"type": ["object", "null"]},
              "locality": {"type": ["string", "null"]},
              "postalCode": {"type": ["string", "null"]},
              "street": {"type": ["string", "null"]}
            }
          },
          "categories": {"type": ["array", "null"], "items": {"type": ["string", "null"]}},
          "characteristics": {
            "type": ["object", "null"],
            "properties": {
              "hasNiceView": {"type": ["boolean", "null"]},
              "hasBalcony": {"type": ["boolean", "null"]},
              "hasElevator": {"type": ["boolean", "null"]},
              "livingSpace": {"type": ["integer", "null"]},
              "numberOfRooms": {"type": ["number", "null"]},
              "floor": {"type": ["integer", "null"]},
              "isQuiet": {"type": ["boolean", "null"]},
              "yearBuilt": {"type": ["integer", "null"]},
              "hasGarage": {"type": ["boolean", "null"]}
            }
          },
          "id": {"type": ["string", "null"]},
          "localization": {
            "type": ["object", "null"],
            "properties": {"de": {"type": "object"}, "primary": {"type": ["string", "null"]}}
          },
          "meta": {
            "type": ["object", "null"],
            "properties": {"createdAt": {"type": ["string", "null"]}}
          },
          "offerType": {"type": ["string", "null"]},
          "platforms": {"type": ["array", "null"], "items": {"type": "string"}},
          "prices": {
            "type": ["object", "null"],
            "properties": {
              "rent": {"type": ["object", "null"]},
              "currency": {"type": ["string", "null"]}
            }
          }
        }
      },
      "listingCard": {
        "type": ["object", "null"],
        "properties": {"size": {"type": ["string", "null"]}}
      },
      "id": {"type": "string"}
    }
  }
}
```

<details>
<summary><code>scrape_properties</code> · localization, lister, characteristics, address</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "localization": {
        "type": ["object", "null"],
        "properties": {
          "de": {
            "type": ["object", "null"],
            "properties": {
              "text": {"type": ["object", "null"]},
              "attachments": {"type": ["array", "null"]}
            }
          },
          "primary": {"type": ["string", "null"]}
        }
      },
      "lister": {
        "type": ["object", "null"],
        "properties": {
          "primary": {"type": ["string", "null"]},
          "website": {
            "type": ["object", "null"],
            "properties": {"value": {"type": ["string", "null"]}}
          },
          "id": {"type": ["string", "null"]},
          "allowToContact": {"type": ["boolean", "null"]}
        }
      },
      "characteristics": {
        "type": ["object", "null"],
        "properties": {
          "livingSpace": {"type": ["integer", "null"]},
          "numberOfRooms": {"type": ["number", "null"]}
        }
      },
      "address": {
        "type": ["object", "null"],
        "properties": {
          "country": {"type": ["string", "null"]},
          "geoDistances": {
            "type": ["array", "null"],
            "items": {
              "type": ["object", "null"],
              "properties": {
                "distance": {"type": ["integer", "null"]},
                "geoTag": {"type": ["string", "null"]}
              }
            }
          },
          "geoTags": {"type": ["array", "null"], "items": {"type": ["string", "null"]}},
          "street": {"type": ["string", "null"]},
          "postalCode": {"type": ["string", "null"]},
          "locality": {"type": ["string", "null"]},
          "geoCoordinates": {
            "type": ["object", "null"],
            "properties": {
              "accuracy": {"type": ["string", "null"]},
              "manual": {"type": ["boolean", "null"]},
              "latitude": {"type": ["number", "null"]},
              "longitude": {"type": ["number", "null"]}
            }
          }
        }
      },
      "externalIds": {
        "type": ["object", "null"],
        "properties": {
          "internalReferenceId": {"type": ["string", "null"]},
          "displayReferenceId": {"type": ["string", "null"]},
          "refObject": {"type": ["string", "null"]},
          "displayPropertyReferenceId": {"type": ["string", "null"]},
          "propertyReferenceId": {"type": ["string", "null"]}
        }
      },
      "contactForm": {
        "type": ["object", "null"],
        "properties": {
          "size": {"type": ["string", "null"]},
          "deliveryFormat": {"type": ["string", "null"]}
        }
      },
      "version": {"type": ["string", "null"]},
      "platform": {"type": ["array", "null"], "items": {"type": ["string", "null"]}},
      "offerType": {"type": ["string", "null"]},
      "meta": {
        "type": ["object", "null"],
        "properties": {
          "createdAt": {"type": ["string", "null"]},
          "updatedAt": {"type": ["string", "null"]},
          "source": {"type": ["string", "null"]}
        }
      },
      "id": {"type": "string"},
      "categories": {"type": ["array", "null"], "items": {"type": ["string", "null"]}},
      "prices": {
        "type": ["object", "null"],
        "properties": {
          "rent": {
            "type": ["object", "null"],
            "properties": {
              "area": {"type": ["string", "null"]},
              "interval": {"type": ["string", "null"]},
              "net": {"type": ["integer", "null"]},
              "gross": {"type": ["integer", "null"]}
            }
          },
          "currency": {"type": ["string", "null"]}
        }
      },
      "valueAddedServices": {
        "type": ["object", "null"],
        "properties": {"isTenantPlusListing": {"type": ["boolean", "null"]}}
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/homegate-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
