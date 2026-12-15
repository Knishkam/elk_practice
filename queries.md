GET _cluster/health
PUT students
POST students/_doc/2
{
  "name": "shivam",
  "age": 21,
  "city":"amethi"
}
PUT students/_settings
{
  "index": {
    "number_of_replicas": 0
  }
}
GET students/_search
PUT students/_doc/1
{
  "name": "RAHUL",
  "age": 65,
  "city": "kanpur"
}
GET students/_doc/1
DELETE students/_doc/nzBAPqEBvumEHXzNTC2w
GET students/_search
POST students/_update/1
{
  "doc":{
  "age": 23
  }
}
GET students/_doc/1
DELETE students/_doc/njA8PqEBvumEHXzNwS30
GET students/_doc/1
GET students/_search
{
  "query": { "match": { "city": "kanpur"} }
}
GET students/_search
{
  "query":{"match": {"name": "rahul"} }
}
GET students/_search
{
  "query": { "term": { "name.keyword": "rahul" }}
}
GEt students/_search
{
  "query": { "term": { "name.keyword": "RAHUL" }}
}

PUT app_logs
{
  "mappings": {
    "properties": {
      "@timestamp": { "type": "date" },
      "level": { "type": "keyword" },
      "service": { "type": "keyword" },
      "message": { "type": "text" },
      "status_code": { "type": "integer" }
    }
  }
}
GET app_logs/_mapping

GET app_logs/_search
{
  "query": {
    "term": { "level": "ERROR" }
  }
}

GET app_logs_nhi/_search
{
  "query" : {"term" : { "level" : "ERROR" } }
}

POST app_logs/_doc
{
  "@timestamp": "2026-10-15T10:30:00Z",
  "level": "warn",
  "service": "payment",
  "status_code": 500,
  "message": "all good"
}

POST app_logs/_doc
{
  "@timestamp": "2026-10-25T10:32:00Z",
  "level": "pass",
  "service": "operations",
  "status_code": 300,
  "message": "database received and saved"
}

POST app_logs/_doc
{
  "@timestamp": "2027-02-24T02:50Z",
  "level": "info",
  "service": "authorization",
  "status_codea": 2004,
  "message": "Payment done"
}

GET app_logs/_search
{
"query": { "term" : { "level": "pass" } }
}

GET app_logs/_search
{
  "query": { "match_all": {}}
}






GET app_logs/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "message": "database" } }
      ],
      "filter": [
        { "term": { "level": "pass" } },
        { "range": { "status_code": { "gte": 300 } } }
      ]
    }
  }
}

GET app_logs/_search
{
  "query": {
    "bool": {"filter": [
      {"term": { "level": "warn"}},
      { "range": { "status_code": { "gte": 300 }}}
    ]}
  }
}

GET app_logs/_search
{
  "query": {
    "bool": {
    "filter": [
      {
        "range": {"status_code": {"gte": 300}}
      }]
  }
}
  }

GET app_logs/_search
{
  "query": {
    "bool": {
      "should": [
        { "term": { "level": "warn" } },
        { "range": { "status_code": { "gte": 300 } } }
        
      ]
    }
  }
}

POST app_logs/_bulk
{"index": {}}
{"@timestamp": "2026-02-02T02:05Z", "level": "INFO", "service": "auth", "status_code": 200, "message": "message_linke_ok"}
{"index": {}}
{"@timestamp": "2026-04-05T05:20Z", "level": "ERROR", "service": "Warn", "status_code": 600, "message":"magic happening"}

GET app_logs/_search
{"query": {"match_all": {}}}


GET app_logs/_search
{
  "query": { "match_all": {} }
}

GET app_logs/_search
{
  "size": 2,
  "sort": [
    {
      "@timestamp": {
        "order": "desc"
      }
    }
  ],
  "_source": [ "@timestamp", "level", "message"],
  "query": { "match_all": {}}
}

GET app_logs/_search 
{
  "query": {
    "range": {
      "@timestamp": {
        "gte": "2026-10-01",
        "lte": "2026-10-31"
      }
    }
  }
}
GET app_logs/_search
{
  "query": {
    "range": {
      "@timestamp": {
        "gte": "now-10m"
      }
    }
  }
}

GET app_logs/_search
{
  "query": {
    "range":{
      "@timestamp": {
        "gte": "now-10m",
        "lte": "now"
      }
    }
  }
}

GET app_logs/_search
{
  "query":{"range":{ "@timestamp": { "lte": "now" } }
  }
}

GET app_logs/_search
{
  "query": {
    "range":{
      "@timestamp": {
        "gte":"2026-10-15T10:00:00Z",
        "lte":"2026-10-15T10:59:59Z"
      }
    }
  }
}


GET app_logs/_search
{
  "size": 0,
  "aggs": {
    "logs_per_level":{
      "terms": {"field": "level"}
  } }
}

GET app_logs/_search
{
  "size":0,
  "aggs": {
    "avg_status": {"avg": { "field": "status_code"} },
      "max_status": {"max": {"field":"status_code"} }
    }
  }



GET app_logs/_search
{
  "query": { "range": { "@timestamp": { "lte": "now" } } }
}




GET app_logs/_search
{
  "query": {
    "range": {
      "@timestamp": { "lte": "now" }
    }
  },
  "aggs": {
    "logs_per_level": {
      "terms": { "field": "level" }
    }
  }
}

GET app_logs/_search
{
  "size": 0,
  "query": {
    "range": {
      "@timestamp": { "lte": "now" }
    }
  },
  "aggs": {
    "logs_per_level": {
      "terms": { "field": "level" }
    }
  }
}


GET app_logs/_search
{
  "size": 0,
  "aggs": {
    "logs_per_month": {
      "date_histogram": {
        "field": "@timestamp",
        "calendar_interval": "month"
      }
    }
  }
}



GET app_logs/_search
{
  "query": {"terms": {
    "level": [
      "abc",
      "warn"
    ]
  }}
}


GET app_logs/_search
{
  "query": {
    "exists": {
      "field": 
        "status_code"
    }
  }
}


GET app_logs/_search
{
  "query": {"match_phrase": {
    "message": "database received"
  }}
}

GET app_logs/_search
{
  "query": {
    "multi_match": {
      "query": "payment",
      "fields": ["service", "message"]
    }
  }
}


GET app_logs/_search
{
  "query": {
    "bool": {
      "must": [
        {"term": {
          "service": "payment"
        }}
      ],
      "filter": [
        {"bool": {
          "should": [
            {"term": {"level": "error"}},
            {"range": {"status_code": {"gte" : 500}}}]
            
        }}
      ]
    }
  }
}

GET app_logs/_search
{
  "query": {
    "bool": {
      "filter": [ { "range": { "status_code": { "gte": 300 } } } ],
      "should": [ { "term": { "level": "ERROR" } } ]
    }
  }
}

GET app_logs/_search
{
  "query": {
    "bool": {
      "filter": [ { "range": { "status_code": { "gte": 300 } } } ],
      "should": [ { "term": { "level": "ERROR" } } ],
      "minimum_should_match": 1
    }
  }
}



GET app_logs/_search
{
  "query": {"match": {"message": "database"}},
  "highlight": {
    "fields": {"message":{}},
  "pre_tags": ["<b>"],
    "post_tags": ["</b>"]
  }
}


GET app_logs/_count

GET app_logs/_search
{
  "size": 5,
  "sort": [
      {"@timestamp": "desc"},
      {"_doc": "asc"}
      ],
    "query": {
      "match_all":{}
    }
}
  
GET app_logs/_search
{
  "size": 20,
  "sort": [
    {
      "@timestamp": {
        "order": "desc"
      }
    },
    {"_doc": "asc"}
  ],
  "search_after": [1792575464538,92],
  "query": {"match_all": {}}
}


// logstash 
GET logstash_app_logs/_count

GET logstash_app_logs/_search
{
  "size": 0,
  "aggs": {
    "per_msg": { "terms": {"field": "msg.keyword"
  }}}
}

DELETE logstash_app_logs

GET logstash_app_logs/_count

GET logstash_app_logs/_mapping



PUT _index_template/logstash_app_logs_template
{
  "index_patterns": ["logstash_app_logs"],
  "template":{
    "mappings":{
      "properties":{
        "@timestamp": {"type": "date"},
        "level": {"type": "keyword"},
        "msg": {"type": "text"},
        "service":{"type": "keyword"}
          
        }
    }
  }
}

DELETE logstash_app_logs

GET logstash_app_logs/_mapping
GET logstash_app_logs/_search
{
  "size": 0,
  "aggs": { "per_level": { "terms": { "field": "level" } } }
}

PUT _index_template/logstash_app_logs_template
{
  "index_patterns": ["logstash_app_logs"],
  "template": {
    "mappings": {
      "properties": {
        "@timestamp":{"type":"date"},
        "level":{"type":"keyword"},
        "service": {"type": "keyword"},
        "msg": {
          "type": "text",
          "fields":{"keyword":{"type":"keyword"}}
        }
  }
    }}
}

GET logstash_app_logs/_count


GET logstash_app_logs/_search
{
  "size": 20
}

GET logstash_app_logs/_mapping

GET logstash_app_logs/_search
{
  "size": 0,
  "aggs": {
    "failure_tags": {
      "terms": {
        "field": "tags.keyword",
        "missing": "NO_TAGS"
      }
    },
    "by_message": {
      "terms": {
        "field": "message.keyword",
        "size": 10
      }
    }
  }
}
GET logstash_app_logs/_search
{
  "size": 0,
  "aggs": {
    "filure_tags": {
      "terms": {
        "field": "tags.keyword",
        "missing": "NO_TAGS"
      }
    },
    "by_message": {
      "terms": {
        "field": "message.keyword",
        "size": 10
      }
    }
  }
}

GET logstash_app_logs/_search 
{
  "size": 5,
  "_source": ["tags", "level", "status_code", "message"]
}

GET logstash_app_logs/_mapping

GET logstash_app_logs/_search
{
  "size": 3
}



GET logstash_app_logs/_search
{
  "size": 0,
  "aggs": {
    "by_type": { "terms": { "field": "type.keyword"}},
    "by_level": { "terms": { "field": "level" }}
  }
}




GET logstash_app_logs/_search
{
  "query": {
    
    "terms": {
      "tags.keyword": [
        "_grokparsefailure", "_jsonparsefailure", "_dateparsefailure"
      ]
    }
  }
}


POST app_logs/_pit?keep_alive=1m



POST app_logs/_pit?keep_alive=5m

GET _search
{
  "size": 3,
  "query": { "match_all": {} },
  "pit": { "id": "<>", "keep_alive": "1m" },
  "sort": [ { "@timestamp": "desc" } ],
  "search_after": [********, *]
}


GET _cluster/health



PUT _ilm/policy/logs_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {"rollover": {"max_docs": 3 }}
      },
      "delete": {
        "min_age": "1m",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}



PUT _index_template/logs_template
{
  "index_patterns": ["logs"],
  "data_stream":{},
  "template": {
    "settings": { "index.lifecycle.name": "demo_logs_policy"},
    "mappings": {
      "properties": {
        "@timestamp": {"type": "date"},
        "level": {"type": "keyword"},
        "msg": {"type": "text"}
      }
    }
      
    }
  }

POST logs/_doc
{ "@timestamp": "2026-11-04T10:00:00Z", "level": "ERROR", "msg": "test 1" }


GET _data_stream/logs
GET demo-logs/_ilm/explain


DELETE _data_stream/logs
PUT _cluster/settings
{ "persistent": {"indices.lifecycle.poll_interval": null }
}


POST _ingest/pipeline/_simulate
{
  "pipeline": {
    "processors": [
      { "grok": {
          "field": "message",
          "patterns": ["%{TIMESTAMP_ISO8601:ts} \\[%{WORD:service}\\] %{LOGLEVEL:level} status=%{NUMBER:status_code:int} %{GREEDYDATA:msg}"]
      } },
      { "date": { "field": "ts", "formats": ["yyyy-MM-dd HH:mm:ss"], "target_field": "@timestamp" } },
      { "remove": { "field": "ts" } }
    ]
  },
  "docs": [
    { "_source": { "message": "2026-11-03 10:31:00 [auth] WARN status=429 slow response" } }
  ]
}

PUT _ingest/pipeline/app_logs_pipeline
{
  "processors": [
    { "grok": { "field": "message", "patterns": ["%{TIMESTAMP_ISO8601:ts} \\[%{WORD:service}\\] %{LOGLEVEL:level} status=%{NUMBER:status_code:int} %{GREEDYDATA:msg}"] } },
    { "date": { "field": "ts", "formats": ["yyyy-MM-dd HH:mm:ss"], "target_field": "@timestamp" } },
    { "remove": { "field": "ts" } }
  ]
}

POST ingest/_doc?pipeline=app_logs_pipeline
{"message": "2026-11-03 10:32:00 [payment] ERROR status=500 gateway timeout"}


GET ingest/_search

DELETE ingest
DELETE _ingest/pipeline/app_logs_pipeline


POST demo_v1/_doc
{ "level": "ERROR", "status_code": "500", "msg": "gateway timeout" }

get demo_v1/_mapping


PUT demo_v2
{
  "mappings": {
    "properties": {
      "level": { "type": "keyword"},
      "status_code": {"type": "integer"},
      "msg" : {"type": "text"}
      }
  }
}


GET demo_v2


POST _reindex
{
  "source": {"index": "demo_v1"},
  "dest": {"index": "demo_v2"}
}



POST _aliases
{
  "actions": [
    {
      "add": { "index": "demo_v2", "alias": "demo"}
    }]
}


DELETE demo_v1,demo_v2


PUT _snapshot/my_backup
{
  "type": "fs",
  "settings": { "location": "/usr/share/elasticsearch/snapshots" }
}

GET _nodes/settings?filter_path=nodes.*.settings.path.repo


GET _nodes/settings





PUT _snapshot/my_backup
{
  "type": "fs",
  "settings": { "location": "/usr/share/elasticsearch/snapshots" }
}


POST demo_backup/_doc
{
  "level": "ERROR", "msg": "backup test 2"
}

POST demo_backup/_doc
{
  "level": "ERROR", "msg": "backup test 1"
}




GET _snapshot/my_backup/_all


DELETE demo_backup

POST _snapshot/my_backup/snap_1/_restore
{ "indices": "demo_backup" }

POST _snapshot/my_backup/snap_1/_restore
{"indices": "demo_backup"}

GET demo_backup/_search



GET _cluster/health
GET _cat/nodes?v
GET _cat/shards?v&s=index

GET _cluster/allocation/explain

PUT demo_shards
{ "settings": { "number_of_shards": 2, "number_of_replicas": 1 } }

GET _cluster/health
PUT demo_shards_single
{
  "settings": {
    "number_of_shards": 2,
    "number_of_replicas": 0
  }
}


PUT demo_shards/_settings
{ "index":{"number_of_replicas": 0}}


GET _cat/shards?v&h=index,shard,prirep,store&s=store:desc

DELETE demo_shards




---component template---
PUT _component_template/cmp_common_mappings
{
  "template": {
    "mappings": {
      "properties": {
        "@timestamp": { "type": "date" },
        "level":   { "type": "keyword" },
        "service": { "type": "keyword" }
      }
    }
  }
}

PUT _component_template/cmp_common_mappings
{
  "template": {
    "mappings": {
      "properties": {
        "@timestamp": {"type": "date"},
        "level": {"type": "keyword"},
        "service": {"type": "keyword"}
      }
    }
}  }

PUT _component_template/cmp_small_settings
{
  "template": {
    "settings": { "number_of_shards": 1, "number_of_replicas": 0 }
  }
}





PUT _index_template/cmp_demo_template
{
  "index_patterns": ["cmp-demo-*"],
  "composed_of": ["cmp_common_mappings", "cmp_small_settings"],
  "priority": 200
}
GET logstash_app_logs/_search
{
  "query": {
    "prefix": {
      "service": "pay"}
    }
}


GET logstash_app_logs/_search
{
  "query": {
    "wildcard": {
      "service": "*ment"
      }
    }
  }
  
1. Fuzzy Query (Typo / Spelling Tolerant Search)
JSON
GET logstash_app_logs/_search
{
  "query": {
    "fuzzy": {
      "service": {
        "value": "payment",
        "fuzziness": "auto"
      }
    }
  }
}
2. IDs Query (Document ID Search)
JSON
GET app_logs/_search
{
  "query": {
    "ids": {
      "values": [
        "ozAzP6EBvumEHXzN3S39"
      ]
    }
  }
}
3. Constant Score Query (Fixed Boosted Score with Filter)
JSON
GET app_logs/_search
{
  "query": {
    "constant_score": {
      "filter": {
        "term": {
          "level": "ERROR"
        }
      },
      "boost": 1.2
    }
  }
}
4. Disjunction Max (dis_max) Query (OR Match with Tie Breaker & Boost)
JSON
GET app_logs/_search
{
  "query": {
    "dis_max": {
      "tie_breaker": 0.7,
      "boost": 1.2,
      "queries": [
        {
          "match": {
            "message": "saved"
          }
        },
        {
          "term": {
            "service": "payment"
          }
        }
      ]
    }
  }
}
5. Bool Query with must (AND Match in Same Document)
JSON
GET app_logs/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "message": "saved"
          }
        },
        {
          "term": {
            "service": "payment"
          }
        }
      ],
      "boost": 1.2
    }
  }
}
  
GET logstash_app_logs/_search
{
  "query": {
    "prefix": {
      "service": "pay"}
    }
}

PREFIX and WILD CARD 
GET logstash_app_logs/_search
{
  "query": {
    "wildcard": {
      "service": "*ment"
      }
    }
  }
  
GET logstash_app_logs/_search



































































