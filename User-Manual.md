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
Here are detailed instructions on how to navigate and use the Library Metadata Harvester GUI to search for your metadata and print it to a TSV output file.

### **Step 0: Main Interface**
Upon opening the application, you will encounter the main interface as depicted below:

![Main Interface](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/main-interface.png?raw=true)

---

### **Step 1: Select Input File Type**
Choose between **ISBN** or **OCN** depending on the content of your input file.

![Select Input File Type](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/input-file-type.png?raw=true)

---

### **Step 2: Select Input File Location**
Ensure the input file type matches the selection made in Step 1. The file should contain one identifier per line without extra characters.

![Select Input File Location](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/browse-input-file.png?raw=true)

---

### **Step 3: Select Outputs for TSV File**
Choose desired output options for the TSV file. The input file type is chosen by default; you must select at least one other output option.

![Output Options](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/output-options.png?raw=true)

---

### **Step 4: Select Output File Location**
Specify the output file name and location by clicking **`Choose Output File`** button. Create or choose an output file, and save your choice.

---

### **Step 5: Set Search Priority List**
Customize the order of search targets, if needed, but selecting **`Set Searching Priority`** button. If you choose to skip this step, the program will still search in the default order.

---

### **Step 5a: Move Targets to Desired Position**
Within this step, you can move targets to your desired position by using the buttons provided. The left window displays 'Selected Sources', and the right window displays 'Unused Sources'.

![Priority List Interface](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/priority-list-popup.png?raw=true)

---

### **Step 6: Begin Search**
Initiate the search process by clicking **`Start Search`**. The search process will monitor progress and elapsed time. 

![Searching Interface](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/searching-interface.png?raw=true)

Click **`Stop Search`** to halt the search. Your progress up until then is saved and already in the database/on the output file.

![Stop Search Popup](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/stop-search-popup.png?raw=true)
---

### **Step 7: Search Completed**
Upon completion of the search, you will receive a pop-up notification. All data found will be printed to your output file and saved in the database.

![Search Completed](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/search-completed.png?raw=true)

---

After the search is complete, you can check the log by clicking **`Open Log`** and see your output file by clicking **`Open Output File`**.

If you would like to clear the log, select **`Clear Log`**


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

### Logging
- The Library Metadata Harvester logs important events and errors that occur during the search process.
- You can open the log with the `Open Log` button, and it will show you the log data from your past searches.
- You can leave it open to see live log updates as the search is running.
- If you would like to permanently clear the log, click the **`Clear Log`** button.


### Prioritize Search Targets
- Users have the option to prioritize search targets, specifying which targets, and the order in which they are searched for metadata.
- You may add or remove targets from your list.
- The list you choose will stay as the default until you change it again. 

### Program Flow
- The collected data is written to the database and your TSV file in real time.
- If you choose to stop to search, or if there is an unforseen problem, such as a power outage, your data up to that point is already saved.

