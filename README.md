# Auction.com + Xome + Hubzu Foreclosure Scraper

<a href="https://apify.com/kazkn/foreclosure-auction-listings?fpr=8fp2od"><img src="assets/foreclosure-auction-scraper-auction-com-xome-hubzu-hero.jpg" width="760" alt="Auction.com, Xome and Hubzu foreclosure auction listings merged into one clean, deduplicated spreadsheet with bids, discount and days to auction" /></a>

**[Auction.com + Xome + Hubzu Foreclosure Scraper](https://apify.com/kazkn/foreclosure-auction-listings?fpr=8fp2od)** is an Apify Actor that puts US foreclosure, bank-owned (REO) and short-sale auction listings from Auction.com, Hubzu and Xome into one spreadsheet. Homes listed on several sites are merged into one row, with bids, estimated value, discount and days to auction.

To our knowledge, none of Auction.com, Xome or Hubzu offers an official, public, self-serve API for listings. This Actor gives you one: run it from the Apify Console, the Apify API, the Python or JavaScript client, or an AI agent through the Apify MCP server.

## What you get

- Foreclosed homes for sale, bank-owned homes for sale and REO properties for sale from **Auction.com, Hubzu and Xome** in one run
- One row per property, even when it is listed on two or three sites
- Starting bid, current bid, estimated opening bid (when the site publishes one), estimated value, discount and days to auction
- Sale type, occupancy as reported by the site, beds, baths, size, auction dates (UTC) and the listing link
- Search by state, county, city or ZIP code; the most precise place wins (TX + Harris County, TX gives Harris County only)
- New-and-changed listings mode for daily monitoring: new, rescheduled, repriced, and no longer listed (ended, sold, cancelled or withdrawn)
- A clear status for each site in every run, so a missing site never goes unnoticed
- Export to CSV, Excel, JSON or Google Sheets, or read the results through the API

## Who it is for

Real estate investors, flippers, wholesalers, REO and foreclosure analysts, and proptech teams who want foreclosure data from several auction sites without copying listings by hand.

## Price

Pay per result: **$3.00 per 1,000 listings** plus $0.005 per run start. No subscription. Set a maximum cost per run to cap spending.

## Start

Open the Actor on the Apify Store: **https://apify.com/kazkn/foreclosure-auction-listings?fpr=8fp2od**

Example input:

```json
{
  "counties": ["Harris County, TX"],
  "maxResults": 100
}
```

## Use it from an AI agent

Add the Apify MCP server to your AI client with this URL:

```
https://mcp.apify.com?tools=actors,docs,kazkn/foreclosure-auction-listings
```

Then ask, for example: *"Find bank-owned homes in Houston, TX with an auction in the next 14 days from Auction.com, Xome and Hubzu."*

## Notes

- Public listing data only. No login to any site, no personal data of private individuals, photos as links only.
- Not affiliated with, endorsed by or sponsored by Auction.com, Xome or Hubzu. Please respect each site's terms of use.
- This repository holds documentation and images only. The Actor runs on Apify.
