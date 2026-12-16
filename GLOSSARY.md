# StarHop

StarHop turns each day's NASA Astronomy Picture of the Day into a captioned Mac desktop picture.

## Source

**APOD**:
NASA's Astronomy Picture of the Day service, which publishes one **Entry** per day.
_Avoid_: NASA API, the feed

**Entry**:
One day's post from **APOD**, with a title, an explanation, and a **Source Image**.
_Avoid_: an APOD, post, article

**Entry Date**:
The date on which **APOD** published an **Entry**.
_Avoid_: APOD date (when it means the Entry's date), run date

**Latest Entry**:
The most recently published **Entry**, which is what StarHop fetches unless asked for a specific **Entry Date**.
_Avoid_: today's APOD, current APOD, today's picture

## Images

**Source Image**:
The picture StarHop downloads for an **Entry**, either the **Original** or the **Resized** variant. For a video **Entry**, it is the still NASA provides.
_Avoid_: background, HD image, thumbnail

**Original**:
The full-quality upload of a **Source Image**. StarHop prefers this variant.
_Avoid_: hdurl, full-res

**Resized**:
NASA's recompressed copy of a **Source Image**, used when the **Original** can't be downloaded.
_Avoid_: HD image, hdurl

**Wallpaper**:
The image StarHop makes for an **Entry**: its **Source Image** with the **Caption** drawn on it. There is exactly one per **Entry**, identified by its **Entry Date**.
_Avoid_: desktop picture, captioned image, output, test image

**Archive**:
The collection of every **Wallpaper** StarHop has made, one per **Entry Date**, kept for the user to browse.
_Avoid_: output folder, history, cache

**Apply**:
To make a **Wallpaper** the desktop picture on every display.
_Avoid_: set the background, install

## Caption

**Caption**:
All the text StarHop draws on a **Wallpaper**, made of a **Title** and an **Explanation**.
_Avoid_: overlay, text

**Title**:
The **Entry**'s title, as shown in the **Caption**.

**Explanation**:
The **Entry**'s explanation as readable text, without site notices, the "Tomorrow's picture" line or leftover markup.
_Avoid_: body, text, description

**Credit**:
The photographer and copyright holder of an **Entry**'s **Source Image**. Not currently part of the **Caption**.
_Avoid_: copyright, attribution
