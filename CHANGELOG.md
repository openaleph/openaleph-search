## Unreleased

### Feat

- **index**: store and return first_seen,last_seen,last_change

## v5.4.0 (2026-11-04)

### Feat

- **indexer**: cap names fields to 65536 values
- **indexer**: try adaptive concurrency [experimental]
- **percolator**: match exact phrases in the percolator and mentions queries
- **settings**: add max_names for keyword fields
- **indexer**: add --unsafe option
- **indexer**: retry better

### Fix

- **tests**: fix index read settings assertion
- **settings**: split multi read indexes
- **mapping**: don't store names field
- **tests**: fix index read settings assertion
- **tests**: fix flaky matching assertion
- pass sync on in delete_entity, filter GeoDistanceQuery by datasets
- **mapping**: don't copy mentioned props to text field
- **highlighter**: drop the names highlighter
- **indexer**: adaptive better by mean
- **indexes**: configure write version as well
- **github/ci**: improve upgrade workflow
- **highlighter**: floor max analyzed offset, respect request param
- **highlighter**: highlight phrases for current shingles field
- **mapping**: ignore keywords above max lucene
- **indexer**: cap indexText at 413 errs

### Refactor

- **mapping**: drop shingles, add index offsets for pages
- drop term vectors and FVH

## v5.3.3 (2026-08-24)

## v5.3.2 (2026-08-24)

### Feat

- **indexer**: drop parallel processes and batch better to make it faster

## v5.3.1 (2026-07-15)

### Fix

- **perf**: reuse process pool and async ES client across bulk index calls
- **docs**: url and footer
- **transform**: fix buggy context
- **index**: use index from alias correctly, lenient synonyms

## v5.3.0 (2026-05-21)

### Feat

- **queries**: MultiMentionsQuery
- reverse percolator lol
- Add percolator index
- Opt-in rigour synonyms at search time
- Make annotations right this time
- **index/entities**: Add version lookup

### Fix

- **mapping**: Revert json/html routing to content field
- **mapping**: Fix default ES properties regression
- **mapping**: Try to tame the date format chaos
- **date format**: Fix upgrade regression and clarify formats
- **matching**: Allow single token names again
- **mapping**: Really don't index text/html properties
- **percolator**: Don't include aliases

### Refactor

- mkdocs -> zensical
- **percolator**: Bake into things indexes instead of sidecar

### Perf

- **transform**: Warm-cache rigour rust AC
- **percolator**: Skip scoring

## v5.2.2 (2026-04-07)

### Fix

- **highlight**: Ensure max_analyzed_offset for default highlighter

## v5.2.1 (2026-03-10)

### Feat

- Add metrics aggregation for numeric types

### Fix

- Fix numerical sorting
- **query**: Fix significant terms sampler tweaking

### Perf

- **query/matching**: Make weak signals opt-in
- Rework highlighting
- Use eager_global_ordinals and improve empty search
- **significant terms**: Use random sampling
- **highlighting**: Try to improve performance

## v5.2.0 (2026-03-02)

### Feat

- **cli**: Add delete by query command
- Store translations separately for highlighting

### Fix

- **highlight**: Exclude some noisy keyword groups
- **query**: Make prefix case insensitive
- **util**: Allow Things descendants queries
- **mapping**: Make stable against mutations and ensure upgrade
- **mapping**: Don't upgrade _source field on existing indexes
- **sampler**: Cap probability correctly
- **search**: Include group fields in include_fields
- **core**: Fix es instantiation
- **parser**: Optionally re-add some excluded fields while dehydrate

### Refactor

- **core**: Refactor ES initialization

### Perf

- **significant terms**: Try to performance
- **query**: Tweak significant terms
- **query/base**: Skip background_filter entirely if not set

## v5.1.2 (2025-12-19)

### Feat

- **entities**: Add explicit index to iter_entity_ids

### Perf

- **matching**: Improve query perf

## v5.1.1 (2025-11-07)

### Feat

- **search**: Expand synonyms search via rigour

## v5.1.0 (2025-11-04)

### Feat

- **transform**: Add namespace enforcement
- **entities**: Add ID index iterator
- Add analyzer debugging via cli
- Index dump actions
- Entity tagging
- **queries/util**: Add include_descendants opt to schemata query
- **queries/util**: Add schemata expand query

### Fix

- **entities**: Sorted ID iterator
- **debugger**: Fix idle time
- **transform**: Catch geo_point format problems
- **indexer**: Properly pass through entity context from aleph

### Refactor

- **transform**: Simplify namespacing
- **index**: Add dedicated "page" index

### Perf

- **query/entities**: Dehydrate search list payloads
- **indexer**: Try out parallel_bulk instead of async
- **transform**: Index phonetics only for Legal entities
- **indexer**: Optimize async handling
- **transform**: Only index name parts for Legal Entities
- **mapping**: Simplify analysis pipeline
- Add contextmanager for bulk indexing to adjust refresh interval
- **index**: Decrease refresh_interval

## v5.0.5 (2025-09-03)

### Perf

- Go back to balanced shards instead of custom routing

## v5.0.4 (2025-09-03)

## v5.0.3 (2025-09-03)

### Perf

- **highlight**: Use unified highlighter instead of f(s)vh

## v5.0.2 (2025-09-02)

## v5.0.1 (2025-09-02)

### Fix

- **highlights**: Try to avoid too long fragments in fvh

## v5.0.0 (2025-09-01)

## v0.0.8 (2025-08-31)

### Fix

- **highlights**: Try to render nicer

## v0.0.7 (2025-08-31)

### Feat

- vibe docs ✨

### Fix

- **parser**: Explicit allow limit=0 in args

## v0.0.6 (2025-08-30)

## v0.0.5 (2025-08-29)

## v0.0.4 (2025-08-28)

### Feat

- More like this for documents

## v0.0.3 (2025-08-27)

## v0.0.2 (2025-08-27)

## v0.0.1 (2025-08-27)

### Feat

- **cli**: Add helper for raw body queries
- Significant terms, fix tests for excluded Page entities
- Add cli interface for search
- Inline matching names magic from yente, drop fingerprints
- Inline some name magic from yente
- Add cli
- Person symbols, make fingerprints a KEYWORD only

### Fix

- Pass through routing key for delete
- Fix numeric sort for dates
- Wrap match query correctly in function score
- **result**: Convert to dict
- **index/entities**: Pass through SearchAuth correctly
- Only denormalize value length on EntitiesQuery
- Fix matching with tests

### Refactor

- Refactor facet_significant and facet_significant_text
- Distinguish between "text" and "content" fulltext field, better highlighting
- Parallel transforming but broken
- Use transformer module for entity formatting
- Refactor module structure
- fingerprints -> rigour.names
- Reduce number of indexes, fix shards via settings
- Make 3.19.0 implementation work

### Perf

- **indexer**: Make faster for 1 currency, fix delete by query
- **agg**: Add default dataset background filter to significant terms
- Pull in copy_to magic from yente, re-add ICU
- This works now
- Use dataset routing (might create unbalanced shards)
- **index**: Add async indexer
- Don't store "with_position_offsets"
