# Primo Studio Reviewer Guide

The [Primo Studio GitHub Repository](https://github.com/primousers/primostudio) is monitored by volunteers who are members of the [Ex Libris User Group of North America](https://el-una.org/) and the [International Group of Ex Libris Users](https://igelu.org/). 

The volunteers monitor the repository for add-ons sumbitted by Developers to the [submit_here branch](https://github.com/primousers/primostudio/tree/submit_here)

When a pull request is submitted, it will be assigned to a reviwer. Below are the steps reviewers follow:

## Viewing the “submit_here” branch in GitHub
1. Sign into GitHub and go to [primousers/primostudio](https://github.com/primousers/primostudio) 

2. Contributors submits pull request to the submit_here branch. Navigate to the Submit_here branch to view the pull request to view the request.
![Navigated to the Primo Studio Repository Submit_here branch to view pull requests](https://drive.google.com/uc?id=1EWrF9yJEl8lJVlPgX6ov7ul0yFmW0quE "PrimoStudio Repository Branches")
*Sometimes Developers submit their pull request to the master branch, if this is the case, we will need to ask them to resubmit to the submit_here branch.

## Viewing in-development add-ons in Primo Studio (submit_here branch) 
1. Go to [Primo Studio](http://primo-studio.exlibrisgroup.com/)

2. Open up Primo Studio and use the version you prefer, either your own, or the central package. If using your own, add your Primo UI base url and view ID
![Primo-studio](https://drive.google.com/uc?id=15EQof5B55czzq4o1cXU8owtdD-NvKbiv "Primo Studio")

3. Add **&branch=submit_here** to the URL

4. Click on "Add ons" and try to install the add on.
![Primo-studio Add-ons](https://drive.google.com/uc?id=1rizEXcLU35BFiJLgw4yWwyGKCzpFodgZ "Primo Studio Add-ons")
*If it requires an API key, you can ask the contributor to provide one. 
*If it requires a Primo Public Key, you can sign into the Developer’s network and get this from you list of API keys (you may have to create this if it doesn’t already exist)

5. If the add on works as expected, it can be pushed form the "submit_here" branch to the "dev" branch (see the instructions below). If there are any issues or concerns with the add on, ask another volunteer to test it. If it does not seem to install or work as expected, contact the developer who submitted the pull request through GitHub.

## Pushing from “submit_here” branch to “dev” Branch##
1. Once an add on has been tested, the Primo Studio GitHub pull request in the “submit_here” branch. 
![Primo Studio reviewing and approving a pull request](https://drive.google.com/uc?id=1dyrdQ7KDHeRqCg6CtNwFNUCPpj0tc9iV).

2. Add a review with your comments and push to the dev branch.
*At least one review is necessary before pushing to the dev branch.

3. One other volunteer should confirm that it works, and check anything else that the first reviewer wasn’t sure about.

4. Push to the master branch.


