<h1 align="center">Kasbah</h1>

<p align="center"><em>Plaster, zellige green and brass: a slider with carved doors that open, a product mosaic and brass double rules. For crafts, decor, caftans and beauty.</em></p>

<p align="center">
  <a href="https://github.com/jenexio/kasbah-theme/releases/latest/download/kasbah-theme-1.4.1.zip"><img alt="Download" src="https://img.shields.io/badge/download-kasbah--theme--1.4.1.zip-1f5a4a?style=flat-square"></a>
  <img alt="Version" src="https://img.shields.io/badge/version-1.4.1-1d2a26?style=flat-square">
  <img alt="Languages" src="https://img.shields.io/badge/languages-FR%20%C2%B7%20EN%20%C2%B7%20AR-1d2a26?style=flat-square">
  <img alt="Licence" src="https://img.shields.io/badge/licence-MIT-1d2a26?style=flat-square">
</p>

![Kasbah: home page on a computer](.github/screens/desktop.png)

| Phone | Arabic | Product page |
|:---:|:---:|:---:|
| <img src=".github/screens/phone.png" width="250" alt="Kasbah on a phone"> | <img src=".github/screens/arabic.png" width="250" alt="Kasbah in Arabic on a phone"> | <img src=".github/screens/product.png" width="380" alt="Kasbah: product page"> |

A theme for [Jenexio](https://jenexio.com) stores, written in Liquid. It works without theme JavaScript:
sliders, menus, gallery, zoom and cart run on the platform's built-in behaviour.

## At a glance

| | |
|---|---|
| **Made for** | Crafts, decor, caftans, argan and beauty. |
| **Colours** | <img alt="background #f6f0e6" title="background #f6f0e6" src="https://img.shields.io/badge/background-%23f6f0e6-f6f0e6?style=flat-square"> <img alt="surface #ece2d0" title="surface #ece2d0" src="https://img.shields.io/badge/surface-%23ece2d0-ece2d0?style=flat-square"> <img alt="text #1d2a26" title="text #1d2a26" src="https://img.shields.io/badge/text-%231d2a26-1d2a26?style=flat-square"> <img alt="accent #1f5a4a" title="accent #1f5a4a" src="https://img.shields.io/badge/accent-%231f5a4a-1f5a4a?style=flat-square"> |
| **Fonts** | EB Garamond and Work Sans · Arabic: Amiri and Noto Sans Arabic |
| **Corners** | square |
| **Product page** | Every picture large: all the pictures are shown large while the words stay in view beside them |

## Home page

In this order; each one can be moved, hidden or removed in « Personnaliser »:

| Section | What it does |
|---|---|
| **Carved gate** | Two carved doors with a zellige star pattern swing open on each slide. |
| **Mosaic** | Products in a mosaic: a large first tile, then double-framed cards. |
| **Promises** | Delivery, payment, returns: short promises with icons. |
| **Reviews** | Customer reviews (Marketing → Testimonials); hidden while there are none. |
| **Newsletter** | E-mail sign-up, checked in the browser and on the server. |

The slider takes the store's slides (Marketing → Slides). When there are fewer slides than its setting
« Fill up to this many slides with the newest products », it adds the newest products, so it is never empty. Product pictures are always shown whole, never cut by a shape.

## Every other page

- **Product:** all the pictures are shown large while the words stay in view beside them; gallery with zoom, option swatches, price and stock left per option, quantity, « Buy now » and « Order on WhatsApp ».
- **Category and search:** product grid, result count, « Sort by » and a price range; the new list comes in place, without a new page.
- **Cart:** a panel at the side of the page and a full page, quantities and totals worked out by the server.
- **About, contact and « page not found ».**
- **Forms:** contact and newsletter are checked in the browser before sending and again on the server; each field shows its own message.
- **Languages:** French, English and Arabic, the whole layout mirrored for Arabic.

## Install

1. Download [`kasbah-theme-1.4.1.zip`](https://github.com/jenexio/kasbah-theme/releases/latest/download/kasbah-theme-1.4.1.zip).
2. In Jenexio: **Online store → Themes → Add a theme → Import a zip**.
3. Open **Personnaliser** to set the colours, fonts and sections, then **Publish**.

## Change the code

The files at the root of this repository are the theme:

```
assets/      base.css (shared by the Jenexio themes) and theme.css (Kasbah's own look)
config/      settings and their default values
layout/      the page frame
locales/     words in French, English and Arabic
sections/    one file per section; Kasbah's own ones start with « kasbah- »
snippets/    small parts used by the sections
templates/   which sections each page shows
```

Edit them in Jenexio's code editor, or here, then zip these folders and import the zip again.

## Changes

**1.4.1**

- The messages to the customer (« The cart has been updated »…) and the cookie banner wear the theme’s style: a thin frame, and a band of zellige green. Six models of each, every detail can be changed in « Customize » → Theme settings.
- « Cookie settings » at the foot of every page: a visitor can change the choice at any time, as the privacy policy says.
- A product with a single photo shows it at its full size when the small pictures are set at the side.
- A long store name or a wide logo fits the top bar of every phone.

**1.4.0**

- The shop, category and search pages have « Sort by » and a price range. The new list comes in place, without a new page; each of the two can be hidden in « Customize ».
- « Only 3 left » is said of the options chosen (size, colour…), and the quantity stops at what is left of them.
- « You may also like » shows the other products of the category again: it stayed empty for a product that has a category.
- On a dark background the store’s logo stays readable: in white when it is see-through, on a light plate when the picture has a background of its own.

**1.3.0**

- The cart icon opens a panel at the side of the page: photo, chosen options (size, colour…), quantity, total, checkout. Four designs, seven ways to open, every detail can be shown or hidden in « Customize » → Header → Cart.
- Any block can be added to the header.

**1.2.1**

- The hero frame is filled by a soft blurred copy of the picture, so a wide picture no longer leaves an empty plate on a phone.
- On a phone a last product left alone in the mosaic takes the whole row, picture beside its name.

**1.2.0**

- The scalloped edges are gone: a thin brass double rule now closes the bands.
- Product pictures sit inside the carved frame; on phones the door leaves stay in the frame.
- Pictures in this README come from a demo store with products of the theme's own trade.
- Arabic: sale badges read « -20% », words are never pulled apart by letter spacing, and English titles keep their word order.
- The « In stock » green stays readable on dark and light colours.

**1.1.0**

- Its own product page layout.
- Product pictures shown whole everywhere (cards, product page, cart).
- Arabic on phones: the page no longer gets wider than the screen.
- Clearer README with every section explained.

**1.0.0**

- First version.

## Licence

MIT — see [LICENSE](LICENSE).
