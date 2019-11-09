```yaml
aliases:
  en: ['topic']
  lt: ['tema']
  cn: ['话题']
descriptions:
  en: subject of discussion
```

## infty.xyz-topic
```yaml
'*': ''
_id: {'*': ''}
fields:
  blockchain: {'*': ''}
  body: {'*': ''}
  categories:
  - {'*': ''}
  comment_count: {'*': ''}
  created_date: {'*': ''}
  data: {'*': ''}
  editors:
  - {'*': ''}
  is_draft: {'*': ''}
  languages: {'*': ''}
  owner: {'*': ''}
  parents:
  - {'*': ''}
  source: {'*': ''}
  title: {'*': ''}
  type: {'*': ''}
  unsubscribed:
  - {'*': ''}
  updated_date: {'*': ''}
model: {'*': ''}
pk: {'*': ''}
type: {'*': ''}
```

## halfbakery.com-idea
```yaml
annotations:            
- '*': _:comment#object 
  date: {'*': '_:creation-date#isodate'}         
  last_modified: {'*': '_:last-updated#isodate'}    
  text: {'*': '_:body-text#string'}              
  userlink: {'*': '_:userlink#url'}              
  username: {'*': '_:username#string'}           
author:
  '*': '_:author'
  date: {'*': '_:creation-date#isodate'}         
  userlink: {'*': '_:userlink#url'}              
  username: {'*': '_:username#string'}           
body: {'*': '_:body-text#string'}                
category: {'*': '_:category#string'}             
links:
  - '*': '_:link#object'
    date: {'*': '_:creation-date#isodate'}
    last_modified: {'*': '_:last-updated#isodate'}
    link: {'*': '_:url#url'}
    title: {'*': '_:title#string'}
    userlink: {'*': '_:userlink#url'}
    username: {'*': '_:username#string'}                        
subcategory: {'*': '_:subcategory#string'}       
title: {'*': '_:title#string'}                   
votes:
  "*": "_:vote"
  negative: {'*': '_:positive-vote-count#integer'}                                                
  positive: {'*': '_:negative-vote-count#integer'}
```

## metaculus.com-question
```yaml
{"count": {"*": ""},
 "next": {"*": ""},
 "previous": {"*": ""},
 "results": [{"url": {"*": ""},
   "page_url": {"*": "GH:wefindx/terms/Address#location-url-nestedorderedset|to.string"},
   "id": {"*": ""},
   "author": {"*": ""},
   "title": {"*": ""},
   "status": {"*": ""},
   "resolution": {"*": ""},
   "created_time": {"*": ""},
   "publish_time": {"*": ""},
   "close_time": {"*": ""},
   "resolve_time": {"*": ""},
   "possibilities": {"low": {"*": ""},
    "high": {"*": ""},
    "type": {"*": ""},
    "scale": {"max": {"*": ""}, "min": {"*": ""}, "deriv_ratio": {"*": ""}},
    "format": {"*": ""}},
   "can_use_powers": {"*": ""},
   "last_activity_time": {"*": ""},
   "activity": {"*": ""},
   "comment_count": {"*": ""},
   "votes": {"*": ""},
   "prediction_timeseries": [{"t": {"*": "GH:wefindx/terms/Timestamp#time-dates-real1dpoint|to.integer"},
     "distribution": {"s": {"*": ""},
      "x0": {"*": ""},
      "low": {"*": ""},
      "num": {"*": ""},
      "high": {"*": ""},
      "kind": {"*": ""}},
     "num_predictions": {"*": ""},
     "community_prediction": {"q1": {"*": ""},
      "q2": {"*": ""},
      "q3": {"*": ""},
      "low": {"*": ""},
      "high": {"*": ""}},
     "*": ""}],
   "metaculus_prediction": [{"*": ""}],
   "*": ""}],
 "*": ""}
```

## community.singularitynet.io-post
```yaml
'*': ''
categories:
- {'*': ''}
content_encoded: {'*': ''}
copyright: {'*': ''}
description: {'*': ''}
docs: {'*': ''}
generator: {'*': ''}
image: {'*': ''}
items:
- '*': ''
  author: {'*': ''}
  categories:
  - {'*': ''}
  comments: {'*': ''}
  content_encoded: {'*': ''}
  description: {'*': ''}
  enclosures:
  - {'*': ''}
  guid: {'*': ''}
  link: {'*': ''}
  pub_date: {'*': ''}
  source:
    title: {'*': ''}
    url: {'*': ''}
  title: {'*': ''}
language: {'*': ''}
last_build_date: {'*': ''}
link: {'*': ''}
managing_editor: {'*': ''}
pub_date: {'*': ''}
title: {'*': ''}
ttl: {'*': ''}
web_master: {'*': ''}
```