## Installation
- Here you will find a more detailed guide for installing the Library Metadata Harvester on your computer, whether it is MacOs, Windows, or Linux

### Setup Instructions

#### Mac

1. **Install Python 3:** 
   - If you haven't already installed Python 3, you can download it from the [official Python website](https://www.python.org/downloads/). Follow the installation instructions provided for the download.

2. **Download the Source Code:**
   - Clone the repository by opening Terminal and running:
     ```bash
     git clone <repository-url>
     ```
   - Alternatively, you can download the source files as a ZIP archive from the repository's webpage by clicking the green `<> Code` button on the right-hand side and selecting `Download ZIP`.

3. **Navigate to the Root Directory:**
   - Open Terminal and use the `cd` command to navigate to the root directory of the project.
   - For example, if it is located on your `Desktop`, in the terminal you would enter:
     ```bash
     cd ~/Desktop/<project-folder-name>
     ```
     replacing `<project-folder-name>` with the name of the project folder.

4. **Install Python Dependencies:**
   - Run the following command to install the necessary Python dependencies:
     ```bash
     pip3 install -r requirements.txt
     ```

5. **Build the Application:**
   - Run the build script to build the application into an executable:
     ```bash
     python3 build.py
     ```
   - The executable will be located in the `dist` directory after the script completes.

6. **Open the Application:**
   - Navigate to the `dist` directory in the terminal, and execute the `app` executable to open your application.
     ```bash
     cd dist
     ./app
     ```
   - Alternativley:
      - Double click on the `app` in the `dist` folder, and your application will open.

---

#### Windows

1. **Install Python 3:**
   - If you haven't already installed Python 3, you can download it from the [official Python website](https://www.python.org/downloads/). Follow the installation instructions provided for the download.

2. **Download the Source Code:**
   - Clone the repository by opening Command Prompt (cmd) and running:
     ```bash
     git clone <repository-url>
     ```
   - Alternatively, you can download the source files as a ZIP archive from the repository's webpage by clicking the green `<> Code` button on the right-hand side and selecting `Download ZIP`.

3. **Navigate to the Root Directory:**
   - Open Command Prompt (cmd) and use the `cd` command to navigate to the root directory of the project.
   - For example, if it is located on your `Desktop`, in the command prompt you would enter:
     ```bash
     cd C:\Users\YourUsername\Desktop\<project-folder-name>
     ```
     replacing `<project-folder-name>` with the name of the project folder.

4. **Install Python Dependencies:**
   - Run the following command to install the necessary Python dependencies:
     ```bash
     pip install -r requirements.txt
     ```

5. **Build the Application:**
   - Run the build script to build the application into an executable:
     ```bash
     python build.py
     ```
   - The executable will be located in the `dist` directory after the script completes.

6. **Open the Application:**
   - Navigate to the `dist` folder in File Explorer, and double click on the `app` executable to open your application.

---

#### Linux

1. **Install Python 3:**
   - If Python 3 is not already installed on your Linux distribution, you can install it using your package manager. For example, on Ubuntu or Debian-based systems, you can use:
     ```bash
     sudo apt update
     sudo apt install python3
     ```

2. **Download the Source Code:**
   - Clone the repository by opening a terminal and running:
     ```bash
     git clone <repository-url>
     ```
   - Alternatively, you can download the source files as a ZIP archive from the repository's webpage by clicking the green `<> Code` button on the right-hand side and selecting `Download ZIP`.

3. **Navigate to the Root Directory:**
   - Open a terminal and use the `cd` command to navigate to the root directory of the project.
   - For example, if it is located on your `Desktop`, in the terminal you would enter:
     ```bash
     cd ~/Desktop/<project-folder-name>
     ```
     replacing `<project-folder-name>` with the name of the project folder.

4. **Install Python Dependencies:**
   - Run the following command to install the necessary Python dependencies using pip:
     ```bash
     pip3 install -r requirements.txt
     ```

5. **Build the Application:**
   - Run the build script to build the application into an executable:
     ```bash
     python3 build.py
     ```
   - The executable will be located in the `dist` directory after the script completes.

6. **Open the Application:**
   - Navigate to the `dist` directory in the terminal, and execute the `app` executable to open your application.
     ```bash
     cd dist
     ./app
     ```

These steps should guide you through the installation process on Mac, Windows, and Linux systems. If you encounter any issues, feel free to reach out for assistance.