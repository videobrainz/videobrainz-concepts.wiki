Converting this from the singular opinion of one person to the working copy of the ontology.

(zastai): Currently seems very film-focused; a TV show doesn't really fit in very nicely. There would probably need to be an entity that could capture a TV show format (e.g. The Voice, Big Brother) which would then link to all various different TV shows based on that format (and show > season > episode). I suppose "Format" could also cover cases where TV shows are "remade", like The Prisoner and V.

# Recording (was Work)

This would be the basic entity for a video.  It represents the collection of recordings prior to the editing process.  A whole host of people go into the production of this work.  It represents the video in general, but not any specific edition (e.g. "director's cut"), or publication (e.g. "Spanish DVD Release").

## Entity Links
* Recording
  * Based On/Remake Of/Use Of...
* Edition
  * A specific video that is the result of an editing process applied to a Recording.
* Person
  * Cast relationships: <<u>Person</u>(Actor), <u>Person</u>(Role), <u>Recording</u>>
  * Crew relationships: <<u>Person</u>(Crew), <u>Job</u>(Crew Position), <u>Recording</u>>

## Cross-Brainz Links
* BookBrainz
  * Work
    * Based On
    * Is The Basis For
* MusicBrainz
  * Release Group
    * Has Soundtrack
  * Recording

# Edition

This would be a specific edition of a work.  It represents the result of an editing process on the raw artifacts produced for a <u>Recording</u>.  For the purpose of playback tracking etc, this would probably be the appropriate entity.

# Publication

This would be a group of <u>Edition</u>'s that have been bundled together and released as a single package.  The theatrical release, broadcast, DVD, Blu-Ray, and digital releases would all have separate publication entries.

# Person

This would be a person, real or fictitious.  <u>Recording</u>'s reference <u>Person</u>'s for the cast and crew as well as the roles the cast plays.  Roles might reference real or fictitious people.  Cast and Crew always represent real people.

# Group

A group of Person's that may be a corporation, production studio, ad-hoc group, that has some kind of identity.

# Series

A series (ordered or unordered) of other entities (probably homogenous).
Would apply to all sorts of groupings.

* (dukeja): What do you mean by homogenous?
  * (zastai): That you could have a Series of Editions, a Series of Jobs, ... but not a Series that contained Groups, Publications and Recordings.

# Collection

A collection is tied to a specific VB user/editor. It can be public or private, but typically only the owner can add/remove entries.

* (dukeja): does it necessarily have to be tied to a specific VB user/editor?  I certain can see this as a use case.  But what about official collections - or perhaps Sets? - like the 2015 Academy Award Winners.  Other sites support this kind of concept and I think it would be good to support it as well.  Perhaps this is separate from "Collection".

# Job

A job is a position a crew member supports in the creation of a video.  Examples include "Director", "Editor", "Cameraman", etc.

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
