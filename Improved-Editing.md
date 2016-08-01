BookBrainz and MusicBrainz are both moving towards an improved editing paradigm.  Both efforts find their roots in a series of blog articles by Oliver Charles ([NES Part 1](https://ocharles.org.uk/blog/posts/2012-07-10-nes-does-it-better-1.html), [NES Part 2](https://ocharles.org.uk/blog/posts/2012-07-12-musicbrainz-database-abstraction-choices.html), [NES Part 3](https://ocharles.org.uk/blog/posts/2012-07-20-nes-does-it-better-2.html)).

# The NES Block Posts
The first blog post starts by presenting a clear reason why the existing editing system needs to be improved/replaced.

Oliver Charles in [NES Part 1](https://ocharles.org.uk/blog/posts/2012-07-10-nes-does-it-better-1.html):
> This shows the amount of votes a day - generally around 6000. An impressive number, but it’s not inline with the size of the open edit queue. The mere fact that open edits is growing is cause for alarm enough. The edits will eventually get applied - as mentioned above after the 2 week voting phase they get applied anyway. However, and this is the crucial problem, they are being applied without sufficient peer review. We pride ourselves on data quality, but without ample peer review, we risk losing this magnificant quality.

He then goes on to outline the New Editing System to move the editing/reviewing process to be more inline with the git merge-request paradigm.

# BookBrainz ideas
LordSputnik has indicated that BookBrainz started from the NES ideas but has diverged since that time.  The details of that divergence are not written down anywhere I can get to.  So details are TBD beyond what I can determine from the source code in the BookBrainz git repository.

From a schema perspective, the pattern seems to be the following (by perusing the SQL in [bookbrainz/bookbrainz-sql](https://github.com/bookbrainz/bookbrainz-sql).  There seems to be two tables that are part of the process for all entity types:

    CREATE TABLE bookbrainz.entity (
            bbid UUID PRIMARY KEY DEFAULT public.uuid_generate_v4(),
            type bookbrainz.entity_type NOT NULL
    );
    ALTER TABLE bookbrainz.entity ADD FOREIGN KEY (bbid) REFERENCES bookbrainz.entity (bbid);

    CREATE TABLE bookbrainz.entity_redirect (
            source_bbid UUID,
            target_bbid UUID,
            PRIMARY KEY (
                    source_bbid,
                    target_bbid
            )
    );
    ALTER TABLE bookbrainz.entity_redirect ADD FOREIGN KEY (source_bbid) REFERENCES bookbrainz.entity (bbid);
    ALTER TABLE bookbrainz.entity_redirect ADD FOREIGN KEY (target_bbid) REFERENCES bookbrainz.entity (bbid);

I have yet to divine what purpose these serve.  But all other entity types are tied to them as we'll see.  Another two tables also serve an important role in the revision system:

    CREATE TABLE bookbrainz.revision_parent (
            parent_id INT,
            child_id INT,
            PRIMARY KEY(
                    parent_id,
                    child_id
            )
    );

    CREATE TABLE bookbrainz.revision (
            id SERIAL PRIMARY KEY,
            author_id INT NOT NULL,
            created_at TIMESTAMP WITHOUT TIME ZONE NOT NULL DEFAULT timezone('UTC'::TEXT, now())
    );
    ALTER TABLE bookbrainz.revision ADD FOREIGN KEY (author_id) REFERENCES bookbrainz.editor (id);
    ALTER TABLE bookbrainz.revision_parent ADD FOREIGN KEY (parent_id) REFERENCES bookbrainz.revision (id);
    ALTER TABLE bookbrainz.revision_parent ADD FOREIGN KEY (child_id) REFERENCES bookbrainz.revision (id);

I also don't fully understand why these are structured this way.  It provides a means for revisions to be related to one another in parent/child relationships.  Purely from the table structure it could allow circular relationships, and full many-to-many relationships to be constructed.  I don't know what this is intended to model.  Is this for bundling "data" revisions into a single larger "revision"?  I have no idea.

For every entity type 3 different tables are constructed.  For the following I'll use `{entity_type}` where a specific entity type record would exist.  For every entity the following tables would be created:

    CREATE TABLE bookbrainz.{entity_type}_header (
            bbid UUID PRIMARY KEY,
            master_revision_id INT
        );
        ALTER TABLE bookbrainz.{entity_type}_header ADD FOREIGN KEY (bbid) REFERENCES bookbrainz.entity (bbid);

    CREATE TABLE bookbrainz.{entity_type}_revision (
            id INT,
            bbid UUID,
            data_id INT,
            PRIMARY KEY (
                    id, bbid
            )
    );
    ALTER TABLE bookbrainz.{entity_type}_revision ADD FOREIGN KEY (id) REFERENCES bookbrainz.revision (id);
    ALTER TABLE bookbrainz.{entity_type}_revision ADD FOREIGN KEY (bbid) REFERENCES bookbrainz.{entity_type}_header (bbid);
    ALTER TABLE bookbrainz.{entity_type}_header ADD FOREIGN KEY (master_revision_id, bbid) REFERENCES bookbrainz.{entity_type}_revision (id, bbid);

    CREATE TABLE bookbrainz.{entity_type}_data (
        id SERIAL PRIMARY KEY,
        { Entity Type Specific Data Fields and constraints }
    );
    { Entity Type Specific Foreign Keys }
    ALTER TABLE bookbrainz.{entity_type}_revision ADD FOREIGN KEY (data_id) REFERENCES bookbrainz.{entity_type}_data (id);

# Some other Design Goals
But before we investigate that here I want to throw out another idea to address the "we risk losing this magnificent quality" issue.  First some policy statements.  These may not reflect MetaBrainz policy, but I think they're close.  These are in order of importance:

1. Accuracy is paramount (although I think there is a sense that suitable surrogates can be used in the absence of perfectly accurate data in some cases).
2. Some data is better than no data.  And a corollary, slight improvements are better than no improvements.
3. Any minimum data criteria should be kept very low.  If it's accurate, and adds to the dataset - it should be accepted.  The reason for this is to try to lower the bar for some editors.  If they have data that isn't in the database; please let them add it.

# Metrics Idea
So, I propose that we add two metrics to all entities.  These would be best done in combination with NES:

1. Completeness.  This is a measure of how complete the data is on the entity.  Not all attributes of an entity should necessarily contribute to the completeness metric.  Think of it this way.  If the absence of the data means that the entity is considered incomplete; then that data should count.  This could be a very useful metric in focusing on what needs the most work.  This metric would be fairly objective.  Also, all attributes of an entity don't need to be weighted the same.  The idea here is - the lower the completeness score; the more folks should try to work on it.
2. Quality.  This is a subjective score most of the time.  How this is calculated is still fuzzy in my mind.  But I would tie it to reviews.  The basic idea I'm shooting for is that reviewers would provide a quality ranking.  But the final quality metric wouldn't simply be an average of those votes.  I think that reviewers should also have a ranking based upon how respected they are in the community.  And, the more times the data for an entity has been reviewed should be factored in.  So, for example, an entity with an average ranking of 8 (out of 10); but with a single review; should have a lower quality metric than an entity with an average ranking of 8 (out of 10); but with 100's of reviews.

