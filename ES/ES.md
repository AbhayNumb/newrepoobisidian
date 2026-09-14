Elasticsearch is a distributed search and analytics engine, scalable data store, and vector database built on Apache Lucene
UseCase
1. **Observability**
	1. Logs, metrics, and traces
	2. Application performance monitoring (APM):
	3. Real user monitoring (RUM):
	4. OpenTelemetry
2. **Search**
	1. Full-text search
	2. Vector database
	3. Semantic search
	4. Hybrid search
	5. Build search experiences:
	6. Retrieval augmented generation (RAG)
	7. Geospatial search:
3. **Security**
	1. Endpoint security
	2. Threat hunting:
	3. Security information and event management (SIEM)

**The Elasticsearch data store**
An _index_ is the fundamental unit of storage in Elasticsearch, and the level at which you interact with your data.
Behind the scenes, Elasticsearch divides each index into _shards_ and distributes them across the nodes in your cluster. The horizontal scaling of your _primary_ shard into _replica_ shards across other nodes allows your index to handle large volumes of traffic efficiently. Replica shards provide fault tolerance, keeping your data available even when an individual node's response fails.
## [Index components](https://www.elastic.co/docs/manage-data/data-store/index-basics#index-components)
- [**Documents**](https://www.elastic.co/docs/manage-data/data-store/index-basics#elasticsearch-intro-documents-fields): The JSON objects that hold your data, including system-managed metadata fields like `_index` and `_id`.
- [**Mappings**](https://www.elastic.co/docs/manage-data/data-store/index-basics#elasticsearch-intro-documents-fields-mappings): Definitions that specify field data types, and control how data is indexed and queried. Understanding field data types helps you write effective queries and avoid indexing problems.
- [**Settings**](https://www.elastic.co/docs/manage-data/data-store/index-basics#index-settings): Index-level configuration such as shard count, replica count, and refresh interval that controls storage and performance behavior.
## How an index stores data
When you create an index, Elasticsearch doesn't store all its documents in a single location. Instead, it divides the index into one or more shards and distributes those shards across the nodes in your cluster. Each shard is a self-contained Apache Lucene index with practical limits on how much data it can efficiently manage, so splitting data across multiple shards keeps individual shards performant. Distributing those shards across cluster nodes adds horizontal scaling and redundancy. The right number of shards depends on your data volume, query patterns, and cluster topology — there is no single correct answer.
You don't interact with shards directly when indexing or searching. Instead, you target the index by name and Elasticsearch routes the operation to the appropriate shards. However, the number and size of shards you configure affects performance and stability.

There are two types of shards:

- **Primary shards**: Every document belongs to exactly one primary shard. The number of primary shards is fixed at index creation, either through an [index template](https://www.elastic.co/docs/manage-data/data-store/templates) or the [`index.number_of_shards`](https://www.elastic.co/docs/reference/elasticsearch/index-settings/index-modules#index-number-of-shards) setting in the create index request.
- **Replica shards**: Copies of primary shards that provide redundancy and serve read requests. You can adjust the number of replicas at any time using the [`index.number_of_replicas`](https://www.elastic.co/docs/reference/elasticsearch/index-settings/index-modules#dynamic-index-number-of-replicas) setting.
# Near real-time search
## 1. The one idea
A successful index/update does not mean the next search will see it.
Search does not read the live write buffer. It reads segments. A refresh turns buffered writes into a new segment that search can open. Until that happens, the doc is in Elasticsearch but not searchable.
That gap is usually ~1 second. That is near real-time, not real-time.
## 2. Layers (simple)
![[Pasted image 20260827191038.png]]![[Pasted image 20260827191143.png]]

People mix these up: refresh = make searchable. flush = make durable on disk.
Lucene’s “index” is a collection of segments + a commit point. Elasticsearch sits a filesystem cache between memory and disk. After refresh, the new segment is in that cache and can be opened like a file — without a full disk commit.
## 3. Why not refresh on every write?
Opening a segment has cost. One segment per document would explode into millions of tiny segments (merge storm, slow search, high heap).
So ES batches: collect writes for ~1s, then one refresh → one (or few) new segments. Later merges combine small segments into bigger ones.
Default behaviour (modern ES): refresh every 1 second, but only if the index was searched in the last 30 seconds. Idle indices skip refresh to save CPU.
## 4. `_refresh` and related knobs
### A. Index setting `refresh_interval`
```cpp
PUT my-index/_settings
{ "index": { "refresh_interval": "1s" } }
```
- `"1s"` — default-ish, good for search-heavy indices
- `"30s"` — fewer refreshes, more ingest throughput, search can lag up to 30s
- `"-1"` — no automatic refresh (bulk load pattern: index everything, then refresh once)
### B. Refresh API
```cpp
POST my-index/_refresh
```
Force “make everything indexed so far searchable now.” Use in tests, admin tools, or after a bulk load. Do not call this on every user write in production.
### C. Per-request `refresh` on index/update/bulk
```cpp
PUT my-index/_doc/1?refresh=true
{ "title": "hello" }

PUT my-index/_doc/1?refresh=wait_for
{ "title": "hello" }
```

| Value | Meaning |
|---|---|
| `false` (default) | Return when write is accepted; search later after interval |
| `true` | Refresh **immediately** (heavy if every request does this) |
| `wait_for` | Don’t start a refresh; **wait** until the next scheduled refresh makes this doc visible, then return |
`wait_for` is the usual “user must see their own write” option without hammering refresh.

# Data streams
Colossus conversation search does not use Elasticsearch data streams. It uses normal indices (`conversation_{tenant}_{org}_{year}`), and CDC upserts the same `_id` when a call changes. 
#### Notes: Elasticsearch data streams
A data stream is one name you search and index into, while ES stores the data in a chain of hidden indices (backing indices). New events go only to the latest index. Old indices stay for search until lifecycle deletes them.
Think: a notebook series — you always write on the current notebook; you can still read every notebook. You do not erase and rewrite page 3 of last year’s notebook as the normal path.
#### Why it exists
Logs / metrics / events never stop. One giant index forever is painful (huge shards, hard to delete old data, expensive hardware for hot data).
Data streams solve that:
- App always talks to `logs-nginx` (one name).
- ES writes only to `.ds-logs-nginx-2026.08.28-000012` (current write index).
- When that index is old or big enough → rollover → `000013` becomes the write index.
- ILM can move `000001`… to cheap disks, then delete.
You do not pick the backing index yourself for normal index/search.
![[Pasted image 20260828003128.png]]
- Read: search hits all backing indices.
- Write: new docs go only to the write index.
- You cannot index into an old backing index as “the stream’s write path.”
#### Rules (from the docs)
Good fit if:
- There is a `@timestamp` (or ES can add one).
- You mostly append (new docs). Updates/deletes are rare.
- You usually do not send the same `_id` expecting overwrite. If you set `_id`, first-write-wins is the expected model.
Bad fit if:
- The same logical record is updated many times (user profile, product, conversation).
- You need last-write-wins on `_id` (CDC upsert).
## Does Colossus use this datastream?

![[Pasted image 20260828003322.png]]
CDC: same conversation indexed again and again (`doc_as_upsert`). Data streams expect new events, not “overwrite conversation 18206.”

# Mapping
Mapping is the schema of an Elasticsearch index: each field’s type, and how it is stored and searched.
Postgres: `ASRLog.manual_conversations_count` is an integer column.  
ES: you must say `level_manual_conversations_count` is a `long`, or a `term`/`range` filter will be wrong (or the field will be inferred as `text`).
### Notes: Mapping and field types (with Colossus)
### 1. What a mapping is
A document is a JSON object (one conversation). A mapping lists its fields and types.
Colossus conversation docs are defined in CDC: `LevelConversationDocument.get_mappings()` (`cdc-pubsub-consumer/es/conversation_document.py`). When CDC creates `conversation_acme_1_2026`, it applies that mapping (or `put_mapping` for new fields only).
![[Pasted image 20260828012216.png]]
### 2. Dynamic vs explicit
![[Pasted image 20260828012303.png]]
Production rule: filters you care about must be explicit. If `level_user_id` were mapped as `text`, `term` queries for user `5` become unreliable.
Dynamic is how you get a mapping explosion: every new custom-field key becomes a new mapped field → cluster memory pain. CDC caps custom-field string length / list size; Colossus has `check_es_field_limit`. Log indices set `index.mapping.total_fields.limit`
### 3. Types that matter here
### Exact vs full text — `keyword` vs `text`
![[Pasted image 20260828012457.png]]`HasMultipleEvaluationsFilter` uses `level_manual_conversations_count` (`long`), not text: `range: { gt: 1 }`.
Many keywords use `normalizer: lowercase` so `"GOOD"` and `"good"` match.
Multi-field (same value, two types)
```python
mapping.field("level_conversation_id", Long(fields={"string": Keyword(normalizer="lowercase")}))
```
Numeric id for `term`; `.string` keyword if you need string match.
##### Numbers and dates
- `long` — ids, counts, channel enums (`level_channel`, `level_manual_conversations_count`)
- `double` — scores (`level_qa_score`, `level_instascore_pcnt`)
- `date` — `level_created`, `level_evaluation_submitted_date` → range filters
Wrong type once indexed → you cannot change `text` → `long` in place. You reindex.
You can add new fields anytime. CDC `_ensure_index_exists` does `put_mapping` for missing properties. Old docs lack the new field until they are upserted again.
##### object vs nested
Object flattens arrays. Two evals {status: done, score: 40} and {status: open, score: 90} can match done AND 90 (cross-object). Wrong for QA slots.

Nested keeps each object as its own mini-doc. Filter “slot 0 status = submitted” stays inside that slot. That is why level_evaluation_slot_0 … _4 and level_insta_evaluation_0 … _2 are Nested.

level_task is Object() — one blob, not an array of independent tasks in the same way.
##### flattened (lookup, not main conversation index)
ConversationLookupDocument maps custom_fields as flattened: many unknown keys without one mapping per key. flattened
Main conversation CDC still setattr custom fields onto the doc (dynamic-ish) — that is the explosion risk; lookup chose flattened on purpose.
### 4. Metadata vs your fields
ES also has metadata: _id, _source, _index.
Conversation _id = asr_log_id. _source is the JSON CDC stored (what list serializers eventually care about after search). You rarely map those yourself. (Old ES “types” inside one index are gone since 7.0. One mapping per index.)
### 5. Runtime fields (know, don’t need yet)
compute a field at search time, no reindex. Smaller index, slower search. Colossus list filters use indexed fields (level_*), not runtime fields.
### 6. `ignore_malformed`
If one conversation has a bad date in a `date` field, ES can reject the whole document. Settings like `index.mapping.ignore_malformed: true` (revamp tests / some templates) skip the bad field, keep the doc. Tradeoff: that field is missing on that doc.

```
LevelConversationDocument.get_mappings()     ← explicit schema
        │
CDC creates index or put_mapping(new fields)
        │
bulk update, _id = asr_log_id
        │
BE filters query mapped names:
  HasMultipleEvaluationsFilter → level_manual_conversations_count (long)
  QA filters → nested path level_evaluation_slot_0.*
```

Postgres type ≠ ES type automatically. CDC builders copy `manual_conversations_count` → `level_manual_conversations_count`. Mapping says it is `long`. Filter assumes `long`. If mapping were `text`, the filter would be wrong even if Postgres is correct.


## Nested vs Object (in-depth)
#####  1. What you put in (same JSON either way)
One conversation, two evaluations:
```json
{
  "asr_log_id": 18206,
  "evals": [
    { "status": "done",  "score": 40 },
    { "status": "open",  "score": 90 }
  ]
}
```

You want: status = done AND score = 90 → should this conversation match?
Human meaning: no. Done is 40; 90 is still open.  
 There is no eval that is both done and 90.
##### 2. `object` — ES throws away which values belonged together
For `object`, Lucene does not store “row 1” vs “row 2”. It stores bags of values per field:
evals.status → [done, open]
evals.score  → [40, 90]
A filter is: “does this document contain `done` somewhere in status and `90` somewhere in score?”
![[Pasted image 20260907214626.png|380]]
`done` is present. `90` is present. Match. That is the cross-object (really cross-row) bug.
Analogy: two shopping lists merged into one fridge.
- List A: milk, eggs
- List B: bread, jam
You ask: “Do we have milk and jam?” Fridge says yes. You never had a list that contained both.
`object` is the fridge. Arrays of objects become one soup.
##### 3. `nested` — each object is a hidden child document
ES still shows one conversation in `_source`. Internally it indexes:
Parent:  conversation 18206
  Child 0:  status=done,  score=40
  Child 1:  status=open,  score=90
  A nested query says: “Is there one child where status=done and score=90?”
Child 0: done, but 40 ≠ 90.  
 Child 1: 90, but open ≠ done.  
 No match. Correct.
You must wrap the query:
```json
{
  "query": {
    "nested": {
      "path": "evals",
      "query": {
        "bool": {
          "filter": [
            { "term":  { "evals.status": "done" } },
            { "term":  { "evals.score": 90 } }
          ]
        }
      }
    }
  }
}
```
Without `nested` in the query, even a nested mapping can be queried wrongly. Mapping nested + query as if it were flat still mixes children.

##### 4. Tiny walkthrough
Q1: Conversations with any eval score > 50?
- object: `evals.score` contains 90 → yes.
- nested: some child has score > 50 → yes.  
     Same answer. Single-field filters often look fine with `object`.
Q2: Conversations where the same eval is submitted and score > 80?
- object: submitted exists, 90 exists → false yes.
- nested: need one child with both → correct.
QA filters always combine fields on one evaluation (status + score + assignee + rubric). That is Q2. So slots must be nested.

##### 5. How Colossus does it (not one `evals[]`)
They did not put all evals in one nested array `evals`. They mapped one nested field per slot:
```
level_evaluation_slot_0   nested   { status, score, answers, ... }
level_evaluation_slot_1   nested
...
level_evaluation_slot_4
```

Same nested rule, smaller unit: slot 0’s fields only live with slot 0.
Filter “manual eval submitted with score > 80”:
Query nested path: level_evaluation_slot_0 with those clauses, or
msearch: copy that query to slot_1 … slot_4.
If those slots were object, “submitted” from slot 0 and “score 90” from slot 1 could still AND together on the parent doc.
Insta: level_insta_evaluation_0 … _2, same idea.
Answers inside a slot are nested again (level_custom_form_destructured_answers) so “question X = option Y” does not mix two questions.

##### 6. Why `level_task` is `Object()`
`Object()` means: this JSON is one structure, not “an array of independent twins.”
Typical shape: one task blob on the conversation (assignee, ids, etc.), not “task A vs task B that must not cross-match.”
If you only ever store one object (not an array of peers), `object` vs `nested` barely matters — there is nothing to cross. Nested cost (extra hidden docs, slower queries) is not worth it.
Cross-talk appears when you have `[ {...}, {...} ]` and you filter two fields that must be from the same element.

##### 7. Cost (why not nested everything)
Each nested object ≈ extra Lucene docs. 5 slots × answers × conversations = more files, slower nested queries. Use nested only where identity of the row matters (evals, insta, answers). Use `object` / flat fields for a single blob or a list of scalars (`level_metric_tags` is just keywords, not objects).
![[Pasted image 20260907215333.png|399]]
# Query DSL (Domain Specific Language)
## 1. Query DSL
Think of Query DSL as a tree of clauses, not SQL.
Leaf clauses look at one field: `term`, `terms`, `range`, `match`, `exists`.
Colossus does not write that JSON by hand. `elasticsearch_dsl.Q` (`ElasticQ` in `base.py` / `custom_filters.py`) builds the tree, then the client serializes it.
```
ElasticQ("terms", level_user_id=[42, 99])
# → {"terms": {"level_user_id": [42, 99]}}
```
A request looks like:
```json
POST conversation_tenant_1_2026/_search
{
  "query": {
    "bool": {
      "filter": [
        { "terms": { "level_user_id": [42] } },
        { "range": { "level_created": { "gte": "2026-01-01" } } }
      ]
    }
  }
}
```

## 2. Querying vs filtering (query context vs filter context)
Same leaf (`term`, `range`, …) behaves differently depending on where it sits.
![[Pasted image 20260907222044.png]]
In JSON, query context is anything under `"query"` that is not inside `bool.filter` / `bool.must_not`. Filter context is `bool.filter`, `bool.must_not`, and `constant_score.filter`.
Colossus:
- Sidebar / structured filters → `search_obj.filter(...)` → filter context
- Transcript search box → `search_obj.query(...)` → query context (relevance + highlights)

```filters.py Ln 1322–1325
self.search_obj = self.search_obj.filter(date_filters_es_query)
...
self.search_obj = self.search_obj.filter(es_query)
```
``
```filters.pyLn 1189–1189
self.search_obj = self.search_obj.query(query_transformed)
```

## 3. `bool`
`bool` is Lucene AND / OR / NOT, with scoring rules:

| Clause     | Meaning          | Score              |
| ---------- | ---------------- | ------------------ |
| `must`     | Must match (AND) | Contributes        |
| `filter`   | Must match (AND) | Ignored, cacheable |
| `should`   | Prefer / OR      | Contributes        |
| `must_not` | Must not match   | Ignored            |
`should` default: if there is no `must`/`filter`, at least one `should` must match (`minimum_should_match` defaults to 1). If `must` or `filter` is present, `should` is optional unless you set `minimum_should_match`.

Python mapping in this repo:

| Operator     | JSON          |
| ------------ | ------------- |
| `q1 & q2`    | `must`        |
| `q1 \| q2`   | `should` (OR) |
| `~q`         | `must_not`    |
| `.filter(q)` | `filter`      |
```json
{
  "query": {
    "bool": {
      "must": [
        { "match": { "title": "Search" } }
      ],
      "filter": [
        { "term": { "status": "published" } },
        { "range": { "publish_date": { "gte": "2015-01-01" } } }
      ]
    }
  }
}
```
That is the same split Colossus uses: transcript `must`/`query`, chips `filter`.

Nested `bool`s are allowed. Keep them reasonably flat. Colossus already nests for eval vs conversation-level OR (e.g. QA status + “no eval yet”).
In words:

Find documents where all of this is true:

1. The title field talks about “Search” (full-text: analyzed, so it can match `search`, `Search`, etc., depending on the analyzer).
2. status is exactly published.
3. publish_date is on or after 1 Jan 2015.

There is no OR. Everything must hold.
Two lanes:
- `must` / `match` on title — this is the _search_. It decides how well the title matches. That is what `_score` comes from.
- `filter` / `term` + `range` — these are _constraints_. Yes/no only. They do not change the score. They only drop docs that fail.
So: _among published posts from 2015 onward, rank those whose title matches “Search”._
Not: “find title Search or published.” Both filters are extra ANDs, not alternatives.


## 4. Compound queries (the rest)
Family besides `bool`:

- `constant_score` — wrap a filter, give every hit the same score
- `dis_max` — take the best clause score, not the sum (`bool` sums)
- `boosting` — positive query, demote if a negative query also matches
- `function_score` — tweak score with recency, popularity, scripts

Conversation list does not need these. `bool` is enough. Transcript ranking is Lucene/`match`/`span_*`, then UI sort overrides for the table.

## 5. Full-text + filter tutorial (mental model)
That cooking-blog tutorial is the same two-lane model:
Docs : [Docs](https://www.elastic.co/docs/reference/query-languages/query-dsl/full-text-filter-tutorial)
1. `match` / `multi_match` on `text` → analyzed, scored (“fluffy pancakes”)
2. `term` / `range` in `bool.filter` on `keyword` / `date` / numbers → exact (“Breakfast”, May 2023, rating ≥ 4.5)
![[Pasted image 20260907223431.png]]Use `.keyword` (or a real `keyword` field) for exact chips. `term` on analyzed `text` usually returns zero hits.
## 6. `term`