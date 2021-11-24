Version de Mimirsbrunn actuellement déployée: v1.7.0 https://github.com/CanalTP/mimirsbrunn/tree/v1.7.0


Description des index Elasticsearch

4 index Elasticsearch sont utilisés, 1 par type de données,  accessibles via les alias:

"munin_admin" (Zones administratives: villes, pays, régions, quartiers, ...)
"munin_addr" (Adresses)
"munin_street" (Rues)
"munin_poi" (Points d'Intérêt)

Les settings et mappings associés sont versionnés pour chaque type dans https://github.com/CanalTP/mimirsbrunn/tree/v1.7.0/json


L'ensemble des index utilisés par le géocodeur sont réunis sous l'alias "munin_geo_data"

Query pour autocompletion

"Bragi" est l'API chargée d'exposer les services du géocodeur, et de construire les requêtes à la base Elasticsearch.

La query Elasticsearch est construite dynamiquement en fonction de la query utilisateur,  langue, filtres, etc.
https://github.com/CanalTP/mimirsbrunn/blob/v1.7.0/libs/bragi/src/query.rs

Requête d'autocompletion en Français:

```
{
  "query": {
    "bool": {
      "must": [
        {
          "bool": {
            "should": [
              {
                "term": {
                  "_type": {
                    "value": "addr",
                    "boost": 20.0
                  }
                }
              },
              {
                "term": {
                  "_type": {
                    "value": "admin",
                    "boost": 19.0
                  }
                }
              },
              {
                "term": {
                  "_type": {
                    "value": "stop",
                    "boost": 18.0
                  }
                }
              },
              {
                "term": {
                  "_type": {
                    "value": "poi",
                    "boost": 1.5
                  }
                }
              },
              {
                "term": {
                  "_type": {
                    "value": "street",
                    "boost": 1.0
                  }
                }
              }
            ],
            "boost": 30.0
          }
        },
        {
          "bool": {
            "should": [
              {
                "multi_match": {
                  "fields": [
                    "name",
                    "names.fr^1.20"
                  ],
                  "query": "{{query_string}}",
                  "boost": 1.8
                }
              },
              {
                "multi_match": {
                  "fields": [
                    "label",
                    "labels.fr^1.20"
                  ],
                  "query": "{{query_string}}",
                  "boost": 0.6
                }
              },
              {
                "multi_match": {
                  "fields": [
                    "label.prefix",
                    "labels.fr.prefix^1.20"
                  ],
                  "query": "{{query_string}}",
                  "boost": 0.6
                }
              },
              {
                "match": {
                  "zip_codes": {
                    "query": "{{query_string}}",
                    "boost": 1.0
                  }
                }
              }
            ],
            "boost": 1.0
          }
        },
        {
          "function_score": {
            "functions": [
              {
                "field_value_factor": {
                  "field": "weight",
                  "factor": 0.1,
                  "missing": 0.0
                }
              }
            ],
            "boost_mode": "replace"
          }
        }
      ],
      "filter": {
        "bool": {
          "must": [
            {
              "bool": {
                "should": [
                  {
                    "bool": {
                      "must_not": {
                        "exists": {
                          "field": "house_number"
                        }
                      }
                    }
                  },
                  {
                    "match": {
                      "house_number": {
                        "query": "{{query_string}}"
                      }
                    }
                  }
                ]
              }
            },
            {
              "match": {
                "full_label.prefix": {
                  "query": "{{query_string}}",
                  "operator": "and"
                }
              }
            },
            {
              "bool": {
                "should": [
                  {
                    "bool": {
                      "must_not": {
                        "exists": {
                          "field": "coverages"
                        }
                      }
                    }
                  },
                  {
                    "terms": {
                      "coverages": []
                    }
                  }
                ]
              }
            }
          ]
        }
      }
    }
  },
  "from": 0,
  "size": 10,
  "_source": {
    "exclude": [
      "boundary"
    ]
  }
}
```

Une seconde requête plus fuzzy, qui sert de fallback si la 1ère ne retourne aucun résultat

```
{
  "query": {
    "bool": {
      "must": [
        {
          "bool": {
            "should": [
              {
                "term": {
                  "_type": {
                    "value": "addr",
                    "boost": 20.0
                  }
                }
              },
              {
                "term": {
                  "_type": {
                    "value": "admin",
                    "boost": 19.0
                  }
                }
              },
              {
                "term": {
                  "_type": {
                    "value": "stop",
                    "boost": 18.0
                  }
                }
              },
              {
                "term": {
                  "_type": {
                    "value": "poi",
                    "boost": 1.5
                  }
                }
              },
              {
                "term": {
                  "_type": {
                    "value": "street",
                    "boost": 1.0
                  }
                }
              }
            ],
            "boost": 30.0
          }
        },
        {
          "bool": {
            "should": [
              {
                "multi_match": {
                  "fields": [
                    "name",
                    "names.fr^1.20"
                  ],
                  "query": "{{query_string}}",
                  "boost": 1.8
                }
              },
              {
                "multi_match": {
                  "fields": [
                    "label",
                    "labels.fr^1.20"
                  ],
                  "query": "{{query_string}}",
                  "boost": 0.6
                }
              },
              {
                "multi_match": {
                  "fields": [
                    "label.prefix",
                    "labels.fr.prefix^1.20"
                  ],
                  "query": "{{query_string}}",
                  "boost": 0.6
                }
              },
              {
                "match": {
                  "zip_codes": {
                    "query": "{{query_string}}",
                    "boost": 1.0
                  }
                }
              },
              {
                "multi_match": {
                  "fields": [
                    "label.ngram",
                    "labels.fr.ngram^1.20"
                  ],
                  "query": "{{query_string}}",
                  "boost": 1.0
                }
              }
            ],
            "boost": 1.0
          }
        },
        {
          "function_score": {
            "functions": [
              {
                "field_value_factor": {
                  "field": "weight",
                  "factor": 0.1,
                  "missing": 0.0
                }
              }
            ],
            "boost_mode": "replace"
          }
        }
      ],
      "filter": {
        "bool": {
          "must": [
            {
              "bool": {
                "should": [
                  {
                    "bool": {
                      "must_not": {
                        "exists": {
                          "field": "house_number"
                        }
                      }
                    }
                  },
                  {
                    "match": {
                      "house_number": {
                        "query": "{{query_string}}"
                      }
                    }
                  }
                ]
              }
            },
            {
              "match": {
                "full_label.ngram": {
                  "query": "versaillz",
                  "minimum_should_match": "1<75% 6<60% 9<40%"
                }
              }
            },
            {
              "bool": {
                "should": [
                  {
                    "bool": {
                      "must_not": {
                        "exists": {
                          "field": "coverages"
                        }
                      }
                    }
                  },
                  {
                    "terms": {
                      "coverages": []
                    }
                  }
                ]
              }
            }
          ]
        }
      }
    }
  },
  "from": 0,
  "size": 10,
  "_source": {
    "exclude": [
      "boundary"
    ]
  }
}
```

Le cluster Elasticsearch est accessible via Cerebro:
http://cerebro.maps.dev.qwant.ninja/#/rest?host=http:%2F%2Fes:9200 (Dev, données France uniquement)
http://cerebro.maps.qwant.plive/#/rest?host=http:%2F%2Fes:9200 (Prelive, données Monde)


2 templates de query correspondants ("bragi_autocomplete" et "bragi_fuzzy") ont été créés en Dev.