Welcome to the Euterpe wiki!

Database Design Goal

- Migrate to use DAO pattern: http://www.oracle.com/technetwork/java/dataaccessobject-138824.html

- Consider using DBUnit to audit DB class (http://www.marcphilipp.de/blog/2012/03/13/database-tests-with-dbunit-part-1/)

- Need to create properties table (chart history start timestamp, most recently created historical chart timestamp)

UI

- Use Java FX (need to upgrade java to 8)

Interesting Queries

- Most plays over time period by category (song, artist, album, etc)
- Biggest drop in plays over time period (song, artist, album, etc)
- Longest unplayed songs
- Biggest increases in plays
- Average number of plays of songs played in unit time
- Graphs of plays over time between competing categories
- Rankings by class of date added (year)

Notifications

- When category passes in ranking another for all time (should be meaningful, not going from 1 play from 0)
- End of year awards (artist, song, album)
