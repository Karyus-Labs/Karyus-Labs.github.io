---
layout: post
title: "Automating a daily weather report"
date: 2026-04-22
categories: [Data Engineering, Automation]
tags: [Python, Streamlit, python-pptx]
image: https://raw.githubusercontent.com/Karyus-Labs/Karyus-Labs.github.io/1700f9bcc63828900708d4f3b11989d727c51c93/assets/images/ambmet-pipeline.png
description: "A Python app that downloads weather maps and fills in a PowerPoint report."
---

An environmental and meteorological consultancy prepared weather reports by hand. Someone opened three websites, saved the forecast maps and pasted them into PowerPoint. It took 1 to 2 hours each time.

I wrote a Python app that does this work. It was a favour, not a paid job. I built it between January and April 2026.

![Illustration of the weather report work](https://raw.githubusercontent.com/Karyus-Labs/Karyus-Labs.github.io/1700f9bcc63828900708d4f3b11989d727c51c93/assets/images/ambmet-pipeline.png)

## Where the maps come from

* ONS, the Brazilian grid operator: daily forecasts, up to 10 days.
* NOAA GFS: 24-hour precipitation over South America.
* ECMWF: weekly precipitation anomaly, 6 weeks.

The app downloads finished maps. It doesn't process the raw model data.

Each source needed its own script. The ONS portal only works with a logged-in session. ECMWF doesn't always have today's run, so the script goes back up to ten days until it finds the latest one.

## Filling in the slides

The report has a fixed PowerPoint template. In the GFS template, for example, each picture carries a label in its alt text with the source and the forecast day. The script reads the label and swaps in the right map with `python-pptx`. The layout stays as it was.

The interface is a Streamlit page. You choose the source, click once to download the maps and once more to build the report.

The code was written for the company, so it isn't public.
