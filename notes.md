# ELK Day 01-02

## Setup
- docker compose up -d : containers start
- docker ps : chal rahe containers

## Dev Tools commands
- PUT students/_doc/1 {...} : ID ke saath document
- POST students/_update/1 {"doc": {...}} : partial update
- DELETE students/_doc/<id> : document hatao
- match query : analyzed search (case se farak nahi)
- term + name.keyword : exact search (case-sensitive)

## Seekha
- text vs keyword ka farak
- index ka naam galat likha to Elasticsearch naya index bana deta hai

since db :- with the use of since sb when we restart or update some filter in pipeline then it dont make any duplicate. 
/dev/null :- Book mark will be deleted automatically.
while saving the doc , at the end of the we must (enter),other wise it will not write (last line)

## Index templates and aggregation field names

**Idea:** a template is a mapping written in advance. Any new index whose name
matches `index_patterns` gets that mapping automatically.

**Without a template (dynamic mapping)**
- Elasticsearch guesses the type. Every string becomes `text` plus a
  `.keyword` sub-field.
- To aggregate or sort on `level`, I must write `level.keyword`.
- Two copies of every string are stored.

**With a template (I define `level` and `service` as `keyword`)**
- I write `"field": "level"` directly. No `.keyword`.
- Fields I did NOT put in the template (like `message`, `host.name`) are still
  dynamic, so they still need `.keyword`.
- A template only applies to NEW indices. To apply it to an existing index I
  must delete and reload it.

**What I never write in an aggregation:** the mapping type. I only write the
aggregation type (`terms`) and the field NAME. The type lives in the mapping.

**Wrong field name = no error, just empty buckets.**
- `level.keyword` after the template: empty (the sub-field does not exist)
- `message.keyword`: works (still dynamic)

**Habit:** run `GET <index>/_mapping` before writing a query.

### In my own words
- Why does a template make my queries shorter?
       because we dont need to write type , it is in already our templates.
- Why do `message` and `level` behave differently after the template?
         Because msg is a text and level is a keyword.



        Galti	Status	Result
Syntax galat (comma, quote, bracket tuta, querry)	400	Error, parsing_exception ya x_content_parse_exception
Index hi nahi hai (logstash_app_lgs)	404	Error, index_not_found_exception
Field ka naam galat (level.keyword jahan exist nahi karta)	200	Successful, par khaali

   Query	Kya aana chahiye	               Error ka naam
1. "querry" (spelling galat)	         400	parsing_exception ya x_content_parse_exception, unknown query jaisa message
2. logstash_app_lgs (index naam galat)	 404	index_not_found_exception, no such index
3. level.keyword (field naam galat)	     200, successful	Error nahi, buckets khaal

index template :- While we are mapping we write msg :{"type": "text",
"fields":{"keyword":{"type":"keyword"}
because we need to search any specific data then we can use msg.keyword . 

LOGSTASH :- dissect vs grok 
           dissect is cpu freindly and if log template is fixed then we will use dissect only.
           grok uses regex( regular expression) that means , if coming data template is not set or fixed  then we use grok because it manages the change in templates.
      ::- since db bookmark
          it controls the reading of data , because it restricts the duplicates. 
          If it is mounted on some where like  volume then when we will restart container then  data will be same . 
    : -  IF error is 404 then it means asking endpoints or index or documents are not available.
    :- If error is 400 then it means syntax is wrong .
    :- if erro is 200 that means everything is correct . 

POV (point of view):-

    app.logs (text) --> grok --\
                             +--> date --> Elasticsearch (template) --> Kibana
    app.jsonl (JSON) --> json --/

search_after :- To count from last seen.
Point in Time (PIT):- To take a Frozen snapshot of the index.
  
benefit of breaking function:- Without going live of ES, we can Test and identify the bug.


ILM :- index life cycle managment::- It is used to manage indices  , So once policy defined it works automatically (Hot -> Warm->cold-->frozen/Delete).
Roll Over::- Once log is full or reached max set no then automatically it will create the new one. 
Diff between normal and stream data :-  Stream data - It is for time series logs in which we write only name and hidden backing indices are coming and getting automatically roll over.
                                    :- Normal - Normal indicies are single indices and updation/edit gets easy because we can do it manually.



Processors (Why order matter ?):- Because if timestamp will be come first then it will search ts , and because it will not found so ingestion pipe line will be broked.

\\ (use of this):- it gives the literal meaning . eg for service we use this in grok pattern.

_stimulate :: For dry run we use this means kind of sandbox , nothing will be saved just to check how it will work .


use of on_failure :- Because of this nothing will be lost , like when in production , if suppose any data lost because of mismatch in grok then it will be saved here so none data will be lost.

Ingestpipeline vs Logstash ::- when data is coming from kafka , mongo db etc then we use logstash, and if it is coming beats or from python then we use ingestpipeline because load on ram will be less and it works with in the elasticsearch so it is more useful in this case.


Component Template:

If certain mappings (such as @timestamp, level, or service) or index settings (such as number_of_shards or number_of_replicas) are shared across multiple index templates, define them once inside a Component Template (PUT _component_template/<name>) instead of repeating them everywhere.

An Index Template (PUT _index_template/<name>) then combines them using composed_of: ["<comp_1>", "<comp_2>"].

Merging & Overrides: Multiple component templates in composed_of are merged together when applied. If two component templates define the same setting or field, they do not automatically fail just for being listed together—later entries in composed_of or merge behavior determine precedence, though incompatible mapping types or invalid settings can cause errors.

Priority: priority belongs on the Index Template (not on individual component templates) and determines which matching index template takes precedence when a new index matches multiple templates.

## 17. Elasticsearch Cluster Basics

### Core Architecture
* **Cluster:** A collection of one or more nodes (servers/containers) working together to store and search all data.
* **Node:** A single running instance of Elasticsearch that participates in the cluster.
* **Index:** A logical namespace where related documents are stored (similar to a database table).
* **Primary Shard:** A physical partition of an index that holds the original data. Every write operation goes to the primary shard first.
* **Replica Shard:** An exact copy of a primary shard used for high availability (failover) and scaling read/search requests.

---

### Why Cluster Health Turns Yellow on a Single Node
* **Rule:** Elasticsearch **never** places a primary shard and its replica shard on the same node (otherwise, if that node crashes, both copies are lost).
* **Single-Node Behavior:** By default, a new index creates `1 primary` and `1 replica` shard. On a 1-node setup, the primary shard starts (`STARTED`), while the replica remains `UNASSIGNED` because there is no second node.
* **Health Statuses:**
  * `Green`: All primary and replica shards are assigned.
  * `Yellow`: All primary shards are assigned, but one or more replica shards are unassigned (data is safe, but no failover).
  * `Red`: One or more primary shards are unassigned (some data is unavailable).
* **Fix for Dev/Single Node:** Set `number_of_replicas` to `0` so no unassigned shards remain.

---

### Useful Cluster Inspection Commands
* `GET _cluster/health` — Checks overall status (`green`/`yellow`/`red`), node count, and unassigned shard count.
* `GET _cat/nodes?v` — Lists active nodes along with their assigned roles (`node.role`).
* `GET _cat/indices?v&s=index` — Lists all indices, health, shard counts, and storage size.
* `GET _cat/shards?v&s=index` — Shows every shard's type (`p` = primary, `r` = replica) and state (`STARTED` or `UNASSIGNED`).
* `GET _cluster/allocation/explain` — Explains the exact reason why a shard is unassigned.

---

### Shard Sizing & Node Roles
* **Shard Sizing Rule of Thumb:** Aim for **10 GB to 50 GB** per shard in production. Too many tiny shards waste memory and slow down cluster metadata; overly large shards take a long time to recover.
* **Node Roles:** In large clusters, tasks are split across dedicated nodes:
  * **Master (`m`):** Manages cluster state, index creation/deletion, and shard allocation.
  * **Data (`d`):** Stores shards and handles CRUD/search operations.
  * **Ingest (`i`):** Executes ingest pipelines before indexing documents.
  * **Coordinating:** Routes incoming search/bulk requests and merges results from data nodes.
 
  * Prefix Query: Searches for documents where a field starts with the given text prefix (e.g., matching values beginning with a specific string).

Wildcard Query: Matches field values using * (any characters) or ? (single character) pattern wildcards when exact terms aren't known.

Fuzzy Query: Finds matching terms despite minor spelling mistakes or typos using character edit distance (fuzziness: "auto" scales allowed edits by word length).

Query String Query: Parses boolean/fielded search expressions (like AND, OR, and field:value) in a single text query string.

IDs Query: Fetches documents directly by matching one or more specific document _id values from an index.

Constant Score Query: Wraps a filter or query so matching documents receive a fixed/constant score (optionally multiplied by boost) instead of relevance scoring.

Dis Max (dis_max) Query: Runs multiple sub-queries and scores documents primarily by the highest-scoring sub-query, optionally adding a fraction (tie_breaker) of other matching sub-queries' scores.

