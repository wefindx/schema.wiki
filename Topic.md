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
'*': GH:wefindx/schema/Topic#metaculuscom-question
count: 'rest:PageCount'
next: 'rest:Next'
previous: 'rest:previous'
results:
- '*': 'rest:results'
  activity: 'metaculus:activity'
  author: 'metaculus:author'
  can_use_powers: 'metaculus:can_use_powers'
  close_time: 'metaculus:close_time'
  comment_count: 'forums:comment_count'
  created_time: 'db:created_time'
  id: 'db:primary_key'
  last_activity_time: 'forums:last_activity_time'
  metaculus_prediction: 'metaculus:prediction'
  page_url: 'rest:pageurl'
  possibilities:
    format: ''
    high: ''
    low: ''
    scale:
      deriv_ratio: ''
      max: ''
      min: ''
    type: ''
  prediction_timeseries:
  - '*': ''
    community_prediction:
      '*': 'metaculus:community'
      high: 'stats:sample_maximum'
      low: 'stats:sample_minimum'
      q1: 'stats:lower_quartile'
      q2: 'stats:median'
      q3: 'stats:upper_quartile'
    distribution:
      '*': 'stats:distribution'
      high: 'stats:sample_maximum'
      kind: 'stats:probability_distribution'
      low: 'stats:sample_minimum'
      num: 'stats:sample_size'
      s: 'stats:standard_deviation'
      x0: ''
    num_predictions: ''
    t: stats:timeseries_index|lambda x: to.unixtime(x).isoformat()
  publish_time: 'forums:published_time'
  resolution: 'metaculus:resolution'
  resolve_time: 'metaculus:resolve_time'
  status: 'metaculus:status'
  title: 'forums:title'
  url: 'rest:detail_view'
  votes: 'forums:votes'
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