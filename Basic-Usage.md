All features can be accessed via command line. Initially, only data retrieval, data upload and report generation is supported. Additional data management functions will be enabled once the authentication module is implemented. Let's start drinking!

## Displaying the help page

```
c:\your\directory>kool-aide -h

usage: main.py [-h] [-r {status-report,asset-inventory}]
               [-m {employee,attendance,week-range,project,department,division,position, commendation}]
               [-vw {status-report,asset-inventory}] [--input INPUT_FILE]
               [--output OUTPUT_FILE] [--uid USER_ID] [--password PASSWORD]
               [--quiet] [--interactive] [--format {screen,json,csv,excel}]
               [--limit [RESULT_LIMIT]] [--params PARAMETERS] [--autorun] [-v]
               {add,get,update,delete,generate-report}

A 'fun' interface for AIDE.

positional arguments:
  {create,get,update,delete,generate-report}
                        the action to perform

optional arguments:
  -h, --help            show this help message and exit
  -r {status-report,asset-inventory}, --report {status-report,asset-inventory}
                        report name to generate
  -m {employee,attendance,week-range,project,department,division,position, commendation}, --model {employee,attendance,week-range,project,department,division,position, commendation}
                        the data model to use
  -vw {status-report,asset-inventory, commendation}, --view {status-report,asset-inventory}
                        the data view to use
  --input INPUT_FILE    the input file
  --output OUTPUT_FILE  the output file
  --uid USER_ID         the user id
  --password PASSWORD   user password
  --quiet               quiet mode
  --interactive         interactive mode
  --format {screen,json,csv,excel}
                        result format
  --limit [RESULT_LIMIT]
                        limit the number of records
  --params PARAMETERS   command parameters in json
  --autorun             command is run via another application or script
  -v, --version         show program's version number and exit

Oh, yeah!

```
Note:  Kool-aide is in active development, the sample shown above may change.

## Displaying the application version

```
c:\your\directory>kool-aide --version

# OUTPUT : kool-aide [DEV] v0.0.2
```
Where:
  - first item refers to the application name, kool-aide
  - second item refers to the current release (i.e. DEV = development release). Other valuse may be BETA, PROD etc...
  - third item is the actual version

Note:  Kool-aide is in active development, the sample shown above may change.

## Specific uses

Separate sections are allotted for the usage discussions of important features. You can find the links on the wikis navigation pane.