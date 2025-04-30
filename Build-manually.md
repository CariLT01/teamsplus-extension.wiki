### How to install and build manually
***

1. Install **NodeJS** on your computer.
2. Install **Git** on your computer.
It is recommended to restart your computer after installation to avoid certain problems with command not found.
3. In file explorer, right click on the directory you want to clone to and click *Open Git Bash Here* (in Windows 11, it might be in *Show more options*).
4. Run `git clone https://github.com/CariLT01/teamsplus-extension.git`. This should clone (download) the project into the selected directory.
5. Open the project using an IDE (Visual Studio Code, for example).
6. Open a new command prompt session, and type `npm i` to install all the required packages.
7. Run `npx webpack` to recompile scripts.
8. Run `npm run build` to build the extension.