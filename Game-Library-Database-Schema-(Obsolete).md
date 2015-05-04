# TODO: Finalize and replace this page with new, simpler schema

#### games
column name    | type          | description
---------------|---------------|---------------------
id             | INTEGER       | 
title          | TEXT NOT NULL | <sup>Game title (how do we get it ?)</sup>
is_favorite    | BOOLEAN       | 
console        | TEXT NOT NULL | <sup>Should we maintain a list of consoles somewhere ?</sup>
region         | TEXT          | https://en.wikipedia.org/wiki/GoodTools#Country_codes
goodtools_code | TEXT          | https://en.wikipedia.org/wiki/GoodTools#Standard_codes
time_played    | DATETIME      | 
artwork        | TEXT          | <sup>Path to artwork obtained by scraper using TheGamesDB API</sup>
directory      | TEXT          | <sup>path to the directory (how about remote dirs ?)</sup>
filename       | TEXT          | <sup>filename of rom file</sup>


* For now, simple algorithm to get game title based on common file name format ? E.g: "Game Title (Region) [!].ext"



#### schema_version
column name  | type             | description
-------------|------------------|---------------------
version      | INTEGER NOT NULL | <sup>Revision of the schema. For migration</sup>