# paper-dump

this project contains code for performing tape dumps for the folio cluster to tape

All dumps are initiated with the bin/papertape-cron.sh

| file | purpose | notes |
| ---  | ---             | ---       |
|[papertape-cron.sh](https://gitlab.sas.upenn.edu/hpc/paper-dump/wikis/papertape-cron.sh)| initiate serial dumps  of paper data onto tape in changer | all dumps start here|
|[papertape-prod_dump.py](papertape-prod_dump.py)|call python code and dump data to tapes|called by papertap-cron.sh|

