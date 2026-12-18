# CDISC Open Rules \- Rule Authoring Process using Git & VSCode

# First-time Local Setup Steps

***IMPORTANT NOTE***  
*You may need your IT support team to install some of the following software for you. In particular, the setup script requires python3.12 to run properly. If you don't have it installed, the script will attempt to install it for you, but this is likely to be blocked by your company settings. If so, you will need to contact IT.*

**Follow steps 1 \- 11 carefully.**

1. Create a free GitHub account: [https\://github.com/signup](https://github.com/signup)  
2. Install Git, following the instructions here: [https\://git-scm.com/install](https://git-scm.com/install)  
   * Keep all the default settings throughout the installer  
   * You DO NOT need to actually run Git as a program, so close any pop-ups that appear after the installation  
3. Install VSCode (*not* VSCodeUser), following the instructions here: [https\://code.visualstudio.com/download](https://code.visualstudio.com/download)  
   ![][image1]  
4. Open VSCode and a terminal within it:  
   * Top Menu → Terminal → New Terminal (check the three dots in the top menu if you don't see 'Terminal')

   ![][image2]

   ![][image3]

   

5. Create a new empty directory on your machine for storing the repository and subsequent rule authoring and editing. Navigate to it in the terminal using cd commands. Avoid OneDrive if possible.  
   * There is sometimes an AI 'helper' box popup in the terminal \- make sure you are typing commands into the command line itself, not the box  
   * If any of the folder names you are navigating through have spaces (eg 'My Folder'), you will need to wrap the path in quotes,  
     eg: cd "C:\\Users\\rich\\Documents\\Core Contributor Folder"

   ![][image4]

   

   ![][image5]

   

6. Clone this repo into that directory by running the following command **(DO NOT RUN MORE THAN ONCE):**  
   git clone \--recurse-submodules https\://github.com/verisianHQ/core-contributor.git  
   ![][image6]  
     
   ***IMPORTANT NOTE***  
   *Unless something goes badly wrong and you need to fully delete the entire directory, you should never need to run this command again.*  
     
7. In VSCode, select "Open Folder" and select the repository folder you just cloned \- it should be called core-contributor  
   ![][image7]  
     
8. This should re-open a new terminal in the repository folder. If this doesn't happen, open a new terminal in VSCode and navigate to the repository folder again.  
   ![][image8]  
   ![][image9]  
     
9. You will need to set up the python environment, which will take a little bit of time.  
   * Assuming you are in the core-contributor folder in the VSCode terminal, run one of the following depending on your operating system (ignore messages and warnings):  
     * WINDOWS: .\\setup\\windows\_setup.bat  
     * MAC: ./setup/bash\_setup.sh

   ![][image10]

   * Windows might prompt you asking if you want to install python \- the answer is yes\!  
     

   ***IMPORTANT NOTE***  
     *If you start the setup script and stop it midway through, you may get some strange errors when you try to run rules in the future. If you have any doubts, rerun the setup script, and make sure it completes.*  
     
10. Set up the rule authoring auto-completion and real-time schema validation:  
    * Go to the Extensions tab in the VSCode left sidebar  
      ![][image11]  
    * Search yaml and install the Red Hat YAML extension (it should be the top one)  
      ![][image12]  
    * Once it's installed, search 'yaml schema' using the search bar at the top of the settings:  
      * WINDOWS: File → Preferences → Settings  
      * MAC: Code → Settings → Settings

      ![][image13]

      ![][image14]

    * Click the Edit in settings.json option under Yaml: Schemas  
      ![][image15]  
    * Paste the following into "yaml.schemas": "https\://rule-editor.cdisc.org/api/schema": "/\*.yml"  
      ![][image16]  
    * Save the settings.json  
      ![][image17]  
    * There you go\! You should now see schema validation in yaml files. If you don't see this behaviour after a few seconds, try restarting VSCode  
      ![][image18]  
        
11. Install the XLSX Editor plugin:  
    * In the VS Code file explorer, locate the .vsix file in the root directory of this repository  
    * Right-click the file and select "Install Extension VSIX"

    ![][image19]

***You are now ready with the setup steps and can start with the rule authoring\!***

# Rule Authoring and Test Data Creation Process

Contributors only need to be concerned with rules in yaml and test data in excel, along with formatting for the rule-triggering data. Please follow below process:

***IMPORTANT NOTE***  
*In the following section, the exact process to follow with relevant Git commands to be executed in the terminal are described. If in doubt, you can always fall back to this process. However, VSCode integrates with Git very effectively, and so there are intuitive point-and-click alternatives to all of the following commands with only simple configuration required.*  
*You'll need to run the following commands to get it working:*  
*git config \--global user.email "\<your-github-email\>"*  
*git config \--global user.name "\<your-github-username\>"*

*Don't forget that whenever you type a command, that you are in the core-contributor folder that you created during the set-up steps.git*

![][image9]

## **Command Line Process**

**Create a Local Branch.**

1. Make sure you are on the main branch and that both the main branch and the engine submodule are up to date. To do this, run the following three commands:  
   git checkout main  
   git pull origin main  
   git submodule update \--remote  
   ![][image20]  
     
   ![][image21]  
   ![][image22]  
   ![][image23]  
2. Create a new branch to work on your changes, named as such: \<your-name\>/\<rule-id\>/\<change\> (eg richard/CORE-000001/edit):  
   git branch \<your-branch-name\>  
   Edit an existing rule with CORE-ID  
   ![][image24]  
   Create a new rule with Rule ID  
   ![][image25]  
   Note that only branch names according to following regex are allowed: ^\[a-zA-Z\]+/(CORE-\[0-9\]{6}\|CG\[0-9\]{4})/(edit\|create\|delete)\$

***IMPORTANT NOTE***

*Whenever you create a local branch to work on a rule, ensure that you are on the main branch. If you create a new local branch, when you are already on a local branch, the new branch will branch off the local branch and not from main. If you would then want to merge changes from your new local branch, it will merge with the first local branch and not with the main branch. Therefore, ensure to be on the main branch first prior to creating a local branch (git checkout main). Once the local branch exists, you can checkout to it from any branch.*

3. Switch to your new branch:  
   git checkout \<your-branch-name\>  
   ![][image26]  
   ![][image27]

**Set-up Rule Folder.**

***IMPORTANT NOTE***  
*Step 4 is only applicable in case you want to create a rule for which the folder does not exist yet in the GitHub repository. It is therefore important to first check if a folder is already present. If no folder is present, you can automatically generate the required folder structure for a new rule including a blank YAML template and template Excel files (negative and positive) for the test data.*

4. Initialize your new rule folder structure:  
   In the base directory of the project, in the local branch you create for your rule, activate the virtual environment by running  
   * WINDOWS: venv\\Scripts\\activate  
   * MAC: source venv/bin.activate

   ![][image28]

Then run the following command in your terminal:  
	python \-m new-rule

It will prompt you a few times

* If the new-rule folder already exists, it will check you definitely want to make a new one. (NOTE: If the empty folder is a leftover from a previous branch, which is likely, you SHOULD run the script and overwrite the folder to make a new one, as this will set-up the template properly for you).  
  * You will also be prompted to enter the number of positive and negative test cases you want to create. Don't worry if you realise you need more later. You can easily add more manually.

  ![][image29]

  This will create a rules/NEW-RULE folder with all necessary subdirectories and template files. You can start working on the rule.

  ![][image30]

  The NEW-RULE folder should NOT be renamed. It will receive its final name after the PR has been approved.

  If you work on more than 1 NEW RULE at the same time, you should create new branches and can distinguish based on branch name.

  ![][image31]

**Edit YAML code and test data.**

5. Edit a rule as desired  
   * Ensure that you save any changes (File → Save, or Ctrl/Cmd \+ S)

   ![][image32]

   ![][image33]

6. Create test data as desired  
   * Ensure that positive test data are created (= no data issues expected to be flagged for that particular rule).  
     ![][image34]  
     ![][image35]

   ![][image36]

![][image37]

* Ensure that negative test data are created (= data issues expected to be flagged for that particular rule).

![][image38]

![][image39]

* In addition to creating negative test data, predefined discrepancies should be marked in the negative test data. This will ensure that the validation can be automatically tested based on the expected errors you've indicated upfront.  
  * To mark predefined discrepancies in the negative test data, a validation sheet in the negative test data should be completed  
  * Do the error process as normal, highlighting cells that result in an error on the data sheet.  
  * Try to be minimal with this \- highlight ONLY the cells that are wrong and causing the error (and those that you plan on outputting as errors in the rule 'output' section).

![][image40]

* Then go to the validation sheet.  
  * **Error Group:**   
    * Add each error as a new validation group (note that this might not be only a single row \- for example if you highlight two cells that will cause a single error, and be outputted as a single error, then you should create TWO rows in the same validation group (ie both in group '1').  
      * Create groups using sequential numbers for the validation group column.  
    * **Sheet:** Name of the data sheet with the error e.g. cm.xpt  
    * **Error Level:**  
      * Add 'Record' if it is a normal row error  
      * 'Variable' if it is an error related to an entire column,  
      * 'Dataset' if it is an error related to a whole dataset (ie missing ae.xpt sheet or similar).  
    * **Row num:** Provide the row number (using cm.xpt the row count of the excel sheet \- note that any variable names will be row 1 and the first row starts from row 5 due to the metadata rows we always have in the sheets).  
    * **Variable:** Provide the variable name (found in the first row of the column) \- with the row number this fully identifies the error cell.  
    * **Error Value:** Finally, copy the error value from the highlighted cell into the 'Error value'.  
      * If the highlighted cell has no value, leave the error value empty to indicate this (including the square brackets) for missing datasets or variables  
      * If a variable or a dataset are missing, use \[ABSENT\] as error value  
  * Repeat for all the highlighted error cells (remembering to group using the 'Error group' column where appropriate) .  
  * Ensure that you save any changes (File → Save, or Ctrl/Cmd \+ S).

  ![][image41]

  ![][image42]

**Perform Unit Testing.**

7. Run the rule against the test data  
   * When you want to run the rule against test data, make sure you are in the core-contributor folder and run one of the following:  
     * WINDOWS: .\\run\\windows\_run.bat  
     * MAC: ./run/bash\_run.sh  
   * If you haven't run the setup script before, don't worry; it will run automatically when you execute this command  
   * You will be prompted to select the rule you wish to run, as well as the test case(s)

   ![][image43]

   ![][image44]

   ![][image45]

   ![][image46]

**Verify Results**

8. Check your run results in the results folder.  
   * Note that there is a separate results folder for each test case, which contains only the information relevant to that particular case  
   * There will be a results.json file, with the code-produced rule output, and a results.txt file, which will summarise your results in a more human-readable format. Feel free to examine both.  
   * Once you've run the rule, check to make sure there's nothing mentioned in the rule output \- if the highlighting or validation in the validation sheet hasn't been done correctly, you will see notes about 'unvalidated highlights' and 'unhighlighted validations', and you can correct them.  
   * Ideally you see no notes, and the field 'Fully validated' labelled as 'Yes'.

***IMPORTANT NOTE***  
*Note that if the rule or test data is wrong (and you're getting unexpected errors or lacking errors you expect to see), you will almost certainly see some highlight/validation issues. In this case, obviously the priority is to correct the rule and test data before checking the highlights and validation\!*

![][image47]

![][image48]

![][image49]

9. If you are unhappy with the results of your changes, continue to edit and run the rule until you are satisfied

**Request Review via PR.**

10. Create a PR to add your changes to the repository. To do this, run the following commands:  
    git add .  
    git commit \-m "your custom message"  
    git push origin \<your-branch-name\>  
    The first time you commit, you may have to log in to github  
    ![][image50]  
      
11. Go to the online repository and create a pull request (PR) from your newly pushed branch  
    ![][image51]  
12. On the PR page, make sure the information at the top is correct. It should be:  
    base: main ← compare: \<branch-name\>  
    ![][image52]  
13. Name your PR using the format \<rule-id\> \<fix\> and add a brief description of your changes  
    ![][image53]  
14. On the PR, reviewers are added automatically (review from 'Rules Team' and 'Engineers Team' are required). There is no need to assign yourself, you will be notified by default.  
    ![][image54]  
      
    ![][image55]  
    ![][image56]

![][image57]

15. You're done\! Keep an eye on the PR to make sure the automated checks pass, as well as to respond to any comments from reviewers.

**Approval \- Merge PR.**

16. If you need to edit any changes on the PR, you can simply checkout your branch (git checkout \<your-branch-name\>), make your changes, and commit and push them \- the PR will automatically update\!

**Let’s do another rule**

17. If you want to start editing another rule, don't forget to run the below commands on VSCode terminal again:  
    git checkout main  
    git pull origin main

## 

## Full VSCode Console Version Control Guide

Before proceeding with this section, you must run the following commands in VSCode terminal:  
`git config --global user.email "<your-github-email>"`  
`git config --global user.name "<your-github-username>"`

Here is the source control panel, with important elements highlighted:  
![][image58]

You only need to consider the `core-contributor` section \- please ignore `engine` (and don’t make any changes to it)

1) This is the source control side-panel icon \- click this to access the panel, as well as see all your current **uncommitted** changes. You can discard unwanted changes here if desired  
2) This is the branch you are currently on. Click to create a new branch or checkout an already existing one. Make sure you’re not on main when you start making changes\!  
   1) Note that you should always make new branches **from main** \- the easiest way to do this to is switch back to main, synchronise changes (3) and select ‘create new branch’  
3) This is a button to synchronise changes \- basically making your local branch match the online repository branch. You should click this periodically (**especially** for the main branch) to make sure you’re getting any updates to the online repository pulled to your local  
4) This is the refresh button \- if you think anything isn’t showing up when it should be (or is showing up when it shouldn’t\!) click this and recheck

Here’s what the panel looks like after I’ve made some changes:  
![][image59]

Notice the coloured letters next to the files:  
M \= Modified (changes have been made to the file)  
U \= Untracked (file has been created)  
D \= Deleted (file has been deleted)

After verifying your changes, and checking you’re on the correct branch, write a brief comment in the ‘message’ box and click the ‘Commit’ button. Accept the pop-up that mentions ‘staging’ the changes at the same time (for our use case, we don’t need to distinguish between staging and committing), and the button should change to ‘Publish Branch’. Click that to publish your branch on github. Ignore any pop-ups from VSCode asking if you want to make a pull request \- it’s easier to do it via github.

Once you’ve pushed your changes, you need to go to the online repository and find your branch. Github very helpfully creates a pop-up at the top of the page that allows you to create a pull request from your newly pushed branch, but this isn’t available you can easily search for your branch using the button labelled 1 below:  
![][image60]

When you’re ready to make the PR, click on ‘Contribute’ (2) and then click ‘Open Pull Request’. 

You should see a page like the one below:

![][image61]  
Make sure the information at the top (1) is correct. It should be:   
`base: main ← compare: <branch-name>`  
Next, name your PR using the format  
`rule: <rule-id> <fix>`   
and add a brief description of your changes. Double check that the changed files are what you expect to see by scrolling down.

On the PR, add the reviewing teams ‘Engineering’ and ‘Rules’ by clicking the cog in the top right corner of box 2\. You should also add yourself as an assignee.  
Finally, click ‘Create pull request’, and that’s it \- you’re done\! Keep an eye on the PR for any changes that might be requested \- you can easily make changes on your local branch in VSCode, commit and push them, and the PR will automatically update.

## Advanced Usage

Below are some additional functionalities in the test script. To take advantage of this, you will need to run the test script directly, rather than using the run script.

1. In VSCode terminal, in the core-contributor directory, activate the virtual environment by running one of the following: \\  
   * WINDOWS: .\\venv\\Scripts\\activate \\  
   * MAC: source ./venv/bin/activate  
2. You can now run the test script directly with various options:  
   * python test.py \- Interactive mode (prompts you for rule and test case selection)  
   * python test.py \-r \<rule-id\> \- Test all cases for a specific rule  
   * python test.py \-r \<rule-id\> \-tc \<test-case\> \- Test a specific case (eg positive/01)  
   * python test.py \-r \<rule-id\> \-v \- Test with verbose output (prints results to terminal)  
   * python test.py \--all-rules \- Test all rules  
   * python test.py \-h \- See all available options  
3. When you're done, you can deactivate the venv by running deactivate

# Something's Wrong\!

Git is great, but it is easy to overlook something and make a mistake.  
If you're stuck or confused, please reach out to Richard (richard@verisian.com) or Maximo (maximo@verisian.com) for support \- we're always happy to help\!  
However, here are some quick fixes for common issues you might experience:

*I accidentally made my changes on the main branch but haven't committed them yet*

If the branch you want to move your changes to already exists, run:  
git checkout main  
git stash  
git checkout \<existing-branch-name\>  
git stash pop  
If you want to move the changes to a new branch, you can run this useful one-liner:  
git switch \-c \<new-branch-name\>

*I accidentally made my changes on the main branch and committed them*

In this case, you won't be able to move your changes to an already existing branch easily. If you desperately need to do this, reach out to us  
Otherwise, create a new branch from main which includes your changes and then reset main:  
git checkout \-b \<new-branch-name\>  
git checkout main  
git reset \--hard HEAD\~1  
git checkout \<new-branch-name\>  
*IMPORTANT NOTE* \- if you've committed more than once on main, you'll need to replace HEAD\~1 with HEAD\~n where n is the number of commits you've made

*I've made some changes that I want to push to the repo and other changes that I don't want to keep*

In the source control sidebar panel (the icon is three dots connected by lines), you will see all of the changes you've made.  
You can right-click on any of these and select 'Discard Changes'  
This will completely remove your changes, so make sure you don't want them before doing this\!

*I want to work on multiple rules at once\!*

You can\! You can create multiple branches for different rules and they will all be isolated from each other.  
Just make sure to use checkout commands or the console to switch to the relevant branch before you make changes.

*The XLSX editor isn't loading or looks strange*

Ensure you have no other Excel-related extensions enabled. There may be conflicts if multiple VSCode extensions try to handle .xlsx files simultaneously. Try disabling other Excel extensions and restarting VSCode to fix this.  


[image1]: images/supplementary_guide/image1.png

[image2]: images/supplementary_guide/image2.png

[image3]: images/supplementary_guide/image3.png

[image4]: images/supplementary_guide/image4.png

[image5]: images/supplementary_guide/image5.png

[image6]: images/supplementary_guide/image6.png

[image7]: images/supplementary_guide/image7.png

[image8]: images/supplementary_guide/image8.png

[image9]: images/supplementary_guide/image9.png

[image10]: images/supplementary_guide/image10.png

[image11]: images/supplementary_guide/image11.png

[image12]: images/supplementary_guide/image12.png

[image13]: images/supplementary_guide/image13.png

[image14]: images/supplementary_guide/image14.png

[image15]: images/supplementary_guide/image15.png

[image16]: images/supplementary_guide/image16.png

[image17]: images/supplementary_guide/image17.png

[image18]: images/supplementary_guide/image18.png

[image19]: images/supplementary_guide/image19.png

[image20]: images/supplementary_guide/image20.png

[image21]: images/supplementary_guide/image21.png

[image22]: images/supplementary_guide/image22.png

[image23]: images/supplementary_guide/image23.png

[image24]: images/supplementary_guide/image24.png

[image25]: images/supplementary_guide/image25.png

[image26]: images/supplementary_guide/image26.png

[image27]: images/supplementary_guide/image27.png

[image28]: images/supplementary_guide/image28.png

[image29]: images/supplementary_guide/image29.png

[image30]: images/supplementary_guide/image30.png

[image31]: images/supplementary_guide/image31.png

[image32]: images/supplementary_guide/image32.png

[image33]: images/supplementary_guide/image33.png

[image34]: images/supplementary_guide/image34.png

[image35]: images/supplementary_guide/image35.png

[image36]: images/supplementary_guide/image36.png

[image37]: images/supplementary_guide/image37.png

[image38]: images/supplementary_guide/image38.png

[image39]: images/supplementary_guide/image39.png

[image40]: images/supplementary_guide/image40.png

[image41]: images/supplementary_guide/image41.png

[image42]: images/supplementary_guide/image42.png

[image43]: images/supplementary_guide/image43.png

[image44]: images/supplementary_guide/image44.png

[image45]: images/supplementary_guide/image45.png

[image46]: images/supplementary_guide/image46.png

[image47]: images/supplementary_guide/image47.png

[image48]: images/supplementary_guide/image48.png

[image49]: images/supplementary_guide/image49.png

[image50]: images/supplementary_guide/image50.png

[image51]: images/supplementary_guide/image51.png

[image52]: images/supplementary_guide/image52.png

[image53]: images/supplementary_guide/image53.png

[image54]: images/supplementary_guide/image54.png

[image55]: images/supplementary_guide/image55.png

[image56]: images/supplementary_guide/image56.png

[image57]: images/supplementary_guide/image57.png

[image58]: images/supplementary_guide/image58.png

[image59]: images/supplementary_guide/image59.png

[image60]: images/supplementary_guide/image60.png

[image61]: images/supplementary_guide/image61.png