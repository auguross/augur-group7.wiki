# CS4320 Sprint 2 Wiki Page:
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
#### Changes 
* We got rid of the requirement that only community managers are able to change the introduction page because the login function has not been fully implemented on augur and we don't have time to complete that as well as our use cases
* We got rid of the progress part in the second use case and instead are going to use coding languages
* We got rid of the requirement that only community managers are able to modify/edit the introduction page for same reason as the first use case
### ERD Changes
![ERD 2](https://github.com/computationalmystic/augur-group7/blob/master/ERD/ERD%202.png)
Added the descriptions table to the GHTorrent DB
### Design Document: [Here](https://github.com/computationalmystic/augur-group7/blob/master/DesignDocument.md)
### Visual Design:
![Visual Design](https://github.com/computationalmystic/augur-group7/blob/master/augurScreenshot.png)
Missing: (Issues from repo for newcomers)
## Coding
### Updated SQL:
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

## Technical Issues:
### What we did:
* We were able to get the introduction page to be a tab on Augur
* We were able to get form elements that we were going to use for 2 of our use cases in the component, but not fully fleshed out
* We Successfully got metrics that pertained to our use case in the component
### Which parts of the system in your diagram are causing problems/frustrations/pain:
* Drew's Vagrant VM is not working at all
* Tim experienced issues relating to Window's interacting with the vagrant deployment environment
* We haven't been able to get synced up to the copy of the database and implement those DB changes
* We have yet to make the form action page in order to store the form information submitted by the community managers into the DB
* We haven't been able to touch on the third or second use case very much due to our being stuck on the first use case -use cases are highly connected and cohesive-.
* Importing issues from the repo and displaying them on the intro page
### How you tried to address those problems:
* Sought help during office hours for help from people like Dr. Goggins, Carter, and Gabe
* Drew is going to check out a Mac from the tech checkout to help with some of these VM problems
### Where you feel you are stuck and what kind help you might need:
* We are stuck trying to get the form data into a database to hold. We would probably need some help from Gabe. Gabe has advised that the ability to take form data from the frontend and store into the database may not be a feasible goal to accomplish in the final three weeks of class. Will have reevaluate this aspect of the project.
* We are also stuck trying to retrieve the issues from the repo and displaying them on the introduction page. Will need to understand how Python retrieves and stores JSON api data and how to parse this information to display on our Introduction tab
### When you came to office hours to get help:
* Drew came into office hours almost every single day for hours to try and get help for various issues.
* Eric went to office hours Wednesday and Thursday to meet with the group and orient to the project, also to get vagrant local deployment functioning on the correct repository.
* Logan came into office hours on Thursday to communicate with other group members while trying to help with our current issues.
## Status Update:
At this point we have implemented an introduction tab and integrated it so that is present on any selected repository from the list on the front page. We have form elements that display when this tab is selected, and we have additional metrics displayed beneath the form that are meant to give a quick visualization of the selected project's status. Some of our members have experienced issues regarding Windows-based local deployment environments that are being resolved, and we are working to reevaluate part of our use cases regarding the input of information from the user into the frontend of Augur, and are working to find a suitable replacement for this part of the project.