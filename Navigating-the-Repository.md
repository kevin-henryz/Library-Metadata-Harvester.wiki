# Main Screen

Upon opening the repository, the user should open up (on the main branch) to the following files and folders:

<img width="801" alt="Screenshot 2024-04-03 at 2 03 12 AM" src="https://github.com/kevin-henryz/Library-Metadata-Harvester/assets/104286064/e4889443-74b9-4abf-ad6e-35a58aabe603">

## Relevant Root-Level Files

**run_tests.py**: Simple script that can be used to run tests. Refer to the README file for more info on how this is done.

**requirements.txt**: Each line of this text document contains a dependency that must be installed prior to using this application. Refer to the README file for more info on how this is done.

**conftest.py**: Add information about this file here.

**build.py**: A script that can be run to build the application into an executable. Refer to the README file for more info on how this is done.

## Root-Level Directories

**tests**:

&nbsp;&nbsp;&nbsp;&nbsp;**api**:

&emsp;&emsp;**dictTestScript.py**: Add information about this file here.

&emsp;&emsp;**test_LibraryAPI.py**: Add information about this file here.

&nbsp;&nbsp;&nbsp;&nbsp;**data**:

&emsp;&emsp;**smallISBN.txt, isbn-test.txt, and ocn-test.txt**: Text files containing a small sample of some ISBNs/OCNs.

&emsp;&emsp;**'Sample ISBN.txt' and 'Sample OCN.txt'**: Text files containing a large sample of ISBNs/OCNs. This is what realistic &emsp;&emsp;input into the application looks like.

&emsp;&emsp;**out.tsv**: A sample of what an output .tsv file may look like after running the application with multiple sources selected. 

&emsp;&emsp;**tsv**: A directory containing multiple .tsv sample output files for individual sources. 

**src**:

&nbsp;&nbsp;&nbsp;&nbsp;**app.py**: Application source code. 

&nbsp;&nbsp;&nbsp;&nbsp;**webScraping**: A directory containing all web scraping classes, and a base web scraping class which the other classes &nbsp;&nbsp;&nbsp;&nbsp;provide a concrete implementation for.

&nbsp;&nbsp;&nbsp;&nbsp;**util**:

&emsp;&emsp;**dataValidationMethod.py**: A file containing numerous functions that are used to validate and format metadata. 

&emsp;&emsp;**fileProcessor.py**: Add information about this file here.

&nbsp;&nbsp;&nbsp;&nbsp;**gui**: 

&emsp;&emsp;**priorityList.py**: Contains the python code for the GUI screen where users can access and modify their priority list.

&nbsp;&nbsp;&nbsp;&nbsp;**db**: 

&emsp;&emsp;**databaseManager.py**: Contains the python code for helping our application interact with its database. 

&nbsp;&nbsp;&nbsp;&nbsp;**webScraping**: A directory containing all API classes, and a base API class which the other classes provide a concrete &nbsp;&nbsp;&nbsp;&nbsp;implementation for. 