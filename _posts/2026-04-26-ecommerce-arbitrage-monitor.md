---
layout: post
title: "Listing alerts for Mercado Livre"
date: 2026-04-26
categories: [Data Engineering, Automation]
tags: [Node.js, Puppeteer, MongoDB, Discord]
image: /assets/images/karyus-data-interface.png
description: "A small Node.js app that finds new Mercado Livre listings and posts them on Discord."
---

Good offers on Mercado Livre, the largest marketplace in Brazil, don't stay up for long. I wrote a small app that looks for new listings and posts them on Discord. My test search was for used Nintendo Switch consoles.

![Listings found by the app](/assets/images/karyus-data-interface.png)

## How it works

You paste the address of a search into a local web page and start a scan. The app opens the results with Puppeteer and reads the title, price and link of each listing. Socket.io shows the progress on the page.

Every listing has an ID. MongoDB stores it in a field that must be unique, so the same listing is never saved twice. If the ID is new, the app sends a message to Discord with the price and the link.

![Alerts on Discord](/assets/images/discord-notification.png)

This is a personal project that runs on my computer. The code isn't public.
