# CS4320 Sprint 2 Design Document:
# Logan Jakuboski
# Tim Kwon
# Eric Mitchell
# Drew Smith

## Feature Backlog
### Architecture Diagram
![Architecture](https://i.imgur.com/xyLTmaP.png)
## General Design
### Functional Requirements
1. Create Introduction For Newcomers
    * Augur shall display the option to create a introduction for the open source project augur page for newcomers and contributors
    * Augur shall create a new intro page when requested by community manager and one has not already been created
    * Community manager shall input a description of the open source software to describe the functionality and direction of the project for newcomers
    * Community manager shall input the current goals of the open source project for contributors to strive for
    * The introduction page shall include augur metrics where needed and necessary from the databases
    * ~~Ability to create introduction page on Augur should be reserved for community managers~~
2. Newcomer Visits the Introduction Page
    * When newcomer or other user clicks on the introduction page, augur shall display the full intro for the user including: The description, The goals, ~~Progress~~, Languages, and certain Metrics
3. Community Managers Update Introduction and Goals
    * When community managers click on the button to edit/modify the introduction page, augur will bring them to a window where they may change certain aspects of the introduction
    * When community managers opt to delete the introduction and click the delete introduction button, augur shall get rid of the introduction page
    * ~~The ability to edit/modify/delete the introduction page will only be accessible to community managers~~
    * The Augur display metrics shall update according to the community managers request when editing/modifying the introduction
### Changes 