# Overview
We mainly scraped two event lists.

First we scraped all CS events from year 2005 to year 2018, using this [event list](https://calendars.illinois.edu/list/2654).

Then we also scraped all LAS events from year 2017, using this [event list](https://calendars.illinois.edu/list/1249)

# Data
We scraped about 1000 events from each event list. That added up to about 2000 events in total. 
Since currently we are at the end of Spring 2018 semester, there aren't that many future events.
As a result, we partitioned the dataset based on some ratio, and used one partition for training, and the other
partition for testing.

As a result, it is normal and expected to see past events in our recommendation list.

# Scraper Implementation Details
The library we use for web scraping is BeautifulSoup.

Since the event list page only shows the first 100 events found, there is no way to fetch all events in one request. 
Instead, we utilized the search function in the event page, and search all events, month by month, year by year, and
aggregate the results.

Also, Many events on the event lists aren't really events we are interested in, for example, last day of 
instruction, reading day, etc. So we filtered out all events which have no event location.
By doing this, we filtered out most of the non-relevant event entries.

Although we are using past data for demo, we do have the implementation for scraping latest events in place.
But since there aren't interesting events by the end of the semester, that piece of code is currently disabled.

scraper.py contains the implementation for the scraper, and the scraped data is stored as csv files.