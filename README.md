# Lyrics Search Engine for C++

## Objective
A search engine that takes a database of song lyrics and lets you search it with queries. You type a query and it returns every matching song along with its artist.

## How It Works
- **Cleaning words:** each word is lowercased and has punctuation stripped from the ends, while inner punctuation stays.
- **Inverted index:** a map<string, set<string>> that links each word to every song containing it, so searches don't have to rescan the lyrics.
- **Artist index:** a second map from song title to artist.

**Tools:** C++, VS Code, Git, STL 

## Challenges & Results
The trickiest part was cleaning tokens correctly: punctuation had to come off the ends without breaking words. The `+` and `-` modifiers also had to be read before cleaning. In the end, the program indexes the whole lyrics file, reports the number of songs and artists, and answers any requests from the user.

<img width="383" height="208" alt="image" src="https://github.com/user-attachments/assets/f22d06b8-bb2a-44e6-bd94-dc98c862c0ef" />
