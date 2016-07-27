Random notes made during my investigation of the TMDB schema:
* The schema is not directly documented; but the API is.  From that a pretty good approximation of the schema can be constructed.  TMDB uses a JSON API that is [documented here](http://docs.themoviedb.apiary.io/#).
* The API now supports TV shows:

> New! As of October 25, 2013 our TV API has gone live! For more information about the TV api specifically, visit our [TV API forum post](https://www.themoviedb.org/talk/526963d5760ee3490). We're still adding methods so check back for the next week or two for updates.

* Reading the history of TMDB they indicate that they got much of their early data from [OMDB](http://www.omdb.org/).  The OMDB database is still being actively maintained and daily dumps of the database are available for download.  The schema for the OMDB database bears a striking resemblance to the TMDB database.  The obvious conclusion is that TMDB used the OMDB schema as a basis for their work.
* I found an [OMDB API site](http://www.omdbapi.com/).  I have no idea if this is related to OMDB or not.