<a id="top"></a>

<div align="center">
  <img src="./docs/img/banner.webp" alt="Hammie Shop: six hand-drawn hamsters swaying from cables on either side of the shop's logo and name" width="100%"/>
</div>

# <img src="./docs/img/logo.png" alt="" width="34" align="top"/> Hammie Shop

**Adopt a hamster for whatever mood you are in.**
A small just-for-fun webshop for hand-drawn hamsters, where you spin a wheel for a discount and pay in apples.

![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-5b8cff?style=flat-square&logo=python&logoColor=white&labelColor=07070d)
![Streamlit](https://img.shields.io/badge/Streamlit-app-b07bff?style=flat-square&logo=streamlit&logoColor=white&labelColor=07070d)
![JavaScript](https://img.shields.io/badge/JavaScript-storefront-ff86c8?style=flat-square&logo=javascript&logoColor=white&labelColor=07070d)
![GSAP](https://img.shields.io/badge/GSAP-animation-ffd37a?style=flat-square&logo=greensock&logoColor=white&labelColor=07070d)
![uv](https://img.shields.io/badge/uv-dependencies-5b8cff?style=flat-square&logo=uv&logoColor=white&labelColor=07070d)

**[Quick start](#quick-start)** · [Look around](#look-around) · [How it works](#how-it-works) · [Add a hamster](#add-a-hamster) · [What is where](#what-is-where)

<div align="center">
  <img src="./docs/img/demo.webp" alt="Searching the shop for the Guitar Hamster, opening its page, saving it and adding it to the cart" width="100%"/>
</div>

<div align="center">

| **56 hamsters** | **5–30% off** | **Apples only** | **1 free mystery hamster** |
|:---:|:---:|:---:|:---:|
| each with its own mood | every slice of the wheel wins | red ones $5, rare green ones $25 | when you spend $150 or more |

</div>

> [!NOTE]
> No real money is involved unless you want to donate :)

## Quick start

You need [uv](https://docs.astral.sh/uv/). It installs the right Python and the dependencies for you on the first run.

```sh
git clone https://github.com/Lucialululu/hammie-shop.git
cd hammie-shop
uv run streamlit run app.py
```

Open the address it prints, normally <http://localhost:8501>.

## Look around

<table>
  <tr>
    <td width="50%"><img src="./docs/img/shop.webp" alt="The shop: a search field, sort buttons, filters and a row of hamsters"/></td>
    <td width="50%"><img src="./docs/img/product.webp" alt="The product page of the Freezing Hamster, blue and covered in icicles"/></td>
  </tr>
  <tr>
    <td><b>Find your mood.</b> Search by name or mood, sort by price, or filter by new, on sale or saved.</td>
    <td><b>Meet the hamster.</b> Each one has its own page and story. Tap the heart to save it for later.</td>
  </tr>
  <tr>
    <td><img src="./docs/img/wheel.webp" alt="The wheel spinning and stopping on 25% off, with confetti"/></td>
    <td><img src="./docs/img/apples.webp" alt="Apples, pizza, lemons and eggplants falling while the apples are tapped, until the payment succeeds"/></td>
  </tr>
  <tr>
    <td><b>Spin the wheel.</b> It pops up after 10 seconds. Press the button, tap the hamster in the middle, or grab the wheel and flick it. The code goes into your cart automatically.</td>
    <td><b>Pay with Apple Pay.</b> Tap apples until you have collected the total. The pizza, lemons and eggplants are decoys.</td>
  </tr>
  <tr>
    <td><img src="./docs/img/mystery.webp" alt="A mystery card flipping over to reveal the Bleh Hamster"/></td>
    <td><img src="./docs/img/phone.webp" alt="The home page, the shop and a product page on a phone"/></td>
  </tr>
  <tr>
    <td><b>Reveal your mystery hamster.</b> Every order is listed in <b>My hamsters</b>, under Purchases. Spend $150 or more and a card waits there for you to flip.</td>
    <td><b>On your phone too.</b> The same shop, laid out for a small screen.</td>
  </tr>
</table>

| To | Do this |
|---|---|
| Jump to the search field | press `/` |
| Clear the search, or close the cart or wheel | press Escape |
| Use a discount code | type it in the cart |
| Get a random hamster | choose **Pages**, then **Surprise me** |

If your system asks for reduced motion, most of the animations are turned off or toned down.

<div align="right"><a href="#top">Back to top ↑</a></div>

## How it works

```mermaid
flowchart LR
  A[products.py<br/>names, moods, prices] --> D[app.py<br/>builds one page]
  B[Hamster drawings<br/>and food icons] --> D
  C[shop/<br/>HTML, CSS, JavaScript] --> D
  D --> E([The shop<br/>in your browser])
  E <--> F[(Browser storage<br/>cart, saved, purchases)]
```

- **Streamlit only serves the page.** `app.py` shrinks the images, puts everything into one page and shows it full-screen. Browsing, the cart and the games then run in the browser, without reloads.
- **Your things stay with you.** The cart, saved hamsters and purchases are kept in the visitor's own browser, so they survive a refresh.
- **One spin per visit.** A new visit gets a fresh spin.

## Add a hamster

1. Put the drawing in the newest folder in [`hamster_images/`](hamster_images/), or make a new one, such as `wave_4/`, for a new drop. Hamsters in the newest folder are tagged NEW.
2. Add it to the list in [`products.py`](products.py):

```python
{"id": "sleepy", "file": "wave_4/hamster_sleepy.JPG", "name": "Sleepy Hamster", "mood": "Sleepy", "price": 72, "compare_at": None,
 "blurb": "Five more minutes."},
```

> [!TIP]
> To put a hamster on sale, set `compare_at` to its old price. It gets a SALE tag, and the old price is crossed out.

## What is where

| Path | What it is |
|---|---|
| [`app.py`](app.py) | the Streamlit entry point; builds the page and shows it full-screen |
| [`products.py`](products.py) | the catalog, and the food for the checkout game; edit freely |
| [`shop/`](shop/) | the storefront: layout, styles, cart and animations |
| [`shop/vendor/`](shop/vendor/) | [GSAP](https://gsap.com) 3.15.1, the animation library |
| [`hamster_images/`](hamster_images/) | the hamster drawings, one folder per drop; `hamster_what.JPG` is also the logo |
| [`food_icons/`](food_icons/) | what falls during the Apple Pay checkout |
| [`docs/img/`](docs/img/) | the pictures in this README |
| `pyproject.toml`, `uv.lock`, `.python-version` | dependencies and Python version, managed by uv |

<div align="right"><a href="#top">Back to top ↑</a></div>

<p align="center">
  <img src="hamster_images/hamster_in_awe.JPG" width="500" alt="A hamster in awe" />
</p>
