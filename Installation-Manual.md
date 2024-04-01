## Installation
- If you prefer to download the application from source code instead of using the executables provided, you can follow these instructions.
- Here you will find a more detailed guide for installing the Library Metadata Harvester on your computer, whether it is MacOs, Windows, or Linux.

### Setup Instructions

#### Mac

1. **Install Google Chrome:** 
   - If Google Chrome browser is not already installed, download it from the [official Google Chrome website](https://www.google.com/chrome/index.html). Follow the provided installation instructions.

2. **Install Python 3:** 
   - If Python 3 is not already installed, download it from the [official Python website](https://www.python.org/downloads/). Follow the installation instructions provided.

3. **Download the Source Code:**
   - Clone the repository by opening Terminal and running:
     ```bash
     git clone <repository-url>
     ```
   - Alternatively, download the source files as a ZIP archive from the repository's webpage by clicking the green `<> Code` button on the right-hand side and selecting `Download ZIP`.

4. **Navigate to the Root Directory:**
   - Open Terminal and use the `cd` command to navigate to the root directory of the project.
   - For example, if it is located on your `Desktop`, in the terminal you would enter:
     ```bash
     cd ~/Desktop/<project-folder-name>
     ```
     replacing `<project-folder-name>` with the name of the project folder.

5. **Install Python Dependencies:**
   - Run the following command to install the necessary Python dependencies:
     ```bash
     pip3 install -r requirements.txt
     ```

6. **Build the Application:**
   - Run the build script to build the application into an executable:
     ```bash
     python3 build.py
     ```
   - The executable will be located in the `dist` directory after the script completes.

7. **Open the Application:**
   - Navigate to the `dist` directory in the terminal, and execute the `app` executable to open your application.
     ```bash
     cd dist
     ./app
     ```

---

#### Windows

1. **Install Google Chrome:** 
   - If Google Chrome browser is not already installed, download it from the [official Google Chrome website](https://www.google.com/chrome/index.html). Follow the provided installation instructions.

2. **Install Python 3:**
   - If Python 3 is not already installed, download it from the [official Python website](https://www.python.org/downloads/). Follow the installation instructions provided.

3. **Download the Source Code:**
   - Clone the repository by opening Command Prompt (cmd) and running:
     ```bash
     git clone <repository-url>
     ```
   - Alternatively, download the source files as a ZIP archive from the repository's webpage by clicking the green `<> Code` button on the right-hand side and selecting `Download ZIP`.

4. **Navigate to the Root Directory:**
   - Open Command Prompt (cmd) and use the `cd` command to navigate to the root directory of the project.
   - For example, if it is located on your `Desktop`, in the command prompt you would enter:
     ```bash
     cd C:\Users\YourUsername\Desktop\<project-folder-name>
     ```
     replacing `<project-folder-name>` with the name of the project folder.

5. **Install Python Dependencies:**
   - Run the following command to install the necessary Python dependencies:
     ```bash
     pip install -r requirements.txt
     ```

6. **Build the Application:**
   - Run the build script to build the application into an executable:
     ```bash
     python build.py
     ```
   - The executable will be located in the `dist` directory after the script completes.

7. **Open the Application:**
   - Navigate to the `dist` folder in File Explorer, and double click on the `app` executable to open your application.

---

#### Linux

1. **Install Google Chrome:** 
   - If Google Chrome browser is not already installed, download it from the [official Google Chrome website](https://www.google.com/chrome/index.html). Follow the provided installation instructions.

2. **Install Python 3:**
   - If Python 3 is not already installed on your Linux distribution, you can install it using your package manager. For example, on Ubuntu or Debian-based systems, you can use:
     ```bash
     sudo apt update
     sudo apt install python3
     ```

3. **Download the Source Code:**
   - Clone the repository by opening a terminal and running:
     ```bash
     git clone <repository-url>
     ```
   - Alternatively, download the source files as a ZIP archive from the repository's webpage by clicking the green `<> Code` button on the right-hand side and selecting `Download ZIP`.

4. **Navigate to the Root Directory:**
   - Open a terminal and use the `cd` command to navigate to the root directory of the project.
   - For example, if it is located on your `Desktop`, in the terminal you would enter:
     ```bash
     cd ~/Desktop/<project-folder-name>
     ```
     replacing `<project-folder-name>` with the name of the project folder.

5. **Install Python Dependencies:**
   - Run the following command to install the necessary Python dependencies using pip:
     ```bash
     pip3 install -r requirements.txt
     ```

6. **Build the Application:**
   - Run the build script to build the application into an executable:
     ```bash
     python3 build.py
     ```
   - The executable will be located in the `dist` directory after the script completes.

7. **Open the Application:**
   - Navigate to the `dist` directory in the terminal, and execute the `app` executable to open your application.
     ```bash
     cd dist
     ./app
     ```

