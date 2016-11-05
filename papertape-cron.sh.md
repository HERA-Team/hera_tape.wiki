# papertape-cron.sh
## overview
used to initiate and schedule dumps new archives for data marked for archiving in the  paperdata database

## dependencies

db dependencies:
  1. paperdata db containing production information about processing status and archive status (maintained by lab)
  2. mtx db containing information about current tape contents and status

The dump process requires a locally configured dump directory
  1. /papertape

## process
  1. script checks for the existence of an $override_file to determine if should continue dumping
  2. it creates a lock file for the process so multiple dumps cannot run simultaneously
  3. runs the dump script itself ([bin/papertape-prod_dump.py](https://gitlab.sas.upenn.edu/hpc/paper-dump/wikis/papertape-prod_dump.py))
  4. after that script completes, it reschedule itself to run again with an "at job" (scheduled as 'now +10 min')

[back to home](home)