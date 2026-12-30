---
title: "Vendora – Jürgen Brandstetter, PhD"
description: "Vendora makes software for grocery stores. I built the AI that reads invoices and purchase orders and updates the inventory."
url: https://brandstetter.io/projects/vendora/
---

![Vendora website](https://brandstetter.io/images/projects/site-vendora-web.webp)

# Vendora

AI that keeps a shop’s inventory in step with its deliveries.

**TL;DR:** Vendora knew what a shop sells, but not what’s on its shelves. I built a large part of the new inventory system, and an AI that matches supplier invoices with the right products.

[Vendora](https://www.vendora.io/) makes software for grocery stores: point of sale, online shop, delivery apps, inventory and loyalty. It’s a Y Combinator company (W23) from New York. The founder, Sunny Singh, grew up in the family’s supermarkets.

## The problem

A supermarket gets deliveries all the time, and each one comes with an invoice. Somebody has to type it in, line by line, or the inventory is wrong.

## What I built

The inventory system was my biggest piece of work: purchase orders, deliveries that arrive in parts, invoices, discounts, and the screens for all of it.

On top of it, an AI helps with the typing:

- It reads the invoices and purchase orders. It has processed more than 10,000 documents.
- It matches each line with the right product in the inventory.
- It works out the quantity. “3x6pc” means 18 bottles.
- It asks a person when a line is unclear.

It isn’t fully automatic, but it’s faster than typing everything in. An eval suite checks that it keeps reading and matching correctly.

## What was hard

**Packaging.** A pallet holds cases, a case holds six-packs, and a six-pack holds bottles. If you open a six-pack, it’s gone, but you have six bottles to sell. So the system counts in the smallest unit and still knows how things were packed. It also has to deal with broken, spoiled and stolen goods.

**Finding the product.** Reading an invoice is one thing. Knowing which product the supplier means is another, because the descriptions are short and unclear. So the AI first looks up possible products in the shop’s catalogue, and then picks one.

**Cost.** Groceries have small margins, so the AI has to be cheap to run.

**Project Link:** <https://www.vendora.io/>\
**Company:** Vendora (YC W23)\
**My Job:** AI Engineer\
**My Age:** 38-39

## Technologies Used

- LLMs that read invoices and purchase orders
- An eval suite for every model and prompt change
- A review step for people, for unclear lines

## Read more

- [Vendora at Y Combinator](https://www.ycombinator.com/companies/vendora)
