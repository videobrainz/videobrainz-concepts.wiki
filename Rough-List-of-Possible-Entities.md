This are my initial thoughts of what VB entities could be.
For now, I'm using entity names based on BookBrainz and/or MusicBrainz; whether or not they need video-ification remains to be seen.

# Work

This would be the basic entity for a video.
It represents the video in general, but not any specific edition (e.g. "director's cut"), or publication (e.g. "Spanish DVD Release").
For TV series, there should probably be a separate work per episode.

## Entity Links
* Work
  * Based On/Remake Of/...
* Collection
  * Included In
* Series
  * Part Of

## Cross-Brainz Links
* BookBrainz
  * Work
    * Based On
    * Is The Basis For
* MusicBrainz
  * Release Group
    * Has Soundtrack

# Edition

This would be a specific edition of a work

For the purpose of playback tracking etc, this would probably be the appropriate entity.

# Publication

This would be a specific release of one or more Editions.
DVD, Blu-Ray, and digital would have separate publication entries (and would each have multiple entries for each different release package).

# Artist

# Series

A series (ordered or unordered) of other entities (probably homogenous).
Would apply to all sorts of groupings.

# Collection

A collection is tied to a specific VB user/editor. It can be public or private, but typically only the owner can add/remove entries.

# Open Questions
1. TV: Should a TV show and/or season be separate entities? Or would they simple be Series?
2. Performance: Do credits (acting credits, technical credits, ...) belong at the Work or Edition level?
   * One idea could be to "inherit" credits, combined with "negative" credits (to block a specific credit from being inherited). That would avoid duplication.
3. Box Sets: Similar to the discussions over at MusicBrainz; should these just be Publications, or should there b
4. In digital releases, extra content (making of, blooper reel, ...) will usually be in separate files. Should those then be separate Works?
5. Publications: Because of the various split points (format, packaging, ...), perhaps these need to be more like a Release Group in MusicBrainz, with some sub-entity akin to a Release?
