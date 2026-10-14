# [Thelia] JSONL product import format

The Thelia 3 module "JsonLinesImporter" (`thelia/json-lines-importer-module`) imports products into a Thelia shop from a JSON Lines file (`.jsonl`).

Each line of the file is a product object, written as a standalone JSON object.

This document describes the schema of a product object and how the module writes it to the shop. The back-office import wizard, the console command and the installation are described in the README of the module.

## Preamble

- **A product is identified by its reference `ref`**, matching `product.ref` (unique) in Thelia. An existing product is updated, a missing one is created; the step 3 options "Create the products missing from the shop" and "Update the existing products" disable either.
- **Prices exclude taxes**.
- **Currencies are identified by an ISO 4217 code** (e.g. `"EUR"`) that exists in Thelia as `currency.code`.
- **Each line is validated against the JSON Schema** (see below). A line that does not match is reported and never imported. The schema accepts no key it does not declare, at any level.
- **The file is UTF-8**. A line that is not valid UTF-8 (a Windows-1252 export, for instance) is reported as invalid.
- **Collection semantics**:
	- key present:
		- with a collection = the values are replaced as a whole;
		- `null` = the existing values are removed (emptied).
	- key absent = the values are left unchanged.
	- 📌 Importing collections can be replayed, as it is idempotent: replaying a file creates no duplicate.
	- 📌 Exceptions: `categories: null` and `variants: null` are ignored with a warning; variants missing from the file are hidden, never deleted.
- **A key unticked at step 2 of the wizard counts as absent**: the data is left unchanged in the shop.
- **A default value only applies on creation.** On update, an absent key changes nothing.

> 📔 `Collection`: list of values (JSON array)

## `{}`: Product _(the product object)_

The data at the root of the object of a line concerns the product.
A product object has the entries:
- `ref`: the product reference _(the identity key, required, unique in the file)_
- `visible`: the visibility of the product in the shop
- `virtual`: the product is virtual (intangible)
- `position`: the position of the product on the shelf

📌 Without a `visible` key, a created product is hidden, unless the step 3 option "Created products are visible when the line has no "visible" key" is ticked.

📌 `position: null` leaves the position unchanged.

📌 The product title is always written on creation; without a title, the reference is used as the title. On an existing product, the title is only written when its box is ticked at step 2 (unticked by default).

## Product without variants

A product object does not need variants: a line of the JSONL can be written without any.
In that case, the sale element (PSE) data sits directly at the root of the product object and feeds the default sale element of the product.
The sale element entries that can be set at the root of the object, independently of variants, are:
- `ean_code`: the EAN code
- `quantity`: the stock quantity
- `weight`: the weight of the product _(in kg)_
- `newness`: the product is new
- `promo`: the product is shown on sale
- `price`: the price excluding taxes in the default currency of the shop
- `promo_price`: the sale price excluding taxes in the default currency
- `prices`: the prices of the product by currency

📌 If these entries are set on a product with variants, that is with a `variants` entry, they are used as default values of the variants: an entry present at the root of the product object but absent from an item of `variants` applies to that variant.

📌 Without `promo_price`, the sale price equals `price` on creation; on update, it is left unchanged.

📌 A `prices` entry in the default currency wins over `price` and `promo_price`.

> 📔 `PSE` = "Product Sale Element", the sale element of a product

## `prices`: Prices by currency

Prices by currency are a collection set:
- either at the root of the product object, for the prices of a product by currency;
- or inside an item of `variants`, for the prices of a variant by currency.

An item of the price collection always has a `currency` entry giving the currency (as an ISO code) and contains:
- for a price computed from the default currency:
	- `from_default_currency` set to `true`;
- otherwise the entries:
	- `price`: the price excluding taxes of the product or variant in that currency
	- `promo_price`: the sale price excluding taxes of the product or variant in that currency _(default: `price`)_

📌 When `price` is set, `from_default_currency` is ignored and is `false`.

📌 Without `price`, the item is `from_default_currency: true`, even when the key is absent; `promo_price` is then ignored.

📌 A line is invalid when an item:
- has `from_default_currency` set to `false` without `price`;
- has no `currency`, or a `currency` that is not a three-letter uppercase ISO code.

📌 An ISO code unknown to the shop is ignored with a warning; the line is still imported.

📌 Currencies missing from the collection are removed from the product or the variant.

## Referentials: mapping of titles

The tax rule, the categories, the brand, the features and their values, the attributes and their values are designated by their name (`title`), never by an id.

At step 3 of the wizard, each title found in the file is associated with an existing element of the shop, created hidden, or ignored. These choices are memorized for the next imports.

📌 Without a memorized choice, a title is looked up as is (leading and trailing spaces removed) in the default locale of the shop. The title used is the one of the default locale, else the first title of the `i18n` block.

📌 A feature value or an attribute value is looked up under its feature or attribute.

📌 A title that matches nothing is reported with a warning.

📌 The console command never creates a referential element.

## `tax_rule`: Tax rule

The tax rule of a product is set in the JSON under the `tax_rule` entry.
A tax rule is designated by its name (`title`).
The tax rule is optional.

📌 When the tax rule of a product is not set, the default tax rule of the shop is assigned on creation; on update, the rule is left unchanged. `tax_rule: null` assigns the default rule.

📌 The import never creates a tax rule: an unknown title gives the default rule on creation and leaves the rule unchanged on update.

📌 The `rate` entry is accepted by the schema but not read.

## `categories`: Categories

The categories of a product are set in the JSON under the `categories` entry.
Categories are a **collection** _(array)_.
A category has 2 sub-entries/keys:
- `title`: the name of the category
- `default`: the "default category" of the product

A category is designated by its name (`title`).
Only one category can be marked `default: true`.

📌 When none of the categories of the product is marked as "default category", the first category found in the shop is the "default category" of the product.

📌 A product created without any category found goes into the fallback category chosen at step 2; without a fallback category, the line fails.

📌 `categories: null` is ignored with a warning.

## `brand`: Brand

The brand of a product is set in the JSON under the `brand` entry.
A brand has one sub-entry/key:
- `title`: the name of the brand

A brand is designated by its name (`title`).
The brand is optional; `brand: null` removes the brand from the product.

## `features`: Features

The features of a product are set in the JSON under the `features` entry.
Features are a **collection** _(array)_.
A feature has 2 sub-entries/keys:
- `feature`: the feature
	- `.title` _(i18n)_: the name of the feature
- `value`: the value of the feature
	- `.title` _(i18n)_: the label of the feature value
	- `.free`: the feature value is a free value

Each of these entries (`feature` and `value`) is designated by a name (`title`).
The feature value can be declared as a "free value" with `free`.

📌 By default, a feature value is not a "free value" (`free: false`).

📌 A free value becomes a feature value of its own for the product, translatable; it does not go through the step 3 mapping and it is reused at the next import.

📌 Features missing from the collection are removed from the product.

## `variants`: Variants

The variants of a product are set in the JSON under the `variants` entry.
Variants are a **collection** _(array)_.
A variant has the sub-entries/keys:
- `ref`: the reference of the variant
- `ean_code`: the EAN code
- `default`: whether this is the default variant of the product
- `visible`: whether the variant is visible (default `true`)
- `quantity`: the stock quantity of the variant
- `weight`: the weight of the variant
- `newness`: whether the variant is new (default `false`)
- `promo`: the variant is shown on sale
- `price`: the price excluding taxes of the variant in the default currency
- `promo_price`: the sale price excluding taxes of the variant in the default currency
- `prices`: the prices of the variant by currency
- `combination`: the attribute combination of the variant
- `images`: the images of the variant

📌 Variants are matched by their `ref`: a matched variant keeps its id; a variant missing from the file is hidden, never deleted; a hidden variant that comes back in the file is shown again.

📌 The `ref` of a variant is optional only for a product with a single variant: it then takes the reference of the product. With several variants, a missing `ref` makes the line invalid.

📌 The default variant is the first one marked `default: true`, else the first of the list. Only one variant can be marked `default: true`.

📌 An absent or empty `combination` removes the existing attribute combination of the variant.

📌 The images of a variant must be in the list of images of the product, under the `images` entry at the root of the product object, and are referenced by the value of the `_key` key of the image in that `images` entry. An unknown `_key` makes the line invalid.

📌 `variants: null` is ignored with a warning; `variants: []` counts as an absent key.

## `images`: Images

The images of a product are set in the JSON under the `images` entry.
Images are a **collection** _(array)_.
An image has the entries:
- `_key`: the internal code of the image within the product object
- `source`: URL or path of the image
- `visible`: the visibility of the image in the shop (default `true`)
- `position`: the position of the image in the list of images of the product
- `title` _(i18n)_: the name/title of the image
- `chapo` _(i18n)_: the lead text of the image description
- `description` _(i18n)_: the caption of the image
- `postscriptum` _(i18n)_: the text below the image description

📌 The `_key` entry is used to reference images from variants.

📌 Without `position`, an image takes its rank in the list.

📌 Accepted formats: JPEG, PNG, GIF, WebP.

📌 See "Media: sources and matching".

## `documents`: Documents

The documents of a product are set in the JSON under the `documents` entry.
Documents are a **collection** _(array)_.
A document has the entries:
- `source`: URL or path of the document
- `visible`: the visibility of the document in the shop (default `true`)
- `position`: the position of the document in the list of documents of the product
- `title` _(i18n)_: the name/title of the document
- `chapo` _(i18n)_: the lead text of the document description
- `description` _(i18n)_: the caption of the document
- `postscriptum` _(i18n)_: the text below the document description

📌 Without `position`, a document takes its rank in the list.

📌 Accepted format: PDF.

📌 See "Media: sources and matching".

## `videos`: Videos

The videos of a product are set in the JSON under the `videos` entry.
Videos are a **collection** _(array)_.
A video has the entries:
- `source`: a YouTube, Vimeo or Dailymotion address, or a video file (URL or path)
- `visible`: the visibility of the video in the shop (default `true`)
- `position`: the order of the video among the videos of the product
- `title` _(i18n)_: the name/title of the video
- `alt` _(i18n)_: the accessible name of the video player
- `chapo` _(i18n)_: the lead text of the video description
- `description` _(i18n)_: the description of the video
- `postscriptum` _(i18n)_: the text below the video description

📌 Videos become the product videos of the Thelia core (`product_video`, Thelia 3.2 or later), shown in the product gallery after the images.

📌 Only the platforms enabled in the shop are accepted (configuration variable `video_providers`). A video file is a public address whose path ends with `.mp4`, `.m4v`, `.webm`, `.ogv` or `.ogg`, or a path in the directory of the videos declared at step 3; it is kept only if its detected type is accepted by the shop (`video_upload_allowed_mime_types`). Any other address is reported and ignored.

📌 A platform video is matched by its platform and id (`youtu.be/x` and `watch?v=x` are the same video), a file by its source.

📌 `position` only sorts the videos among themselves: they are placed after the images and after the videos added by hand.

📌 A collection where no video is valid leaves the current videos in place.

📌 The `group` entry, used by the former Thelia Blocks destination, is still accepted by the schema but it is deprecated and ignored.

## Media: sources and matching

Images, documents and video files share the same rules:
- a URL is downloaded from a public address only (private, loopback and link-local addresses are refused, redirections included);
- a path is read on the server, only inside the directory declared at step 3, itself under `local/import/`;
- the file is stored with the extension of its detected type, never the one of its source name;
- an image or a document weighs 20 MB at most and is fetched in 60 seconds at most; a video file, 200 MB and 10 minutes;
- a media is matched by its source, remembered by the module: a known source is not downloaded again;
- only the media the module imported are removed when they leave the file; a media added by hand is never touched;
- a media that cannot be fetched is reported with a warning and skipped.

## `accessories`: Accessories

The accessories of a product are set in the JSON under the `accessories` entry.
Accessories are a **collection** _(array)_.
An accessory has the entries:
- `ref`: the reference of the product used as an accessory of the product
- `position`: the position of the accessory _(default: its rank in the list)_

📌 Accessories are written after every line of the file: an accessory can reference a product created further down the file.

📌 An unknown reference, or the reference of the product itself, is reported with a warning.

📌 Only relations of the "accessory" type are written and replaced; the other relations between products (cross-selling, up-selling, types declared by the merchant) are left untouched.

## `i18n`: Translatable content

### Structure & behaviour

- 2 possible behaviours:
	1. _without `i18n`, in a single language_;
		The key/value pairs sit directly under the entry, at the root of the object
		→ `{ "<field>": "<value>" }`
		📌 uses the default `lang.locale` configured in the Thelia shop
	2. _with `i18n` and one or more locale block(s)_;
		The locale blocks under `i18n` are indexed by the Thelia locale (`lang.locale`, e.g. `fr_FR`)
		→ `{ "i18n" : { "<locale>": { "<field>": "<value>" } } }`.
		- One locale of a locale block = one `*_i18n` row.
		- An absent locale is left untouched.
		- A locale unknown to the shop, or unticked at step 2, is ignored.

📌 A `null` value empties the field, except the product title: a `null` title is ignored with a warning.

📌 A new translation without a title takes the title of the default locale, else the reference of the product.

### Translatable JSON entries

> `product.` is the root object of a line of the JSONL (= `{}`).

- **Product**: `product` || `product.i18n.<locale>`
	- `title`: the name of the product
	- `chapo`: the lead text of the product description
	- `description`: the description of the product _(HTML)_
	- `postscriptum`: the text below the product description
	- `meta_title`: the SEO title metadata of the product page
	- `meta_description`: the SEO description metadata of the product
	- `meta_keywords`: the SEO keywords metadata of the product
	- `url`: the former address of the product page

- **Features**: `product.features[]`
	- `feature.title` || `feature.i18n.<locale>.title`: the name of the feature
	- `value.title` || `value.i18n.<locale>.title`: the value of the feature

- **Variant combinations**: `product.variants[].combination[]`
	- `attribute.title` || `attribute.i18n.<locale>.title`: the name of the attribute
	- `value.title` || `value.i18n.<locale>.title`: the value of the attribute

- **Images**: `product.images[]` || `product.images[].i18n.<locale>`
	- `title`: the name of the image
	- `description`: the caption of the image
	- `chapo`: the lead text of the image description
	- `postscriptum`: the text below the image description

- **Documents**: `product.documents[]` || `product.documents[].i18n.<locale>`
	- `title`: the name of the document
	- `description`: the caption of the document
	- `chapo`: the lead text of the document description
	- `postscriptum`: the text below the document description

- **Videos**: `product.videos[]` || `product.videos[].i18n.<locale>`
	- `title`: the name/title of the video
	- `alt`: the accessible name of the video player
	- `chapo`: the lead text of the video description
	- `description`: the description of the video
	- `postscriptum`: the text below the video description

### Example

In a shop whose default locale is `fr_FR`, the name of a product (`title`) is set:
- either under the `title` entry;
- or under an `i18n.fr_FR.title` entry.

Both entries hold the same data.
The value in the `i18n` locale block wins.

## `url`: Former address of the product

The `url` entry holds the former address of the product page, for instance the one of the previous shop. It becomes a 301 redirection to the current URL of the product, in the `rewriting_url` table.
The address can be set by locale under the `i18n` sub-entry/key of the product object.
- `url` || `i18n.<locale>.url`: former address of the product page

📌 The address is reduced to its path (scheme, host, query and fragment removed), decoded, then stored with and without its trailing slash.

📌 An address that is empty, contains `+`, is longer than 255 bytes or is not valid UTF-8 is refused.

📌 An address a page of the shop answers is never taken and is reported: the back office and the API (`admin`, `api`), a route of the shop or of a module, a template of the active front theme (`login`, `register`, `search`…). An address already used by another page is reported and ignored as well.

📌 The import does not change the current URL of the product: on creation, Thelia generates it from the product title.

## HTML cleaning

The HTML of the `chapo`, `description` and `postscriptum` fields of the product, of its images and of its documents is cleaned before it is written: what could run in a browser (scripts, event attributes, `javascript:` links, frames, forms, style attributes) is removed, and each cleaned field is reported.

📌 The step 3 option "Trust the HTML of the file" writes the HTML as is. Tick it only for a file you trust: the front theme prints these fields without escaping them.

📌 SEO fields (`meta_*`), free feature values and video texts are not cleaned.

## JSONL

### JSON Lines

→ https://jsonlines.org/
→ https://github.com/wardi/jsonlines

### JSON Schema of a product object

The schema below is an exact copy of `Config/schema/product-import-1.0.json`, the file of the module that is authoritative.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:thelia:json-lines-importer:product-import:1.0",
  "title": "Product object of a line of a Thelia JSON Lines import",
  "description": "One line of the file is one product object. Prices exclude taxes. Collections: an array replaces the whole collection, null empties it, an absent key leaves it unchanged.",
  "type": "object",
  "required": ["ref"],
  "additionalProperties": false,
  "properties": {
    "ref": { "$ref": "#/$defs/reference", "description": "product.ref, identity key (created or updated)." },
    "visible": { "type": "boolean", "default": false },
    "virtual": { "type": "boolean", "default": false },
    "position": { "type": ["integer", "null"], "default": 0 },

    "title": { "$ref": "#/$defs/nullableString" },
    "chapo": { "$ref": "#/$defs/nullableString" },
    "description": { "$ref": "#/$defs/nullableString", "description": "HTML accepted." },
    "postscriptum": { "$ref": "#/$defs/nullableString" },
    "meta_title": { "$ref": "#/$defs/nullableString" },
    "meta_description": { "$ref": "#/$defs/nullableString" },
    "meta_keywords": { "$ref": "#/$defs/nullableString" },
    "url": { "$ref": "#/$defs/nullableString", "description": "Former address of the product page, written to rewriting_url as a 301 redirection." },
    "i18n": {
      "$ref": "#/$defs/i18nBlock",
      "description": "Translatable content by locale; wins over the same keys at the root.",
      "additionalProperties": false,
      "patternProperties": {
        "^[a-z]{2}_[A-Z]{2}$": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "title": { "$ref": "#/$defs/nullableString" },
            "chapo": { "$ref": "#/$defs/nullableString" },
            "description": { "$ref": "#/$defs/nullableString" },
            "postscriptum": { "$ref": "#/$defs/nullableString" },
            "meta_title": { "$ref": "#/$defs/nullableString" },
            "meta_description": { "$ref": "#/$defs/nullableString" },
            "meta_keywords": { "$ref": "#/$defs/nullableString" },
            "url": { "$ref": "#/$defs/nullableString" }
          }
        }
      }
    },

    "ean_code": { "$ref": "#/$defs/nullableString" },
    "quantity": { "type": "number", "default": 0 },
    "weight": { "type": "number", "minimum": 0, "default": 0 },
    "newness": { "type": "boolean", "default": false },
    "promo": { "type": "boolean", "default": false },
    "price": { "$ref": "#/$defs/amount" },
    "promo_price": { "$ref": "#/$defs/amount" },
    "prices": { "$ref": "#/$defs/prices" },

    "tax_rule": {
      "type": ["object", "null"],
      "description": "Absent: the default tax rule of the shop.",
      "additionalProperties": false,
      "required": ["title"],
      "properties": {
        "title": { "$ref": "#/$defs/label" },
        "rate": { "type": "number", "minimum": 0 }
      }
    },

    "categories": {
      "type": ["array", "null"],
      "description": "Without default:true, the first category is the default category.",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["title"],
        "properties": {
          "title": { "$ref": "#/$defs/label" },
          "default": { "type": "boolean" }
        }
      },
      "not": { "$ref": "#/$defs/severalDefaults" }
    },

    "brand": {
      "type": ["object", "null"],
      "additionalProperties": false,
      "required": ["title"],
      "properties": {
        "title": { "$ref": "#/$defs/label" }
      }
    },

    "features": {
      "type": ["array", "null"],
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["feature", "value"],
        "properties": {
          "feature": {
            "type": "object",
            "additionalProperties": false,
            "anyOf": [{ "required": ["title"] }, { "required": ["i18n"] }],
            "properties": {
              "title": { "$ref": "#/$defs/label" },
              "i18n": { "$ref": "#/$defs/titleI18n" }
            }
          },
          "value": {
            "type": "object",
            "additionalProperties": false,
            "anyOf": [{ "required": ["title"] }, { "required": ["i18n"] }],
            "properties": {
              "title": { "$ref": "#/$defs/label" },
              "i18n": { "$ref": "#/$defs/titleI18n" },
              "free": { "type": "boolean", "default": false }
            }
          }
        }
      }
    },

    "variants": {
      "type": ["array", "null"],
      "items": { "$ref": "#/$defs/variant" },
      "not": { "$ref": "#/$defs/severalDefaults" }
    },

    "images": {
      "type": ["array", "null"],
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["source"],
        "properties": {
          "_key": { "type": "string", "minLength": 1, "description": "Technical key, referenced by variants[].images." },
          "source": { "$ref": "#/$defs/source" },
          "visible": { "type": "boolean", "default": true },
          "position": { "type": ["integer", "null"] },
          "title": { "$ref": "#/$defs/nullableString" },
          "chapo": { "$ref": "#/$defs/nullableString" },
          "description": { "$ref": "#/$defs/nullableString" },
          "postscriptum": { "$ref": "#/$defs/nullableString" },
          "i18n": { "$ref": "#/$defs/mediaI18n" }
        }
      }
    },

    "documents": {
      "type": ["array", "null"],
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["source"],
        "properties": {
          "source": { "$ref": "#/$defs/source" },
          "visible": { "type": "boolean", "default": true },
          "position": { "type": ["integer", "null"] },
          "title": { "$ref": "#/$defs/nullableString" },
          "chapo": { "$ref": "#/$defs/nullableString" },
          "description": { "$ref": "#/$defs/nullableString" },
          "postscriptum": { "$ref": "#/$defs/nullableString" },
          "i18n": { "$ref": "#/$defs/mediaI18n" }
        }
      }
    },

    "videos": {
      "type": ["array", "null"],
      "description": "Videos of the product (ProductVideo model of the core): a YouTube, Vimeo or Dailymotion address, or a video file (mp4, webm, ogv) by URL or path on the server. Placed after the images of the product.",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["source"],
        "properties": {
          "source": { "$ref": "#/$defs/source" },
          "visible": { "type": "boolean", "default": true },
          "position": { "type": ["integer", "null"], "description": "Order of the videos among themselves." },
          "title": { "$ref": "#/$defs/nullableString" },
          "alt": { "$ref": "#/$defs/nullableString", "description": "Accessible name of the player." },
          "chapo": { "$ref": "#/$defs/nullableString" },
          "description": { "$ref": "#/$defs/nullableString" },
          "postscriptum": { "$ref": "#/$defs/nullableString" },
          "group": { "$ref": "#/$defs/nullableString", "deprecated": true, "description": "Deprecated, ignored (former Thelia Blocks destination)." },
          "i18n": {
            "$ref": "#/$defs/i18nBlock",
            "additionalProperties": false,
            "patternProperties": {
              "^[a-z]{2}_[A-Z]{2}$": {
                "type": "object",
                "additionalProperties": false,
                "properties": {
                  "title": { "$ref": "#/$defs/nullableString" },
                  "alt": { "$ref": "#/$defs/nullableString" },
                  "chapo": { "$ref": "#/$defs/nullableString" },
                  "description": { "$ref": "#/$defs/nullableString" },
                  "postscriptum": { "$ref": "#/$defs/nullableString" },
                  "group": { "$ref": "#/$defs/nullableString", "deprecated": true }
                }
              }
            }
          }
        }
      }
    },

    "accessories": {
      "type": ["array", "null"],
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["ref"],
        "properties": {
          "ref": { "$ref": "#/$defs/reference" },
          "position": { "type": ["integer", "null"] }
        }
      }
    }
  },

  "$defs": {
    "reference": { "type": "string", "minLength": 1, "pattern": "\\S" },
    "label": { "type": "string", "minLength": 1, "pattern": "\\S" },
    "nullableString": { "type": ["string", "null"] },
    "source": { "type": "string", "minLength": 1, "description": "URL or path of the file." },
    "amount": { "type": "number", "minimum": 0, "description": "Amount excluding taxes." },

    "i18nBlock": {
      "type": "object",
      "minProperties": 1,
      "propertyNames": { "pattern": "^[a-z]{2}_[A-Z]{2}$" }
    },

    "titleI18n": {
      "$ref": "#/$defs/i18nBlock",
      "additionalProperties": false,
      "patternProperties": {
        "^[a-z]{2}_[A-Z]{2}$": {
          "type": "object",
          "additionalProperties": false,
          "required": ["title"],
          "properties": { "title": { "$ref": "#/$defs/label" } }
        }
      }
    },

    "mediaI18n": {
      "$ref": "#/$defs/i18nBlock",
      "additionalProperties": false,
      "patternProperties": {
        "^[a-z]{2}_[A-Z]{2}$": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "title": { "$ref": "#/$defs/nullableString" },
            "chapo": { "$ref": "#/$defs/nullableString" },
            "description": { "$ref": "#/$defs/nullableString" },
            "postscriptum": { "$ref": "#/$defs/nullableString" }
          }
        }
      }
    },

    "severalDefaults": {
      "type": "array",
      "contains": { "type": "object", "required": ["default"], "properties": { "default": { "const": true } } },
      "minContains": 2
    },

    "prices": {
      "type": ["array", "null"],
      "description": "Prices by currency. from_default_currency defaults to true, and to false when price is present (price wins). Without price, promo_price is ignored.",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["currency"],
        "if": { "required": ["from_default_currency"], "properties": { "from_default_currency": { "const": false } } },
        "then": { "required": ["price"] },
        "properties": {
          "currency": { "type": "string", "pattern": "^[A-Z]{3}$", "description": "ISO 4217 code existing in currency.code." },
          "price": { "$ref": "#/$defs/amount" },
          "promo_price": { "$ref": "#/$defs/amount" },
          "from_default_currency": { "type": "boolean", "default": true }
        }
      }
    },

    "attributeLabel": {
      "type": "object",
      "additionalProperties": false,
      "anyOf": [{ "required": ["title"] }, { "required": ["i18n"] }],
      "properties": {
        "title": { "$ref": "#/$defs/label" },
        "i18n": { "$ref": "#/$defs/titleI18n" }
      }
    },

    "variant": {
      "type": "object",
      "description": "Sale element. Its absent fields take the values of the root of the product.",
      "additionalProperties": false,
      "properties": {
        "ref": { "$ref": "#/$defs/reference" },
        "ean_code": { "$ref": "#/$defs/nullableString" },
        "default": { "type": "boolean", "default": false },
        "visible": { "type": "boolean", "default": true },
        "quantity": { "type": "number", "default": 0 },
        "weight": { "type": "number", "minimum": 0, "default": 0 },
        "newness": { "type": "boolean", "default": false },
        "promo": { "type": "boolean", "default": false },
        "price": { "$ref": "#/$defs/amount" },
        "promo_price": { "$ref": "#/$defs/amount" },
        "prices": { "$ref": "#/$defs/prices" },
        "combination": {
          "type": ["array", "null"],
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["attribute", "value"],
            "properties": {
              "attribute": { "$ref": "#/$defs/attributeLabel" },
              "value": { "$ref": "#/$defs/attributeLabel" }
            }
          }
        },
        "images": {
          "type": ["array", "null"],
          "description": "Values of images[]._key of the product.",
          "uniqueItems": true,
          "items": { "type": "string", "minLength": 1 }
        }
      }
    }
  }
}
```

### Examples of a product object

#### With i18n and variants
```json
{
  "ref": "LAMP-ORION",
  "visible": true,
  "virtual": false,
  "position": null,

  "i18n": {
    "fr_FR": {
      "title": "Lampe Orion",
      "chapo": "Lampe de bureau LED orientable",
      "description": "<p>Bras articulé, variateur tactile.</p>",
      "postscriptum": "Garantie 2 ans",
      "meta_title": "Lampe de bureau LED Orion",
      "meta_description": "Lampe LED orientable avec variateur",
      "meta_keywords": "lampe, bureau, led",
      "url": "lampe-orion"
    },
    "en_US": {
      "title": "Orion lamp",
      "chapo": "Adjustable LED desk lamp",
      "description": "<p>Articulated arm, touch dimmer.</p>",
      "url": "orion-lamp"
    }
  },

  "tax_rule": {
    "title": "TVA France 20%"
  },

  "categories": [
    { "title": "Luminaires", "default": true },
    { "title": "Plafonnier", "default": false }
  ],

  "brand": { "title": "Acme" },

  "features": [
    {
      "feature": { "i18n": { "fr_FR": { "title": "Matière" }, "en_US": { "title": "Material" } } },
      "value": { "i18n": { "fr_FR": { "title": "Aluminium" }, "en_US": { "title": "Aluminium" } } }
    },
    {
      "feature": { "i18n": { "fr_FR": { "title": "Finition" }, "en_US": { "title": "Finish" } } },
      "value": { "i18n": { "fr_FR": { "title": "Brossé à la main" }, "en_US": { "title": "Hand brushed" } }, "free": true }
    }
  ],

  "variants": [
    {
      "ref": "LAMP-ORION-BLK",
      "ean_code": "3760000000017",
      "default": true,
      "visible": true,
      "quantity": 42,
      "weight": 1.250,
      "newness": false,
      "promo": false,
      "price": 79.9,
      "promo_price": 69.9,
      "prices": [
        { "currency": "EUR", "price": 79.9, "promo_price": 69.9 },
        { "currency": "USD", "from_default_currency": true }
      ],
      "combination": [
        {
          "attribute": { "i18n": { "fr_FR": { "title": "Couleur" }, "en_US": { "title": "Color" } } },
          "value":     { "i18n": { "fr_FR": { "title": "Noir" },    "en_US": { "title": "Black" } } }
        }
      ],
      "images": ["orion-black-front"]
    }
  ],

  "images": [
    {
      "_key": "orion-black-front",
      "source": "https://cdn.example.com/orion/black-front.jpg",
      "visible": true,
      "position": 1,
      "i18n": {
        "fr_FR": {
          "title": "Lampe Orion noire, vue de face",
          "chapo": "Lampe de bureau LED orientable",
          "description": "<p>Bras articulé, variateur tactile.</p>",
          "postscriptum": "Crédit photo Jean-Louis"
        },
        "en_US": {
          "title": "Orion lamp in black, front view",
          "chapo": "Adjustable LED desk lamp",
          "description": "<p>Articulated arm, touch dimmer.</p>"
        }
      }
    }
  ],

  "documents": [
    {
      "source": "imports/docs/orion-manual.pdf",
      "visible": true,
      "position": 1,
      "i18n": {
        "fr_FR": {
          "title": "Notice de montage",
          "chapo": "Montage simple et rapide",
          "description": "<p>Comment articuler le bras de la lampe ? Comment utiliser le variateur tactile ?</p>",
          "postscriptum": "N'hésitez pas à consulter la FAQ"
        },
        "en_US": {
          "title": "User manual",
          "chapo": "Quick and easy installation",
          "description": "<p>How do I adjust the lamp arm? How do I use the touch dimmer?</p>"
        }
      }
    }
  ],

  "videos": [
    {
      "source": "https://www.youtube.com/watch?v=zYxWvUtSr02",
      "position": 1,
      "i18n": {
        "fr_FR": {
          "title": "Lampe Orion noire",
          "alt": "Présentation vidéo de la lampe Orion noire"
        },
        "en_US": {
          "title": "Orion lamp in black",
          "alt": "Video presentation of the Orion lamp in black"
        }
      }
    },
    {
      "source": "https://vimeo.com/123456789",
      "position": 2,
      "visible": false,
      "i18n": {
        "fr_FR": { "title": "Montage de la lampe Orion" },
        "en_US": { "title": "Assembling the Orion lamp" }
      }
    },
    {
      "source": "orion-360.mp4",
      "position": 3,
      "i18n": {
        "fr_FR": { "title": "Lampe Orion à 360°" },
        "en_US": { "title": "Orion lamp, 360° view" }
      }
    }
  ],

  "accessories": [
    { "ref": "BULB-E27-LED", "position": 1 }
  ]

}
```

#### Without i18n but with variants
```json
{
  "ref": "LAMP-ORION",
  "visible": true,
  "virtual": false,
  "position": null,

  "title": "Orion lamp",
  "chapo": "Adjustable LED desk lamp",
  "description": "<p>Articulated arm, touch dimmer.</p>",
  "postscriptum": "2-year warranty",
  "meta_title": "Orion LED desk lamp",
  "meta_description": "Adjustable LED lamp with dimmer",
  "meta_keywords": "lamp, desk, led",
  "url": "orion-lamp",

  "tax_rule": {
    "title": "Standard VAT 20%"
  },

  "categories": [
    { "title": "Lighting", "default": true },
    { "title": "Ceiling lights", "default": false }
  ],

  "brand": { "title": "Acme" },

  "features": [
    {
      "feature": { "title": "Material" },
      "value": { "title": "Aluminium" }
    },
    {
      "feature": { "title": "Finish" },
      "value": { "title": "Hand brushed", "free": true }
    }
  ],

  "variants": [
    {
      "ref": "LAMP-ORION-BLK",
      "ean_code": "3760000000017",
      "default": true,
      "visible": true,
      "quantity": 42,
      "weight": 1.250,
      "newness": false,
      "promo": false,
      "price": 79.9,
      "promo_price": 69.9,
      "prices": [
        { "currency": "EUR", "price": 79.9, "promo_price": 69.9 },
        { "currency": "USD", "from_default_currency": true }
      ],
      "combination": [
        {
          "attribute": { "title": "Color" },
          "value":     { "title": "Black" }
        }
      ],
      "images": ["orion-black-front"]
    }
  ],

  "images": [
    {
      "_key": "orion-black-front",
      "source": "https://cdn.example.com/orion/black-front.jpg",
      "visible": true,
      "position": 1,
      "title": "Orion lamp in black, front view",
      "chapo": "Adjustable LED desk lamp",
      "description": "<p>Articulated arm, touch dimmer.</p>",
      "postscriptum": "Photo credit Jean-Louis"
    }
  ],

  "documents": [
    {
      "source": "imports/docs/orion-manual.pdf",
      "title": "User manual",
      "chapo": "Quick and easy installation",
      "description": "<p>How do I adjust the lamp arm? How do I use the touch dimmer?</p>",
      "postscriptum": "See the FAQ for more"
    }
  ],

  "videos": [
    {
      "source": "https://www.youtube.com/watch?v=zYxWvUtSr02",
      "position": 1,
      "title": "Orion lamp in black",
      "alt": "Video presentation of the Orion lamp in black"
    }
  ],

  "accessories": [
    { "ref": "BULB-E27-LED", "position": 1 }
  ]

}
```

#### Without i18n nor variants
```json
{
  "ref": "LAMP-ORION",
  "visible": true,
  "virtual": false,
  "position": null,

  "title": "Orion lamp",
  "chapo": "Adjustable LED desk lamp",
  "description": "<p>Articulated arm, touch dimmer.</p>",
  "postscriptum": "2-year warranty",
  "meta_title": "Orion LED desk lamp",
  "meta_description": "Adjustable LED lamp with dimmer",
  "meta_keywords": "lamp, desk, led",
  "url": "orion-lamp",

  "ean_code": "3760000000017",
  "quantity": 42,
  "weight": 1.250,
  "newness": false,
  "promo": false,
  "price": 79.9,
  "promo_price": 69.9,
  "prices": [
    { "currency": "EUR", "price": 79.9, "promo_price": 69.9 },
    { "currency": "USD", "from_default_currency": true }
  ],

  "tax_rule": {
    "title": "Standard VAT 20%"
  },

  "categories": [
    { "title": "Lighting", "default": true },
    { "title": "Ceiling lights", "default": false }
  ],

  "brand": { "title": "Acme" },

  "features": [
    {
      "feature": { "title": "Material" },
      "value": { "title": "Aluminium" }
    },
    {
      "feature": { "title": "Finish" },
      "value": { "title": "Hand brushed", "free": true }
    }
  ],

  "images": [
    {
      "source": "https://cdn.example.com/orion/black-front.jpg",
      "visible": true,
      "position": 1,
      "title": "Orion lamp in black, front view",
      "chapo": "Adjustable LED desk lamp",
      "description": "<p>Articulated arm, touch dimmer.</p>",
      "postscriptum": "Photo credit Jean-Louis"
    }
  ],

  "documents": [
    {
      "source": "imports/docs/orion-manual.pdf",
      "title": "User manual",
      "chapo": "Quick and easy installation",
      "description": "<p>How do I adjust the lamp arm? How do I use the touch dimmer?</p>",
      "postscriptum": "See the FAQ for more"
    }
  ],

  "videos": [
    {
      "source": "https://www.youtube.com/watch?v=zYxWvUtSr02",
      "position": 1,
      "title": "Orion lamp in black",
      "alt": "Video presentation of the Orion lamp in black"
    }
  ],

  "accessories": [
    { "ref": "BULB-E27-LED", "position": 1 }
  ]

}
```

## Mapping between the JSONL and Thelia

| JSON | Thelia | Value type | Default value (creation) |
| :--- | :--- | --- | --- |
| ⋄ **_PRODUCT_** ⋄ | `product` | | |
| `ref` | `product.ref` _(unique)_ | $string$ (255) | ‼️ **required** |
| `visible` | `product.visible` | $boolean$ | step 3 option, else `false` |
| `virtual` | `product.virtual` | $boolean$ | `false` |
| `position` | `product.position` | $integer$ | `0`; `null` = unchanged |
| | | | |
| `title` OR `i18n.<locale>.title` | `product_i18n.title` | $string$ (255) | the `ref`; on update, written only when ticked at step 2 |
| `chapo` OR `i18n.<locale>.chapo` | `product_i18n.chapo` | $text$ _(HTML)_ | Ø |
| `description` OR `i18n.<locale>.description` | `product_i18n.description` | $text$ _(HTML)_ | Ø |
| `postscriptum` OR `i18n.<locale>.postscriptum` | `product_i18n.postscriptum` | $text$ _(HTML)_ | Ø |
| `meta_title` OR `i18n.<locale>.meta_title` | `product_i18n.meta_title` | $string$ (255) | Ø |
| `meta_description` OR `i18n.<locale>.meta_description` | `product_i18n.meta_description` | $text$ | Ø |
| `meta_keywords` OR `i18n.<locale>.meta_keywords` | `product_i18n.meta_keywords` | $text$ | Ø |
| `url` OR `i18n.<locale>.url` | _insert_ `rewriting_url` _(`url`=path, `view`=`product`, `view_id`=`product.id`, `view_locale`=`<locale>`, `redirected`=id of the current URL)_ | $string$ (255) | no redirection; the current URL is generated by Thelia from `title` |
| | | | |
| ⋄ **PSE** ⋄ _(root: default sale element, or fallback of `variants`)_ | `product_sale_elements` | | |
| `ean_code` | `product_sale_elements.ean_code` | $string$ (255) | Ø |
| `quantity` | `product_sale_elements.quantity` | $float$ | `0` |
| `weight` | `product_sale_elements.weight` | $float$ | `0` |
| `newness` | `product_sale_elements.newness` | $boolean$ | `false` |
| `promo` | `product_sale_elements.promo` | $boolean$ | `false` |
| `price` | `product_price.price` _(default currency, `from_default_currency`=`false`)_ | $decimal$ (16,6) | `0` |
| `promo_price` | `product_price.promo_price` _(default currency)_ | $decimal$ (16,6) | = `price` |
| | | | |
| ⋄ **PRICES** ⋄ _(currency)_ | `product_price` _(1 row per sale element × currency)_ | | |
| `prices[].currency` | `product_price.currency_id` _(lookup `currency.code`)_ | $string$ ISO 4217 | ‼️ **required** |
| `prices[].price` | `product_price.price` | $decimal$ (16,6) | ‼️ required when `from_default_currency` = `false` |
| `prices[].promo_price` | `product_price.promo_price` | $decimal$ (16,6) | `price`; ignored without `price` |
| `prices[].from_default_currency` | `product_price.from_default_currency` | $boolean$ | `true`; `false` when `price` is present (`price` wins) |
| | | | |
| ⋄ **TAX RULE** ⋄ | `product.tax_rule_id` | | default rule (`tax_rule.is_default`) |
| `tax_rule.title` | `product.tax_rule_id` _(step 3 mapping, else lookup `tax_rule_i18n.title`)_ | $string$ (255) | — |
| `tax_rule.rate` | not read | $float$ | — |
| | | | |
| ⋄ **CATEGORY** ⋄ | `product_category` _(1 row per category)_ | | step 2 fallback category |
| `categories[].title` | `product_category.category_id` _(mapping, else lookup `category_i18n.title`)_ | $string$ (255) | ‼️ **required** |
| `categories[].default` | `product_category.default_category` | $boolean$ | the first category found |
| | | | |
| ⋄ **BRAND** ⋄ | `product.brand_id` | | `NULL` |
| `brand.title` | `product.brand_id` _(mapping, else lookup `brand_i18n.title`)_ | $string$ (255) | — |
| | | | |
| ⋄ **FEATURE** ⋄ | `feature_product` _(1 row per feature)_ | | |
| `features[].feature.title` OR `features[].feature.i18n.<locale>.title` | `feature_product.feature_id` _(mapping, else lookup `feature_i18n.title`)_ | $string$ (255) | ‼️ **required** |
| `features[].value.title` OR `features[].value.i18n.<locale>.title` | `feature_product.feature_av_id` _(mapping, else lookup `feature_av_i18n.title`)_ | $string$ (255) | ‼️ **required** |
| `features[].value.free` | `feature_product.is_free_text` _(+ dedicated `feature_av`, i18n title)_ | $boolean$ | `false` |
| | | | |
| ⋄ **VARIANTS** ⋄ _(attributes)_ | `product_sale_elements` _(1 row per variant)_ | | |
| `variants[].ref` | `product_sale_elements.ref` | $string$ (255) | `product.ref` _(single variant)_ |
| `variants[].ean_code` | `product_sale_elements.ean_code` | $string$ (255) | _root_, else Ø |
| `variants[].default` | `product_sale_elements.is_default` | $boolean$ | the first variant |
| `variants[].visible` | `product_sale_elements.visible` | $boolean$ | `true` |
| `variants[].quantity` | `product_sale_elements.quantity` | $float$ | _root_, else `0` |
| `variants[].weight` | `product_sale_elements.weight` | $float$ | _root_, else `0` |
| `variants[].newness` | `product_sale_elements.newness` | $boolean$ | _root_, else `false` |
| `variants[].promo` | `product_sale_elements.promo` | $boolean$ | _root_, else `false` |
| `variants[].price` | `product_price.price` _(default currency)_ | $decimal$ (16,6) | _root_ |
| `variants[].promo_price` | `product_price.promo_price` _(default currency)_ | $decimal$ (16,6) | _root_ |
| `variants[].prices[]` | `product_price` _(see PRICES)_ | $collection$ | _root_ |
| `variants[].combination[].attribute.title` OR `….attribute.i18n.<locale>.title` | `attribute_combination.attribute_id` _(mapping, else lookup `attribute_i18n.title`)_ | $string$ (255) | ‼️ **required** |
| `variants[].combination[].value.title` OR `….value.i18n.<locale>.title` | `attribute_combination.attribute_av_id` _(mapping, else lookup `attribute_av_i18n.title`)_ | $string$ (255) | ‼️ **required** |
| `variants[].images[]` | `product_sale_elements_product_image.product_image_id` _(through `images[]._key`)_ | $string$ | Ø |
| | | | |
| ⋄ **IMAGE** ⋄ | `product_image` _(1 row per image)_ | | |
| `images[]._key` | none _(technical key of the import)_ | $string$ | Ø |
| `images[].source` | `product_image.file` _(copied file, `<name>-<id>.<extension of the detected type>`)_ | $string$ | ‼️ **required** |
| `images[].visible` | `product_image.visible` | $boolean$ | `true` |
| `images[].position` | `product_image.position` | $integer$ | rank in the list |
| `images[].title` OR `images[].i18n.<locale>.title` | `product_image_i18n.title` | $string$ (255) | Ø |
| `images[].chapo` OR `images[].i18n.<locale>.chapo` | `product_image_i18n.chapo` | $text$ _(HTML)_ | Ø |
| `images[].description` OR `images[].i18n.<locale>.description` | `product_image_i18n.description` | $text$ _(HTML)_ | Ø |
| `images[].postscriptum` OR `images[].i18n.<locale>.postscriptum` | `product_image_i18n.postscriptum` | $text$ _(HTML)_ | Ø |
| | | | |
| ⋄ **DOCUMENT** ⋄ | `product_document` _(1 row per document)_ | | |
| `documents[].source` | `product_document.file` _(copied file, `<name>-<id>.pdf`)_ | $string$ | ‼️ **required** |
| `documents[].visible` | `product_document.visible` | $boolean$ | `true` |
| `documents[].position` | `product_document.position` | $integer$ | rank in the list |
| `documents[].title` OR `documents[].i18n.<locale>.title` | `product_document_i18n.title` | $string$ (255) | Ø |
| `documents[].chapo` OR `documents[].i18n.<locale>.chapo` | `product_document_i18n.chapo` | $text$ _(HTML)_ | Ø |
| `documents[].description` OR `documents[].i18n.<locale>.description` | `product_document_i18n.description` | $text$ _(HTML)_ | Ø |
| `documents[].postscriptum` OR `documents[].i18n.<locale>.postscriptum` | `product_document_i18n.postscriptum` | $text$ _(HTML)_ | Ø |
| | | | |
| ⋄ **VIDEO** ⋄ | `product_video` _(1 row per video)_ | | |
| `videos[].source` | platform: `product_video.provider` + `product_video.external_id`; file: `product_video.provider`=`file` + `product_video.file` _(copied file)_ | $string$ | ‼️ **required** |
| `videos[].visible` | `product_video.visible` | $boolean$ | `true` |
| `videos[].position` | sort order; `product_video.position` renumbered after the images and the videos added by hand | $integer$ | rank in the list |
| `videos[].title` OR `videos[].i18n.<locale>.title` | `product_video_i18n.title` | $string$ (255) | Ø |
| `videos[].alt` OR `videos[].i18n.<locale>.alt` | `product_video_i18n.alt` | $string$ | Ø |
| `videos[].chapo` OR `videos[].i18n.<locale>.chapo` | `product_video_i18n.chapo` | $text$ | Ø |
| `videos[].description` OR `videos[].i18n.<locale>.description` | `product_video_i18n.description` | $text$ | Ø |
| `videos[].postscriptum` OR `videos[].i18n.<locale>.postscriptum` | `product_video_i18n.postscriptum` | $text$ | Ø |
| `videos[].group` OR `videos[].i18n.<locale>.group` | ignored _(deprecated)_ | $string$ | — |
| | | | |
| ⋄ **ACCESSORY** ⋄ | `accessory` _(1 row per accessory, `product_id`=imported product, "accessory" type)_ | | |
| `accessories[].ref` | `accessory.accessory` _(lookup `product.ref`)_ | $string$ (255) | ‼️ **required** |
| `accessories[].position` | `accessory.position` | $integer$ | rank in the list |

> - **Default value:** the value applied **on creation** when the key is absent. On update, an absent key changes nothing.
> - **_mapping_:** the choice memorized at step 3 of the wizard (see "Referentials").
> - **_lookup_:** the JSON value is used to find the Thelia id, by its title in the default locale of the shop, or by ISO code for currencies.
> - **_root_:** fallback value taken from the root of the product object. Without `variants`, the sale element fields of the root feed the default sale element.

## Fields of a Thelia product

- `product`: `ref` (unique), `visible`, `virtual`, `position`, `tax_rule_id`, `template_id`, `brand_id`; i18n: `title, description, chapo, postscriptum, meta_title, meta_description, meta_keywords`.
- `product_sale_elements` (PSE): `ref`, `ean_code`, `quantity`, `weight`, `promo`, `newness`, `is_default`, `visible`; **no i18n**.
- `product_price`: by sale element and by currency: `price`, `promo_price` (DECIMAL), `from_default_currency`.
- `attribute_combination`: sale element ↔ (attribute, attribute value).
- `product_category`: `category_id`, `default_category`, `position`.
- `feature_product`: `feature_id`, `feature_av_id`, `is_free_text`. A free value becomes a `feature_av` with an i18n title → **the free value is translatable**.
- `product_image` / `product_document`: `file`, `visible`, `position`; i18n `title, description, chapo, postscriptum`; linked to sale elements through `product_sale_elements_product_image|document`.
- `product_video`: `provider`, `external_id`, `file`, `visible`, `position`; i18n `title, alt, chapo, description, postscriptum`.
- `accessory` (product ↔ product, typed by `type_id`), `product_associated_content` (product ↔ content).
- `rewriting_url`: rewritten URL by locale; a row whose `redirected` points at the current URL is a 301 redirection.
