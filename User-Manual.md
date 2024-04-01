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
Specify the output file name and location. Create or choose an output file, and save your choice.

---

### **Step 5: Set Search Priority List**
Customize the order of search targets, if needed. If you choose to skip this step, the program will still search in the default order.

---

### **Step 6: Begin Search**
Initiate the search process. The search process will monitor progress and elapsed time. Click **Stop Search** to halt the search.

![Start Search Button](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/start-search.png?raw=true)

---

### **Step 7: Search Completed**
Upon completion of the search, you will receive a pop-up notification. All data found will be printed to your output file and saved in the database.

![Search Completed](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/search-completed.png?raw=true)

---

### **Step 5a: Move Targets to Desired Position**
Within this step, you can move targets to your desired position by using the buttons provided. The left window displays 'Used Sources', and the right window displays 'Unused Sources'.

![Priority List Interface](https://github.com/kevin-henryz/Library-Metadata-Harvester/blob/docs/wiki-images/docs/images/priority-list-popup.png?raw=true)

---

### **Step 5b: Confirm Priority List**
Once you're satisfied with your prioritized targets, click `Confirm` to save the list order.

---

### **Step 6: Begin Search**
Repeat Step 6 to start the search process.

---

These instructions should guide you through using the Library Metadata Harvester GUI effectively. If you encounter any issues, please refer to the respective steps or seek further assistance.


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

