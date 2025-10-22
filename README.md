# Biogen (BIIB) Shares Outstanding Data

This single-page web application fetches and displays the maximum and minimum common stock shares outstanding for Biogen Inc. (CIK 0000875045) from the SEC's XBRL API. The data is filtered to include only entries with a fiscal year (FY) greater than 2020.

## Features

*   Displays entity name, maximum shares outstanding, and their fiscal year.
*   Displays minimum shares outstanding and their fiscal year.
*   Dynamically updates data for any CIK provided as a URL query parameter (e.g., `index.html?CIK=0001018724`).

## Usage

1.  Open `index.html` in your web browser. It will display data for Biogen Inc. by default.
2.  To view data for a different company, append a `?CIK=` query parameter to the URL, e.g.:
    `index.html?CIK=0001018724`
    (Note: External CIK fetches use a CORS proxy due to browser security restrictions.)
