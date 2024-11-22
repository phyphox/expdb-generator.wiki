# The Frontmatter

The Frontmatter is used to save meta-data and get an overview on the website. As an example we take the frontmatter of the `en/default.md` archetype. It is written in [YAML](https://en.wikipedia.org/wiki/YAML). This means, everything following `#` is comment (until a new line starts). The computer doesn't care about it, it is written just for you.

## default.md
```yaml
---
title: '{{ replace .Name "-" " " | title }}'
date: '{{ .Date }}'
translationKey: # done by phyphox Team
version: '0.4.2'
author: 
  - # Your Name
  - # Another Name
CreativeCommons: ['0', 'BY', 'BY-SA']  # choose. Remove everything else
categories:  # Remove all categories which are not accurate
  - 'Waves and Sound and Optics'
  - 'Mechanics'
  - 'Electricity and Magnetism'
  - 'Thermal and Statistical'
  - 'Astronomy' 
  - 'Quantum'
sensors:  # used by phyphox. Remove those which are not used
  - 'Gyroscope'
  - 'Proximity'
  - 'Accelerometer'
  - 'Magnetometer'
  - 'Light'
  - 'Location'
  - 'Pressure'
  - 'Temperature'
  - 'Humidity'
  - 'Voltage'
  - 'Current'
  - 'Speaker'
levels: ['0', '1', '2a', '2b', '3', '6', '7']  # see doc for explanation. Remove everything else
video: ['no', 'English', 'Localized', 'Silent'] # choose accordingly
requiredMaterials:
  - 'Smartphone only'
  - 'Household items'
  - 'Basic experiment material'
  - 'Special equipment'
tags: # All Tag start upper-case expect for 'phyphox'. This list can be expanded!
  - 'phyphox'
  - 'Smartphone'
  - 'Experiment'
  - 'Gyroscope'
  - 'Coil'
  - 'Shakespeare'
  - 'Demonstration'
---
```
We will go through it step by step.

### --- (three dashes)
These are the beginning and ending of the frontmatter.

### title
The title of the document. You can write your title either within single quotes

> `title: 'my Example 1'`

or double quotes

> `title: "my Example 2"`

You don't need to worry about `'{{ replace .Name "-" " " | title }}'`: It is the code used by Hugo as descriped in chapter [Git & Bash](https://github.com/phyphox/expdb-generator/wiki/Resources-Archetypes#using-git--the-bash).

### date
The date of creation. This field requires [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601). This means, the timestamp can be written like this
```
YYYY-MM-DD
```
> As of writing this, this would be `2024-11-22`

You don't need to worry about `'{{ .Date }}'`: It is the code used by Hugo.

> The timstamp written by Hugo: 2024-11-22T14:15:05+01:00

> We go from year to month to day, seperator `T`, hour, minute, second, seperator `+` or `-`, timezone shift

### translationKey
You don't need to care about this.

### author