# Getting Started

- Welcome to the User Manual for the Library Metadata Harvester. Below, you'll find step-by-step instructions on how to use this program effectively.

    - [Tips and Recommendations](https://github.com/kevin-henryz/Library-Metadata-Harvester/wiki/User-Manual#tips-and-recommendations): Some information you may find useful when exploring this program.
    - [Step-by-Step Instructions](https://github.com/kevin-henryz/Library-Metadata-Harvester/wiki/User-Manual#step-by-step-usage-instructions): Detailed guidance on using the program.
    - [Interface Feature Descriptions](https://github.com/kevin-henryz/Library-Metadata-Harvester/wiki/User-Manual#gui-feature-descriptions): Explanation of the program's interface features.

---

## Tips and Recommendations

When using the Library Metadata Harvester, consider the following tips and recommendations for optimal performance:

- **Including OCN with Metadata**: While including OCN in your requested metadata output, it may slow down the progress of the harvester.
  
- **Targets Not Returning OCN**: Note that targets Columbia, Cornell, Duke, and Indiana do not currently return OCN.

- **API Targets vs. Webscraping Targets**: API targets typically offer faster search results compared to webscraping targets. Consider this when choosing search options.

---

## Step-by-Step Usage Instructions
- Here you will find the step-by-step instructions on how to navigate and use the Library Metadata Harvester GUI to search for your metadata and print it to a TSV output file.

### **Step 0: Main Interface**
This is the main interface you will see when you open up the application

![screenshot of main interface](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/main-interface.png?raw=true)

---

### **Step 1: Select Input File Type**
Choose between **ISBN** or **OCN** depending on your input file's content.

![screenshot of where to select input file type](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/input-file-type.png?raw=true)

---

### Step 2: Select input file location

Ensure the input file type matches the selection made in Step 1.

![screenshot of where to select input file location](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/browse-input-file.png?raw=true)

- File format: One identifier per line without extra characters. For example:
```
9783540287261
9781786345080
9786610147748
9781402021565
9781009004619
```

---

### **Step 3: Select Outputs for TSV File**

Choose desired output options for the TSV file.

![screenshot of output options](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/output-options.png?raw=true)

- The input file type is chosen by default; you must choose *at least one* other output.

---

### **Step 4: Select Output File Location**

Specify the output file name and location.

![screenshot of choose output button](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/choose-output-file-button.png?raw=true)

- Create or choose an output file, and save your choice

---

### **Step 5: Set Search Priority List**

Customize the order of search targets, if needed. If you choose to skip this step, the program will still search in the default order.

![screenshot of set searching priority button](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/set-searching-priority-button.png?raw=true)

---

### **Step 5a: Move Targets to Desired Position**

You can click on a target to highlight it and move it up or down using the buttons found on the bottom of the window.

![screenshot of the priority list interface](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/priority-list-popup.png?raw=true)

---

### **Step 5b: Confirm Priority List**

When you are satisfied with your prioritized targets, click **confirm** to save the list order.

![screenshot of the confirm button](https://github.com/kevin-henryz/Library-Metadata-Harvester/assets/92609358/0fc41f53-1f44-4914-96bf-d2119275f4e8)

---

### **Step 6: Begin Search**

Initiate the search process.

![screenshot of start search button](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/start-search.png?raw=true)

- The search process will monitor progress and elapsed time.
- Click **Stop Search** to halt the search.

![screenshot of the searching interface](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/searching-interface.png?raw=true)

- If you choose to stop the search, the data retrieved up to that point will be saved to the database and already printed to your output file.

---

### **Step 7: Search Completed**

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

### Program Flow
- The collected data is written to the database and your TSV file in real time.
- If you choose to stop to search, or if there is an unforseen problem, such as a power outage, your data up to that point is already saved.

