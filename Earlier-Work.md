# Results Data Scraping
This Python [script](https://github.com/logicmonkey/python/blob/release/marathon_results.py) can be run from the command line (linux or gitbash on Windows) with:

`$ ./marathon_results.py "kenny kayaker" 2017`

The code then goes to the marathon racing web site's race index page for 2017 and fills a list variable with web links to all race result page files for 2017. It then iterates over each individual race result file and looks for any entry for Kenny Kayaker. It saves any matching entry to another list. When all races have been checked, the results for Kenny Kayaker from that year are printed to stdout.
```
$ ./marathon_results.py "piers bar" 2017

YEAR RACE      PLACE NAME         CLUB    CLASS DIVISION TIME     PROMOTED
2017 Trentham  1     Piers Barber PEN     VM    6        01:12:54 P4
2017 Wolfreton 1     Piers Barber PEN     VM    4        01:10:46
2017 Calder    2     Piers Barber PEN     VM    4        01:02:32
```
Dependencies for the Python script are: re (regular expressions) urllib (to pull data off the web) bs4 (Beautiful Soup data scraping library).

The script is coded in Python 3 but will work on Python 2.7 with minimal changes to the above dependencies.
