# Use cases

Create a new vocabulary list
Remove an existing vocabulary list
Export vocabulary list to a path
Import a vocabulary list from a path (both exported lists and simple text files)

Add a word to a vocabulary list
Remove a word from a vocabulary list
Verify if a word is in a vocabulary list

Show lists and their descriptions
Display the content of a vocabulary list

Pick x words randomly from a vocabulary list
Pick the least recently picked x words from a vocabulary list

Show manual

# Internal design of a vocabulary list

Picking the least recently picked words must be optimized. Therefore the words are sorted in ascending order of time of last retrieval. This time can be adequately stored as Unix timestamp.
It's also interesting to keep track of when each word was added, how many words are there, the version of the tool that generated the list ... (complete this list)

So each vocabulary is stored in a file with a header and a body. The header stores metadata about the file, namely:
 - magic number that identifies the file as a vocabulary list from WritingChallenge (7 bytes), corresponding to the C-string "WCHALL";
 - size of the header in bytes/where the body starts (unsigned 8 bytes);
 - size of the body in bytes (unsigned 8 bytes);
 - word count (unsigned 4 bytes)
 - format version (3 byte-sized unsigned integers), mapping to the common X.Y.Z semantic versioning standard;
 - unix timestamp at creation (signed 8 bytes);
 - author of the list (variable sized, the size must appear first as a byte-sized integer);
 - name (variable sized, the size must appear first as a byte-sized integer);
 - description (variable sized, the size must appear first as a 2-byte integer);

The body is composed of several lines, each line storing a word and its metadata:
 - word length
 - word in itself
 - Unix timestamp of creation (signed 8 bytes)
 - Unix timestamp of last retrieval (signed 8 bytes). If there was no retrieval, it's set to zero in order to appear first in the list.

All strings, like names, descriptions and words are C-strings. They must be read safely (e.g. ignoring escape characters) in order to avoid exploits.

