# Overview
Due to limited time, we did not set up a separate database server in our backend,
instead, we simply read in all data from files upon server startup, and update files with changes from time to time.

This is not the most scalable solution, but since our data size and target user size are small, this naive
approach still suffices at this moment and scale. If we have more time, we would have set up a MySQL for our
data storage.

# Implementation

In most cases we use csv files to store data. For example, all the event data is stored as csv files, and user profile
data is also stored as csv files. We also have a regular text file storing user names, in the same order as the data
in the user profile file.

Since Python has built-in library with csv support, we used that module to support our simple data storage scheme.