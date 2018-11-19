Creating a manual using R on the Mac now requires texinfo

## Install texinfo on Mac OSX

App name: texinfo

App description: Official documentation format of the GNU project
App website: http://www.gnu.org/software/texinfo/
## Install the App
Press Command+Space and type Terminal and press enter/return key.

Run in Terminal app:

      ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" < /dev/null 2> /dev/null


and press enter/return key. 
If the screen prompts you to enter a password, please enter your Mac's user password to continue. When you type the password, it won't be displayed on screen, but the system would accept it. So just type your password and press ENTER/RETURN key. Then wait for the command to finish.
Run:

    brew install texinfo

To actually create the manual the following command needs to be typed into the ****terminal**** not the ****console****. Make sure the directory PrepareDataForETL is in the working directory.

    R CMD Rd2pdf PrepareDataForETL

This will make the manual in the directory above the package.