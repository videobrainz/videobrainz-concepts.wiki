This are my initial thoughts of what VB entities could be.
For now, I'm using entity names based on BookBrainz and/or MusicBrainz; whether or not they need video-ification remains to be seen.

# Work

This would be the basic entity for a video.
It represents the video in general, but not any specific edition (e.g. "director's cut"), or publication (e.g. "Spanish DVD Release").
For TV series, there should probably be a separate work per episode.

* dukeja: The notion of work here I think is very different than the idea of work in MusicBrainz, for example.  I think Work in the video context is closer to the notion of Recording in MusicBrainz.  It's a production.  But what I think you're talking about is what a studio films.  After filming they then go through various editing and release processes that can be modeled separately.  I tend to prefer the name "Production" for this reason.  A production implies that there are things "in the can"; that can be subsequently mixed, cut, and processed into various forms and released in various forms.  The the thing common to all of that is a single production.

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
  * Recording?? (dukeja).  For example, Stanley Kubrik's use of various recordings in the soundtracks of his movies.  Or if a certain song is played in a movie.  Those songs are usually credited.  Sometimes those songs are re-recorded for the movie, sometimes they're not.

# Edition

This would be a specific edition of a work

For the purpose of playback tracking etc, this would probably be the appropriate entity.

# Publication

This would be a specific release of one or more Editions.
DVD, Blu-Ray, and digital would have separate publication entries (and would each have multiple entries for each different release package).

* (dukeja): The possible inclusion of multiple Editions is not to imply that they are from the same underlying Work.  They may be derived works "The Making of...."; or complementary (News reels at the time the movie was originally released).  They may also include other items that aren't videos: music, still images, documents.

# Artist

* (dukeja) I'm leaning in favor of "Person" as BookBrainz has done.

# Group

A group of Person's that may be a corporation, production studio, ad-hoc group, that has some kind of identity.

# Series

A series (ordered or unordered) of other entities (probably homogenous).
Would apply to all sorts of groupings.

* (dukeja): What do you mean by homogenous?

# Collection

A collection is tied to a specific VB user/editor. It can be public or private, but typically only the owner can add/remove entries.

* (dukeja): does it necessarily have to be tied to a specific VB user/editor?  I certain can see this as a use case.  But what about official collections - or perhaps Sets? - like the 2015 Academy Award Winners.  Other sites support this kind of concept and I think it would be good to support it as well.  Perhaps this is separate from "Collection".

# Open Questions
1. TV: Should a TV show and/or season be separate entities? Or would they simple be Series?
   * dukeja: There certainly is a separate notion of show and season; and I think that show would have attributes separate from season.  In general I advocate separate entities.  They have different attributes and relationships.  They do share some things in common with the more general idea of Series; but many of their attributes are unique to them.
2. Performance: Do credits (acting credits, technical credits, ...) belong at the Work or Edition level?
   * One idea could be to "inherit" credits, combined with "negative" credits (to block a specific credit from being inherited). That would avoid duplication.
   * (dukeja): I think most credits would be at the "Work" (what I prefer to refer to as "Production") level.  For major Movie productions this can be HUGE.  But Edition will also need credits where such information is available.
3. Box Sets: Similar to the discussions over at MusicBrainz; should these just be Publications, or should there b
   * (dukeja): was this cut off?
   * (dukeja): Different boxed sets mean different things.  For example, some boxed sets are intended as a package; but others are simply a bundling.  In fact, it's not uncommon to have a Boxed Set that has a UPC code; and in it are full DVD packages - each with their own UPC codes.
4. In digital releases, extra content (making of, blooper reel, ...) will usually be in separate files. Should those then be separate Works?
   * (dukeja): It's not just for digital releases as I said before.  Most DVD's include extra material beyond the main feature.  It's VERY common to have a "Bonus" disc included which will contain many such things; including previews of other Movies.  In fact, you might find that same "Preview" video on multiple separate releases, as well as on YouTube and other digital content providers.
5. Publications: Because of the various split points (format, packaging, ...), perhaps these need to be more like a Release Group in MusicBrainz, with some sub-entity akin to a Release?
