Furnace control
===============
Build of Materials
-----------------
* 1x Advance Furnace
* 1x LED
* 5x Small Displays
* 2x Dials
* 1x Button
* 1x Console Monitor
* 6x IC Housing
* 6x IC10 Chips
* 2x Volume Pumps
* 6x Logic Memory
* 10x SDB Silos
* 10x Sorters
* 10x Stackers

Chips
-----
| Script                 | Does                                                        |
|------------------------|-------------------------------------------------------------|
| ingotSelector          | Dials -> recipe, furnace window (and its displays) and ore  |
|                        | order; sends the order to the silos on button               |
| siloControl-Alpha/Beta | Open the right silos for an order                           |
| tempControl            | Holds the furnace mid-window, empties it when done          |

ingotSelector pins
------------------
| Pin | Device                                     |
|-----|--------------------------------------------|
| d0  | Ingot dial                                 |
| d1  | Logic Memory: target recipe (tempControl d4) |
| d2  | Quantity dial                              |
| d3  | Small Display: order quantity              |
| d4  | Logic Memory: order quantity (tempControl d5) |

Named devices
-------------
The chips find these by name on the data network, so name them exactly:

* Logic Memory: `tempMin`, `tempMax`, `pressMin`, `pressMax` (written by ingotSelector)
* Small Displays: `tempMin Display`, `tempMax Display`, `pressMin Display`, `pressMax Display` (written by ingotSelector)
* Button: `FurnaceActivate`
* IC Housings of both silo chips: `Dispenser`

Ingot dial indexes
------------------
ingotSelector and both silo chips share these. A dial
setting above 17 counts as 17.

| # | Ingot    | # | Ingot      | # | Ingot     |
|---|----------|---|------------|---|-----------|
| 0 | off      | 6 | silicon    | 12| steel     |
| 1 | copper   | 7 | silver     | 13| astroloy  |
| 2 | gold     | 8 | constantan | 14| hastelloy |
| 3 | iron     | 9 | electrum   | 15| inconel   |
| 4 | lead     | 10| invar      | 16| stellite  |
| 5 | nickel   | 11| solder     | 17| waspaloy  |

13 and up are superalloys: they need 4x the ore.

ingotSelector's recipe table packs each furnace window into one number,
in digit groups of 4 5 3 3: tMin K, tMax K, pMin and pMax in 100 kPa.
Plain ingots use `1000 10000 010 400` -> `100010000010400`.

Silo order protocol
-------------------
ingotSelector writes three messages to the `Setting` of every `Dispenser`
housing, each held for 2 ticks: the dial index (1-17), the quantity in
grams (200 or more), then 0. A silo chip treats values up to 99 as an
index and larger ones as the quantity for the last index it saw.

Each silo chip has a table with one entry per dial index. Each entry is a
1 followed by one digit per silo d0..d4: that silo's share of the order
in quarters. For example, constantan on Alpha (Cu Au Fe Pb Ni) is
`120002`: half copper, half nickel.

Attribution
------------
The following were used as a basis for this work.

[Easy Advanced Furnace (All Metals) - Naxster](https://steamcommunity.com/sharedfiles/filedetails/?id=2714184998)

[Silo Control - Nominal_](https://steamcommunity.com/sharedfiles/filedetails/?id=2940662889)
