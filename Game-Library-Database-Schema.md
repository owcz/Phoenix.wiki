#### games
column name  | type      | description
-------------|-----------|---------------------
id           | INTEGER   | 
title        | TEXT      | <sup>Game title (how do we get it ?)</sup>
is_favorite  | BOOLEAN   | 
console      | TEXT      | <sup>Should we maintain a list of consoles somewhere ?</sup>
region       | TEXT      | https://en.wikipedia.org/wiki/GoodTools#Country_codes
gtcode       | TEXT      | https://en.wikipedia.org/wiki/GoodTools#Standard_codes
file_path    | TEXT      | <sup>Full path to the rom file on disk (how about remote files ?)</sup>
time_played  | DATETIME  | 
artwork      | TEXT      | <sup>Obtained from artwork scraper using TheGamesDB API</sup>

* For now, simple algorithm to get game title based on common file name format ? E.g: "Game Title (Region) [!].ext"



#### schema_version
column name  | type             | description
-------------|------------------|---------------------
version      | INTEGER NOT NULL | <sup>Revision of the schema. For migration</sup>