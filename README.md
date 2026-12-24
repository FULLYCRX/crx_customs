# 🚗 CRX Customs (`crx_customs`)

A modern, exploit-protected **QBCore** vehicle customization script built with **`ox_lib`** and **`ox_target`**. Features a live-preview shopping cart checkout system, server-side price validation, anti-free-repair enforcement, and optional mechanic animations.

---

## ✨ Features

* **Live Preview Shopping Cart & Checkout:**
  * Preview performance, bodywork, paint, wheels, neon, and tint changes live on your vehicle before paying.
  * Automatically replaces duplicate selections within the same category (e.g., upgrading from Engine Level 1 to Level 2 updates your cart instead of charging twice).
  * Inspect your itemized receipt at checkout and remove individual items before paying.
* **Strict Anti-Exploit & Payment Validation:**
  * **Zero Free Mods:** Closing the menu (`ESC`), walking away, or failing payment automatically reverts the vehicle to its exact pre-shop state.
  * **Server-Side Pricing:** The client never sends raw dollar totals—`server.lua` independently calculates every item's price directly from `config.lua` before deducting funds.
  * **Anti-Free-Repair Protection:** Detects existing body, engine, window, door, or tire damage upon entry and automatically requires the repair fee at checkout so players cannot bypass repair costs by buying a cheap cosmetic mod.
* **Comprehensive Modification Categories:**
  * **Performance:** Tiered pricing for Engine, Brakes, Transmission, Suspension, Armor, plus Turbo Tuning.
  * **Bodywork & Cosmetics:** Full support for Spoilers, Bumpers, Skirts, Exhausts, Hoods, Roll Cages, Interior Trim, Liveries, and more.
  * **Respray & Colors:** Primary, Secondary, Pearlescent, Wheel, Dashboard, and Interior Trim colors with 60+ curated finishes.
  * **Wheels & Tires:** All 13 rim categories, Custom Tire Lettering, Bulletproof Tires, and Tire Smoke colors.
  * **Lighting & Extras:** Xenon Headlights, Full Neon Underglow Kits & Colors, Window Tints, Custom Horns, and Vehicle Extras.
* **Database Persistence:** Automatically saves finalized vehicle properties (`mods`) to your `player_vehicles` table via `oxmysql`.
* **12 Pre-Configured Workshop Locations:** Includes blips and interactive mechanic peds across Los Santos and Blaine County.

---

## 📦 Dependencies

Make sure the following resources are installed and started **before** `crx_customs`:

* [`qb-core`](https://github.com)
* [`ox_lib`](https://github.com)
* [`ox_target`](https://github.com)
* [`oxmysql`](https://github.com)

---

## 🛠️ Installation

1. Download or clone the repository and place the folder into your server's `resources` directory.
2. Ensure the folder is named **`crx_customs`**.
3. Configure prices, payment accounts (`cash`, `bank`, or `both`), animations, and workshop locations in `config.lua`.
4. Add the following line to your `server.cfg` (after `qb-core`, `ox_lib`, `ox_target`, and `oxmysql`):
   ```cfg
   ensure crx_customs
   ```
5. Restart your server.

---

## ⚙️ Configuration Overview (`config.lua`)

```lua
Config.PedModel = 's_m_y_xmech_01'
Config.Currency = '$'
Config.PaymentAccount = 'cash' -- 'cash', 'bank', or 'both'
Config.SaveToDatabase = true   -- Saves mods to player_vehicles table
Config.UseAnimations = false   -- Enable mechanic ped walk-up & hood animation
```

All individual mod prices, tiered performance upgrades, paint palettes, and shop coordinates can be customized directly inside `config.lua`.

---

## 👨‍💻 Author & Credits

* **Author:** `I_AM_FULLYCRX` (`fullcrxstiano_7`)
* **Framework:** QBCore + Overextended (`ox_lib` / `ox_target` / `oxmysql`)
