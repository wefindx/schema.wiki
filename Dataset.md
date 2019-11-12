# atviriduomenys.lt
```yaml
'*': 'dset:dataset'
title: dset:title
name: dset:name
owner: dset:owner
type: dset:type
version: dset:version
website: dset:website
date: dset:date
description: dset:description
stars: dset:stars
flags: dset:flags
resources:
  '*': dset:resources
  ? ''
  : '*': dset:resource.name
    source: dset:resource.source
    objects:
      '*': dset:resource.objects
      ? ''
      : '*': dset:object.name
        source: dset:object.source
        stars: dset:stars
        flags:
        - '*': dset:flags
        properties:
          ? ''
          : '*': dset:property.name
            type: dset:property.type
            flags:
            - '*': dset:flags
            stars: dset:stars
```