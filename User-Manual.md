# User Manual
- Here you will find [Step-by-Step Instructions](https://github.com/kevin-henryz/Library-Metadata-Harvester/wiki/User-Manual#step-by-step-usage-instructions) on how to use this program, as well as the [Interface Feature Descriptions](https://github.com/kevin-henryz/Library-Metadata-Harvester/wiki/User-Manual#gui-feature-descriptions) to explain a little more about the features you see in this program.

## Step-by-Step Usage Instructions
- Here you will find the step-by-step instructions on how to navigate and use the Library Metadata Harvester GUI to search for your metadata and print it to a TSV output file.

This is the main interface you will see when you open up the application

![screenshot of main interface](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/main-interface.png?raw=true)

---

### Step 1: Select input file type

Choose either **ISBN** or **OCN**, depending on what your input file will contain.

![screenshot of where to select input file type](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/input-file-type.png?raw=true)

---

### Step 2: Select input file location

The input type your file contains should match your selected input type from *Step 1*.

![screenshot of where to select input file location](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/browse-input-file.png?raw=true)

The format of the file should be one input identifier per line, without any whitespaces or extra characters. For example:
```
9783540287261
9781786345080
9786610147748
9781402021565
9781009004619
```

---

### Step 3: Select outputs to be displayed on your TSV file

The input file type is chosen by default; you must choose *at least one* other output.

![screenshot of output options](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/output-options.png?raw=true)

---

### Step 4: Select output file location

You may create both your desired output file name and location in this step.

![screenshot of choose output button](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/choose-output-file-button.png?raw=true)

---

### Step 4a: Choose or create output file

Save your choice and you will be returned to the main interface.

![screenshot of choosing your output location](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/select-output-location.png?raw=true)

---

### Step 5: Set your search priority list

If you would like to specify an order, choose this option. If you choose to skip this step, the program will still search in the default order.

![screenshot of set searching priority button](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/set-searching-priority-button.png?raw=true)

---

### Step 5a: Select desired target to move up or down the priority list

You can click on a target to highlight it and move it up or down using the buttons found on the bottom of the window.

![screenshot of the priority list interface](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/priority-list-popup.png?raw=true)

---

### Step 5b: Confirm your priority list

When you are satisfied with your prioritized targets, click **confirm** to save the list order.

![screenshot of the confirm button](https://github.com/kevin-henryz/Library-Metadata-Harvester/assets/92609358/0fc41f53-1f44-4914-96bf-d2119275f4e8)

---

### Step 6: Begin search

You can now begin your search by clicking.

![screenshot of start search button](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/start-search.png?raw=true)

Once the search has begun, you will be able to see the progress and elapsed time.

![screenshot of the searching interface](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/searching-interface.png?raw=true)

If you would like to stop the search, click the **Stop Search** button. The data retrieved up to that point will be saved to the database and already printed to your output file.

---

### Step 7: Search completed

![screenshot of search completed popup notification](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/search-completed.png?raw=true)

Upon completion of the search, you will receive a pop-up notification. All data found will be printed to your output file and saved in the database.

## GUI Feature Descriptions

### Input File Types
- The Library Metadata Harvester supports two input file types: ISBN and OCN. 
- Choose the appropriate input file type based on the identifiers you have available.

### Choice of Output Data
- You may choose which data you would like displayed on your output file. 
- The four fields are ISBN, OCN, LCCN, and LCCN-Source. 
- Your input data type will automatically selected, and then you must choose 1 to 3 additional choices.

### TSV Output File
- The application generates a TSV (Tab-Separated Values) output file containing the metadata retrieved from the search.
- Each metadata entry is separated by tabs for easy viewing and manipulation in spreadsheet software.

### Logging
- The Library Metadata Harvester logs important events and errors that occur during the search process.
- You can open the log with the `Open Log` button, and it will show you the log data from you past search.
- Log files provide valuable information for troubleshooting and debugging.

### Prioritize Search Targets
- Users have the option to prioritize search targets, specifying the order in which the application searches for metadata.
- This feature allows users to customize the search process based on their preferences or specific requirements.

