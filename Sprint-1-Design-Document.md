# CS4320 Augur Sprint 1 Design Document:
# Logan Jakuboski
# Drew Smith





## Deployment Environment
http://ec2-52-55-115-113.compute-1.amazonaws.com:3333/

## Functional Requirements
1. Create Introduction For Newcomers
    * Augur shall display the option to create a introduction for the open source project augur page for newcomers and contributors
    * Augur shall create a new intro page when requested by community manager and one has not already been created
    * Community manager shall input a description of the open source software to describe the functionality and direction of the project for newcomers
    * Community manager shall input the current goals of the open source project for contributors to strive for
    * The introduction page shall include augur metrics where needed and necessary from the databases
    * Ability to create introduction page on Augur should be reserved for community managers
2. Newcomer Visits the Introduction Page
    * When newcomer or other user clicks on the introduction page, augur shall display the full intro for the user including: The description, The goals, Progress, Metrics
3. Community Managers Update Introduction and Goals
    * When community managers click on the button to edit/modify the introduction page, augur will bring them to a window where they may change certain aspects of the introduction
    * When community managers opt to delete the introduction and click the delete introduction button, augur shall get rid of the introduction page
    * The ability to edit/modify/delete the introduction page will only be accessible to community managers
    * The Augur display metrics shall update according to the community managers request when editing/modifying the introduction








## Database Design
### ERD
![ERD](https://i.imgur.com/hr9qeNf.png)
### DDL

```SQL
CREATE TABLE `issue_labels` (
`label_id` int(11) NOT NULL,
`issue_id` int(11) NOT NULL,
PRIMARY KEY (`issue_id`, `label_id`) ,
INDEX `issue_labels_ibfk_1` (`label_id` ASC) USING BTREE
)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COLLATE = utf8_general_ci
ROW_FORMAT = Fixed;
CREATE TABLE `issues` (
`id` int(11) NOT NULL AUTO_INCREMENT,
`repo_id` int(11) NULL DEFAULT NULL,
`reporter_id` int(11) NULL DEFAULT NULL,
`assignee_id` int(11) NULL DEFAULT NULL,
`pull_request` tinyint(1) NOT NULL,
`pull_request_id` int(11) NULL DEFAULT NULL,
`created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
`issue_id` int(11) NOT NULL,
PRIMARY KEY (`id`) ,
INDEX `issues_ibfk_1` (`repo_id` ASC) USING BTREE,
INDEX `issues_ibfk_2` (`reporter_id` ASC) USING BTREE,
INDEX `issues_ibfk_3` (`assignee_id` ASC) USING BTREE,
INDEX `issues_ibfk_4` (`pull_request_id` ASC) USING BTREE
)
ENGINE = MyISAM
AUTO_INCREMENT = 87987040
DEFAULT CHARACTER SET = utf8
COLLATE = utf8_general_ci
ROW_FORMAT = Fixed;
CREATE TABLE `organization_members` (
`org_id` int(11) NOT NULL,
`user_id` int(11) NOT NULL,
`created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
PRIMARY KEY (`org_id`, `user_id`) ,
INDEX `organization_members_ibfk_2` (`user_id` ASC) USING BTREE
)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COLLATE = utf8_general_ci
ROW_FORMAT = Fixed;
CREATE TABLE `project_languages` (
`project_id` int(11) NOT NULL,
`language` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL,
`bytes` int(11) NULL DEFAULT NULL,
`created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
INDEX `project_id` (`project_id` ASC) USING BTREE
)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COLLATE = utf8_general_ci
ROW_FORMAT = Dynamic;
CREATE TABLE `project_topics` (
`project_id` int(11) NOT NULL,
`topic_name` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL DEFAULT '',
`created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
`deleted` tinyint(1) NOT NULL DEFAULT 0,
PRIMARY KEY (`project_id`, `topic_name`)
)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COLLATE = utf8_general_ci
ROW_FORMAT = Dynamic;
CREATE TABLE `projects` (
`id` int(11) NOT NULL AUTO_INCREMENT,
`url` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL,
`owner_id` int(11) NULL DEFAULT NULL,
`name` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL,
`description` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL,
`language` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL,
`created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
`forked_from` int(11) NULL DEFAULT NULL,
`deleted` tinyint(1) NOT NULL DEFAULT 0,
`updated_at` timestamp NOT NULL DEFAULT '1970-01-01 01:00:01',
PRIMARY KEY (`id`) ,
INDEX `projects_ibfk_1` (`owner_id` ASC) USING BTREE,
INDEX `projects_ibfk_2` (`forked_from` ASC) USING BTREE,
INDEX `name` (`name` ASC) USING BTREE
)
ENGINE = MyISAM
AUTO_INCREMENT = 114811906
DEFAULT CHARACTER SET = utf8
COLLATE = utf8_general_ci
ROW_FORMAT = Dynamic;
CREATE TABLE `repo_labels` (
`id` int(11) NOT NULL AUTO_INCREMENT,
`repo_id` int(11) NULL DEFAULT NULL,
`name` varchar(24) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL,
PRIMARY KEY (`id`) ,
INDEX `repo_labels_ibfk_1` (`repo_id` ASC) USING BTREE
)
ENGINE = MyISAM
AUTO_INCREMENT = 299720027
DEFAULT CHARACTER SET = utf8
COLLATE = utf8_general_ci
ROW_FORMAT = Dynamic;
CREATE TABLE `repo_milestones` (
`id` int(11) NOT NULL AUTO_INCREMENT,
`repo_id` int(11) NULL DEFAULT NULL,
`name` varchar(24) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL,
PRIMARY KEY (`id`) ,
INDEX `repo_milestones_ibfk_1` (`repo_id` ASC) USING BTREE
)
ENGINE = MyISAM
AUTO_INCREMENT = 1
DEFAULT CHARACTER SET = utf8
COLLATE = utf8_general_ci
ROW_FORMAT = Dynamic;
CREATE TABLE `users` (
`id` int(11) NOT NULL AUTO_INCREMENT,
`login` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL,
`company` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL,
`created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
`type` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL DEFAULT 'USR',
`fake` tinyint(1) NOT NULL DEFAULT 0,
`deleted` tinyint(1) NOT NULL DEFAULT 0,
`long` decimal(11,8) NULL DEFAULT NULL,
`lat` decimal(10,8) NULL DEFAULT NULL,
`country_code` char(3) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL,
`state` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL,
`city` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL,
`location` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL,
PRIMARY KEY (`id`) ,
UNIQUE INDEX `login` (`login` ASC) USING BTREE
)
ENGINE = MyISAM
AUTO_INCREMENT = 47149986
DEFAULT CHARACTER SET = utf8
COLLATE = utf8_general_ci
ROW_FORMAT = Dynamic;
CREATE TABLE `watchers` (
`repo_id` int(11) NOT NULL,
`user_id` int(11) NOT NULL,
`created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
PRIMARY KEY (`repo_id`, `user_id`) ,
INDEX `watchers_ibfk_2` (`user_id` ASC) USING BTREE
)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COLLATE = utf8_general_ci
ROW_FORMAT = Fixed;

ALTER TABLE `issue_labels` ADD CONSTRAINT `fk_issue_labels_issues_1` FOREIGN KEY (`issue_id`) REFERENCES `issues` (`id`);
ALTER TABLE `issues` ADD CONSTRAINT `fk_issues_projects_1` FOREIGN KEY (`repo_id`) REFERENCES `projects` (`id`);
ALTER TABLE `watchers` ADD CONSTRAINT `fk_watchers_projects_1` FOREIGN KEY (`repo_id`) REFERENCES `projects` (`id`);
ALTER TABLE `organization_members` ADD CONSTRAINT `fk_organization_members_users_1` FOREIGN KEY (`user_id`) REFERENCES `users` (`id`);
ALTER TABLE `project_topics` ADD CONSTRAINT `fk_project_topics_projects_1` FOREIGN KEY (`project_id`) REFERENCES `projects` (`id`);
ALTER TABLE `repo_milestones` ADD CONSTRAINT `fk_repo_milestones_projects_1` FOREIGN KEY (`repo_id`) REFERENCES `projects` (`id`);
ALTER TABLE `repo_labels` ADD CONSTRAINT `fk_repo_labels_projects_1` FOREIGN KEY (`repo_id`) REFERENCES `projects` (`id`);
ALTER TABLE `project_languages` ADD CONSTRAINT `fk_project_languages_projects_1` FOREIGN KEY (`project_id`) REFERENCES `projects` (`id`);
ALTER TABLE `watchers` ADD CONSTRAINT `fk_watchers_users_1` FOREIGN KEY (`user_id`) REFERENCES `users` (`id`);
ALTER TABLE `users` ADD CONSTRAINT `fk_users_projects_1` FOREIGN KEY (`id`) REFERENCES `projects` (`owner_id`);
ALTER TABLE `issues` ADD CONSTRAINT `fk_issues_users_1` FOREIGN KEY (`reporter_id`) REFERENCES `users` (`id`);

```

## Function Stubs
Create Introduction For Newcomers:
```Python 
def add_introPage(git_repo, userID):

	# Adds an introduction page to a specific project
	# git_repo: A string containing the full URI to a git repo
        # userID: A string containing the ID of the user attempting to create the introduction page


# Does not return anything
```
```Python 
def get_description():

	# Gets the user input from community managers attempting to write an explanation of the open source project

# Returns the string generated from the users input: intro
```
```Python
def set_description(description):

	# sets the user input from community managers into the introduction section
        # intro: A string containing the user input from get_intro

# Returns the string generated from the users input
```
```Python
def get_issue(issueID):

	# retrieves an issue at the community manager's request to be put in the goals section of introduction page
        #issueID: The ID of the issue that the community manager wants to put into the introduction page goals section

# Does not return anything
```
Community Managers Update Introduction and Goals (_Includes stubs from the above use case as well_):
```Python 
def delete_introPage(git_repo, userID):

	# Deletes an introduction page to a specified project
	# git_repo: A string containing the full URI to a git repo
        # userID: A string containing the ID of the user attempting to delete the introduction page

# Does not return anything
```
```Python
def modify_description(description):

	# modifies the introduction previously set by community manager to implement changes
        #intro: A string containing the current introduction to be modified by the user

# Returns the updated intro string
```
```Python
def delete_issue(issueID):

	# removes the selected issue from the introduction page's goals section
        #issueID: The ID of the issue that the community manager wants to delete from the introduction page goals section

# Does not return anything
```
Newcomer Visits the Introduction Page: 
* This use case is completely on the end-user newcomer side of the interface. There aren't any functions to be implemented for this currently
## Model Files (Database Access)
* Inside of: ` \augur-group7\augur\datasources\ghtorrent `
    * ` ghtorrent.py `
    * ` _init_.py `
    * ` _routes_.py `
## Controller Files (API or other)
* Inside of: ` \augur-group7\augur\frontend\app\components & \router `  
    * ` IntroductionPage.vue ` _added file_
    * ` router.js `
## Describe languages you need to use, and any gaps in skills on your team.
### HTML/CSS
* Use existing formats from other augur files for same layout design
* W3schools.com for examples of HTML/CSS in action for reference when needed
### Python
* Examine existing python files within the augur repo. Study the patterns, functions, layouts, etc.
* Look up online documentation for python in cases where we need to find functions that aren’t already in use in other augur files
### Javascript
* Examine existing augur files to create new pages as well as add new features within existing files
* Look up online documentation for syntax with the Vue files
### SQL
* Study the database schema and sql files provided in the augur files
* Refer to online SQL documentation
## Skill gaps, if any, otherwise specify who is doing what
### Logan
* Created environment for hosting augur
* Collaborated with Drew for ERD
* Collaborated with Drew for creating stubs
### Drew
* Created Functional Requirements for each Use Case
* Constructed ERD and SQL code for Use Cases
* Created Markdown document for Github
* Created Stubs for functions
## Skill gaps:
### Drew: 
* Never used Python, or Java; a little rusty on using CSS/HTML/JavaScript
### Logan:
* Knows little to none of Python

