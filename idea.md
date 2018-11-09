## halfbakery
```yaml
'*': _:idea#object      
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