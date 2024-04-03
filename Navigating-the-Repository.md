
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
    - **dictTestScript.py**: Imports various API and web scraping modules for gathering library metadata from different sources. It defines a function `run_apis` to run the search for single or multiple APIs and input types. You may have to modify it to fit your needs.
    - **test_LibraryAPI.py**: This script defines a test suite for testing the responses of various library APIs with ISBN and OCN identifiers. It utilizes the pytest framework for testing and the pytest.mark.parametrize decorator to generate test cases for each combination of API class and identifier type.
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
    - **fileProcessor.py**: Contains functions to verify the format and validity of files containing ISBNs or OCNs (Online Computer Library Center Numbers). 
  - **gui**:
    - **priorityList.py**: Contains the python code for the GUI screen where users can access and modify their priority list.
  - **db**:
    - **databaseManager.py**: Contains the python code for helping our application interact with its database.
  - **apis**: A directory containing all API classes, and a base API class which the other classes provide a concrete implementation for.

--- 

## Program Flow 'app.py'
Here is a general overview of the functions that drive this program, starting with `start_search()`

### Function List:

- **start_search()**:
  Validates output options and starts the search process.

- **perform_search()**:
  Performs the search operation based on the provided data.

- **finalize_search()**:
  Finalizes the search operation by resetting states and notifying the user.

- **fetch_and_update_missing_data()**:
  Fetches missing metadata for a given identifier from various data sources based on a priority list and updates the existing data accordingly.

- **update_database_with_existing_data()**:
  Updates the database with the collected data for a given identifier.

- **write_data_to_output_file()**:
  Writes the collected metadata for a given identifier to the configured output file.

- **choose_output_file()**:
  Prompts the user to select a file path for saving the output data in TSV format.

- **open_output_file()**:
  Opens the output file with the default application, cross-platform.

- **set_priority()**:
  Opens a new window to set the search priority.

- **update_priority_lists()**:
  Updates the internal priority list for searches.

- **on_priority_window_close()**:
  Callback to handle the priority window's closure.

- **save_source_lists()**:
  Saves the selected and unused sources to a JSON file.

- **load_source_lists()**:
  Loads the selected and unused sources from a JSON file.

- **open_log()**:
  Opens a new window to view the log.

- **update_log_content()**:
  Updates the content of the log window with the latest log entries.

- **on_log_window_close()**:
  Callback to handle the log window's closure.

- **clear_log()**:
  Clears the content of the log file and the log window.

This layout should make it easier to navigate and understand the structure of your repository.