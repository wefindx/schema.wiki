```yaml
aliases:
  en: ['topic']
  lt: ['tema']
  cn: ['话题']
descriptions:
  en: subject of discussion
```

## inf.li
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

## halfbakery
```yaml
'*': _:wefindx/idea#object      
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

## metaculus
```yaml
'*': ''            
activity: {'*': ''}                    
author: {'*': ''}  
can_use_powers: {'*': ''}              
close_time: {'*': ''}                  
comment_count: {'*': ''}               
created_time: {'*': ''}                
id: {'*': ''}      
last_activity_time: {'*': ''}          
metaculus_prediction:                  
- {'*': ''}        
page_url: {'*': ''}                    
possibilities:     
  type: {'*': ''}  
prediction_timeseries:                 
- '*': ''          
  community_prediction: {'*': ''}      
  distribution:    
    avg: {'*': ''} 
    num: {'*': ''} 
    var: {'*': ''} 
  num_predictions: {'*': ''}           
  t: {'*': ''}     
publish_time: {'*': ''}                
resolution: {'*': ''}                  
resolve_time: {'*': ''}                
status: {'*': ''}  
title: {'*': ''}   
url: {'*': ''}     
votes: {'*': ''}
```

## community.singularitynet.io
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