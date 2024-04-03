
## Root-Level Repository View

Upon opening the repository, the user should open up (on the main branch) to the following root-level repository view:

![Main Screen](https://github.com/kevin-henryz/Library-Metadata-Harvester/assets/104286064/e4889443-74b9-4abf-ad6e-35a58aabe603)

### Relevant Root-Level Files

- **run_tests.py**: Simple script that can be used to run tests. Refer to the README file for more info on how this is done.
  
- **requirements.txt**: Each line of this text document contains a dependency that must be installed prior to using this application. Refer to the README file for more info on how this is done.
  
- **conftest.py**: Inserts the absolute paths of the directories src, src/util, src/apis, and src/webScraping into the sys.path. This allows Python to search for modules in those directories when you try to import them.

After inserting these paths, you can import modules from these directories using regular Python import statements.
  
- **build.py**: A script that can be run to build the application into an executable. Refer to the README file for more info on how this is done.

### Root-Level Directories

- **tests**:
  - **api**:
    - **dictTestScript.py**: Add information about this file here.
    - **test_LibraryAPI.py**: Add information about this file here.
  - **data**:
    - **smallISBN.txt, isbn-test.txt, and ocn-test.txt**: Text files containing a small sample of some ISBNs/OCNs.
    - **'Sample ISBN.txt' and 'Sample OCN.txt'**: Text files containing a large sample of ISBNs/OCNs. This is what realistic input into the application looks like.
    - **out.tsv**: A sample of what an output .tsv file may look like after running the application with multiple sources selected.
    - **tsv**: A directory containing multiple .tsv sample output files for individual sources.

- **src**:
  - **app.py**: Application source code.
  - **webScraping**: A directory containing all web scraping classes, and a base web scraping class which the other classes provide a concrete implementation for.
  - **util**:
    - **dataValidationMethod.py**: A file containing numerous functions that are used to validate and format metadata.
    - **fileProcessor.py**: Add information about this file here.
  - **gui**:
    - **priorityList.py**: Contains the python code for the GUI screen where users can access and modify their priority list.
  - **db**:
    - **databaseManager.py**: Contains the python code for helping our application interact with its database.
  - **apis**: A directory containing all API classes, and a base API class which the other classes provide a concrete implementation for.

--- 

This layout should make it easier to navigate and understand the structure of your repository.