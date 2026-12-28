---
layout: post
title: "How to find Flex Rental Solutions contacts within 60 miles of a venue"
date: 2026-12-28 16:30:00 -0600
categories: [production-av, flex-rental-solutions]
---

A show lands in a city where you do not keep crew. You need to know who you already have near the venue before you start booking flights and hotel rooms.

Flex Rental Solutions can filter staff by city and state in [Staff Availability Search](https://helpcenter.flexrentalsolutions.com/hc/en-us/articles/9484240936343-Staff-Availability-Search). I could not find a radius or ZIP distance search in Flex's help articles. A city search also has an obvious hole in it. Search Minneapolis and you get Minneapolis. Partial text works, so "Minneap" finds it too. A typo does not: "Minnneap" returns nothing, and neither does a contact whose city was typed as "Minneapollis" when you search the correct spelling. The audio tech in St. Louis Park and the rigger in Bloomington are somewhere else in the results, or nowhere.

A few more quirks from poking at contact search. Add a stray space, " Minneap" or "Minneap ", and the same search returns zero results. Search the address for a ZIP code, "55407", and you also get zero, even when a contact has that ZIP. As far as I can tell, address search does not look at the ZIP at all. There is also no way to search contacts by email address. It is wild.

Here is a way to answer "who do we have within 60 miles of this ZIP code" with a Flex contact export and Google Sheets. It takes about 15 minutes the first time. Your contact list stays in your own sheet. The only thing you give a website is the venue ZIP code.

## What you need

- A CSV export of your Flex contacts
- A copy of [this demo spreadsheet](https://docs.google.com/spreadsheets/d/1sxTMvEpn0nNO_zVRyydyfOXWfxHN0g3-iZD0rbfdCfU/copy), loaded with fake contacts so you can see it work before you trust it with yours
- A list of ZIP codes inside your radius, from a free radius tool

The template does the matching. A contact counts if their ZIP code is inside the radius, or if their city is on a short list of spellings you accept. That second half catches people with a city and no ZIP. The first half catches suburbs and misspelled cities, as long as the ZIP is right.

## Step 1: export your contacts from Flex

Go to Contacts, then Contact Manager. Clear any filters, then click Export. The Contact Manager shows 50 contacts per page, but Export includes all of them, not just the page on screen. I checked.

Open the CSV and look at the Address column. In the export I worked from, there were no separate city, state, and ZIP columns. Address was one string: street, city, state, ZIP, country. About a third of the rows had no address at all. Nobody can place those contacts on a map, in Flex or in a spreadsheet. If your export looks like that, fixing the blank addresses in Flex will help you more than anything below.

## Step 2: import the CSV into your copy of the template

Open the demo link and make your own copy. Then check that sharing on your copy says Restricted, named people only. The demo is public because every contact in it is invented. Your copy will hold real people. This sheet is about to hold names and home addresses.

In your copy, use File, then Import, then Upload. Choose "Insert new sheet(s)" and untick "Convert text to numbers, dates, and formulas." That checkbox is what turns a ZIP code like 07001 into 7001. Do not double-click the CSV in Drive, because that skips the import dialog.

Copy the imported rows into the Contacts tab, starting at A2, with Paste special, then Values only. Address should land in column E and Resource Type in column F. Then delete the imported tab.

## Step 3: get the ZIP codes inside your radius

Pick the venue ZIP code and a distance. Sixty miles is a reasonable starting point for "local enough to drive," and you can argue with me about that number in the comments.

For a US search, [ZipZoomer](https://zipzoomer.app/zip-code-radius/) will list every ZIP code within a distance of a center ZIP and let you copy the list with new-line separators. You give it a ZIP code and a distance. You do not give it your contacts. Paste the list into the Radius ZIPs tab, one ZIP per row.

Two warnings about radius lists. Distance is straight line, from ZIP code center to ZIP code center, so it says nothing about drive time or traffic. And ZIP codes on the edge of the circle can fall in or out for reasons that look arbitrary. If someone near the edge matters, add five miles of slack and check them by hand.

## Step 4: list the city spellings you accept

On the City variants tab, write the metro city and the spellings you are willing to accept: Minneapolis, St Paul, Saint Paul. Add abbreviations your team actually types, like LA for Los Angeles. The tab also shows every distinct city name in your contacts. Scan that list around your city. That is where the misspellings live, and you can add the ones you spot.

This is simple on purpose. There is no fuzzy matching magic here. A misspelled city with a good ZIP still gets found by the radius. A misspelled city with no ZIP gets found only after you have seen the misspelling once and added it to the list.

## Step 5: set the search and read the results

On the Results tab, enter the center ZIP, the radius, and the country. If you only want crew, put Freelance Labor and Labor Provider in the resource type cells, spelled the way Flex spells them. Leave them blank to see everyone.

The count to look at is "ZIP only." Those are the contacts the radius found that a city search would have missed: suburbs, typos, and people with a ZIP and no city. Spot-check two or three of them against a map before you trust the list.

If you get zero results, check three things in this order: the radius list pasted correctly, the country setting, and the resource type spelling.

## What this looks like with fake data

I made up [36 contacts around Minneapolis](/blog/assets/files/fake-flex-contacts.csv) and ran them through the method with a 25 mile radius list around 55407 and city spellings for Minneapolis, St Paul, and Saint Paul. The invented data includes a suburb contact in St. Louis Park, a city typed as "Minneapollis," a contact with a ZIP and no city, a contact with a city and no ZIP, two contacts with no address, and a few people in Rochester, Duluth, Chicago, Los Angeles, Newark, and Richmond, Australia.

27 of the 36 came back. 20 of those 27 were found by ZIP only, which means a Minneapolis and St. Paul city search would have missed them. One was found by city only, the contact with no ZIP. Two had no address and could not be placed at all. The people in Rochester, Duluth, and Chicago stayed out, and so did the Australian contact, because the search was set to US.

Fake data proves the spreadsheet works. It says nothing about your data. Your ZIP only count is the interesting number, and I would like to hear what it is.

## Clean up when you are done

Copy the results where you need them, then delete the sheet copy and the CSV from your downloads. Do not share a filled copy with "anyone with the link," and do not paste your contact list into mapping or geocoding websites. The radius tool only ever needs the venue ZIP code.

## How do you do this now?

I looked for Flex users describing this problem in public and found nothing. That could mean the City and State filters are enough, or it could mean everyone quietly exports to a spreadsheet, or keeps a separate labor list, or asks in a group chat who is local.

So tell me. The last time a show landed outside your home area, how did you find local crew? Flex, a spreadsheet, your phone, somewhere else? And if you run the template, what was your ZIP only count?
