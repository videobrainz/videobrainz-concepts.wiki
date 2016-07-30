## JSON Interface analysis
An analysis of the TMDB JSON Interface and how it may apply to the VideoBrainz schema.

### Configuration
See [TMDB API Doc: Configuration](http://docs.themoviedb.apiary.io/#reference/configuration/configuration/get)

This command retrieves a collection of global variables that applications need to know in order to work with other parts of the API.  The configuration is currently comprised of two parts: image interface constraints, and the set of tags available.

Images are obtained using a URL constructed so:

`{base_url}{size}{image_path}`

The `base_url` is provided in the various image categories in the configuration output.  The `size` options are also provided there.  `image_path` is provided in tables related to other entities.  So a Movie will have a backdrop_image `image_path`; as well as a poster `image_path`.

There appears to be 5 kinds of images: backgrounds, logos, posters, profiles, and stills.  The sizes are all of the form `{dimension}{pixels}`; where `dimension` is `w' or `h` representing width and height respectively.  The special size `original` is supported by all image types and represents the original image uploaded.

`background` and `poster` seem to be associated with Lists, Collections, Movies, and TV Shows.
`logo` seems to be associated with company
`profile` seems to be associated with person
`still` seems to be associated with TV episodes

### Account
See [TMDB API Doc: Account](http://docs.themoviedb.apiary.io/#reference/account/post)

Not much to note here.  VideoBrainz will follow and leverage the Account approach used on other MetaBrainz projects.  However, in the context of VideoBrainz it's useful to note the following from the json response: `"include_adult": false,`.  This indicates, of course, that being able to tag and filter out data about "Adult" content is an important feature for their community.  Something VideoBrainz should definitely consider supporting.

### Authentication
See [TMDB API Doc: Authentication](http://docs.themoviedb.apiary.io/#reference/authentication/get)

One thing to note about this interface is explicit support for guest sessions.  Other than that this isn't something we really need to concern ourselves with.  VideoBrainz will be following an authentication strategy in line with other MetaBrainz projects.

### Certifications
See [TMDB API Doc: Certifications](http://docs.themoviedb.apiary.io/#reference/certifications/certificationmovielist/get)

This one is a concept we'll want to support.  I'm most familiar with these as "Ratings".  The JSON response provides a listing, by country, of the certifications (ratings) assignable to a movie.  The interface also supports certifications for TV shows.  For each certification set for a country, the various rankings are ordered.  This helps support being able to search for Movies (or TV shows) based upon criteria such as "is rated PG"; or "is rated <= PG".  Also, a detailed description of the meaning of the rating is provided.

## Notes
Random notes made during my investigation of the TMDB schema:
* The schema is not directly documented; but the API is.  From that a pretty good approximation of the schema can be constructed.  TMDB uses a JSON API that is [documented here](http://docs.themoviedb.apiary.io/#).
* The API now supports TV shows:

> New! As of October 25, 2013 our TV API has gone live! For more information about the TV api specifically, visit our [TV API forum post](https://www.themoviedb.org/talk/526963d5760ee3490). We're still adding methods so check back for the next week or two for updates.

* Reading the history of TMDB they indicate that they got much of their early data from [OMDB](http://www.omdb.org/).  The OMDB database is still being actively maintained and daily dumps of the database are available for download.  The schema for the OMDB database bears a striking resemblance to the TMDB database.  The obvious conclusion is that TMDB used the OMDB schema as a basis for their work.
* I found an [OMDB API site](http://www.omdbapi.com/).  I have no idea if this is related to OMDB or not.