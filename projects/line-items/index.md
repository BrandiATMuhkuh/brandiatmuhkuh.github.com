---
title: "Line-Items – Jürgen Brandstetter, PhD"
description: "Line-Items turns a picture of a receipt into JSON, with every line item. A private project, built in less than two days."
url: https://brandstetter.io/projects/line-items/
---

![Line-Items website: Convert receipts to JSON](https://brandstetter.io/images/projects/site-line-items-web.webp)

# Line-Items

Take a picture of a receipt and get the data back, with every line item.

[Line-Items](https://www.line-items.com/) turns a picture of a receipt into JSON: the shop, the date, and every product with its price. It’s made for accounting software and expense trackers.

## Ten years of trying

It began with [TagAPrice](https://brandstetter.io/projects/tagaprice/), my bachelor project, where shoppers typed in grocery prices. Typing was far too much work. It would only work if a picture of the receipt was enough. So I tried again every few years:

- 2015: OpenCV and bounding boxes
- 2017: Azure Cognitive Services
- 2021: Amazon Textract
- 2023: an LLM, and it finally worked

## What’s different now

Other tools needed a template for each kind of receipt. Line-Items understands the receipt, so there’s no template to make for a new shop.

I built it in less than two days and launched it in December 2023. It got to the front page of Hacker News. A reader asked for a login by email, and it was there the next day.

**Project Link:** <https://www.line-items.com/>\
**My Job:** Everything\
**Team Members:** 1\
**My Age:** 37

## Technologies Used

- An LLM to understand the receipt
- React with [MUI](https://mui.com/) for the website
- [Firebase](https://firebase.google.com/) for hosting and login

## Read more

- [The launch on Hacker News](https://news.ycombinator.com/item?id=38641528)
