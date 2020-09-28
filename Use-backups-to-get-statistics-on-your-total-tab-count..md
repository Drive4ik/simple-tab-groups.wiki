This script gets tab count in STG backups, and outputs CSV.

It may be executed with one optional argument, the directory where your backups are stored in. If the argument is not given, the current working directory is used.

`stg-tabcount-stats.sh <directory>`

```
#!/bin/bash
set -e # Exit on error
command -v jq tr grep >> /dev/null # Check for dependencies.

# Takes one optional argument:
if [ -z ${1+x} ]; then # Is 1st argument not set?
    listing=$(ls stg-backup-*.json)
else # Directory to look in was specified.
    listing=$(ls $1/stg-backup-*.json)
fi
# Any furhter arguments will just be ignored.

for i in $listing; do # For each backup file
     count=$(jq '.groups[].tabs[].url' $i | wc -l) # Get total tab (url) count of all groups.
     timestamp=$(tr '~' '-' <<< $i | tr '@' '-' | cut -d- -f 3-7)
     # date=$(cut -d- -f 1-3 <<< $timestamp)
     # time=$(cut -d- -f 4-5 <<< $timestamp | tr '-' ':')
     echo "$timestamp;$count"
done
```
Throw that in to LibreOffice Calc, and you'll have something looking like this:
![Tabs count over time, looking like stocks.](https://c7.ee/l/gh/tab-stonks.png)

For more detailed stonks, having an ID for each backup, and getting data per-group could visualize what groups are moving, what are stuck.