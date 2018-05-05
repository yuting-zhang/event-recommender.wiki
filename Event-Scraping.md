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

# Scraper Details

