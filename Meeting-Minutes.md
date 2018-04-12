The following will include team meeting dates and summaries of meeting discussions.  

[Sprint 1](#sprint-1)  
[Sprint 2 (Release 1)](#sprint-2-release-1)  
[Sprint 3](#sprint-3)   
[Sprint 4 (Release 2)](#sprint-4-release-2)   
[Sprint 5](#sprint-5)     
[Sprint 6 (Release 3)](#sprint-6-release-3)   
 

## Sprint 1
####  Tuesday, January 16th
Discussion about the first couple of stories. Assignment of tasks and story points (planning poker).

#### Monday, January 22nd
Discussion about splitting up files up in order to create diagram and update on team's progress.

#### Tuesday, January 23rd
Discussion about the new feature for sprint 2: decided on keeping the "share button for On This Day" and "notification with a way (toggle) to turn it off". It was decided that the night of the 23rd, everybody will look through the folders and decide which folders seem most relevant/important for future features. 

#### Wednesday, January 24th
Looking over designated "important" folders to facilitate construction of the architecture (component) diagram. Debate occurs over some of the important files--it was decided that everybody will individually draw a rough draft of the diagram and will reconvene later on in the week to complete the final version.

#### Monday, January 29th
Sprint 1 wrap-up (diagrams). Planning poker for 2nd iteration features. 

## Sprint 2 (Release 1)
#### Tuesday, January 30th
Meeting with Max:  
-Marked on unit tests, UI tests are a bonus (90% is asked for, 10% is bonus)    
-Notify and share are priority, toggle is a bonus   
-Activities and meeting minutes are sufficient, burndown chart is extra  
-Update diagrams as features added or understood more deeply  
-For release: functional feature, good tests, logical work divide, proper process (code and test for each implementation)

Post Meeting with Max:  
-Added priority to tasks     
-Divided and assigned tasks among members  

#### Monday, February 5th
Discussion about the progress of the feature implementations and the setting of deadlines for their completion before the release one meeting next week.

#### Tuesday, February 6th
Met with the TA Max.  
 
So far there's 1 PR with a review.  
    -->Make sure there's a test.   
    -->When accepting a PR, say what you're accepting about it.  
    -->PRs should be tests - either just a test, or source code + test  
    -->Person who modified/ created the method for a feature should be the one to write the test  
    -->Instrumented tests are bonus  

Meeting will take place during spring break - need just 3 students to show up  
    -->This is the graded meeting  

Sprint 3 and 4 by next week, have stories pre-planned  
    -->You can choose big features now
   
Code will be looked into detail and graded during the release meeting  
    -->But should be finished for next week (code submitted after next Tuesday will not be looked at)  

Professor will send a message on Moodle for times to meet (Probably 11-11:30 Wednesday) 

#### Wednesday, February 7th
Talked about issues with the current pull request and problems that have come up in implementing the notifications drawer feature. Also discussed the kinds of tests that need to be added.

#### Friday, February 9th
Discussion about what big feature(s) we would like to add in sprints 3 and 4.

#### Monday, February 12th
Future feature discussion, working on testing

## Sprint 3

#### Tuesday, February 13th
Talked about who is going to the Release one meeting next Wednesday and decided on the main tests to send to Max for the first release.  
    
Sprint/release planning: discussed the scope of the trip planner feature and the different implementation approaches that can be taken for it in the next release. Also, discussed user stories and their task breakdowns for the the trip planner and private browsing features for this sprint.

#### Thursday, February 15th 
Decided to implement the share reading list feature instead of private browsing for this sprint and assigned story points, priority and risk to each of the stories.

#### Tuesday, February 20th 
Discussion about Release 1 presentation and prototype for the Trip Planner

#### Wednesday, February 21st
Feedback for Release 1 after meeting:   
* Explain rationale for commits, always reference issue for commit (these should be set as the minimum requirements for commits)  
* Start a hard policy for pull requests (minimum 2 reviewers that need to accept a pull request before it is merged will be the team's approach)  
* Update the pipeline travis; i.e. adjust travis so that it pops out notifications in the cases of failed builds or when other such issues are encountered

The sprint 3 deadline is next Friday (March 2nd), and there was a discussion about how to efficiently go about implementing the features.  

#### Saturday, February 24th
Discussed the most effective way to go about setting up the trip planner for the Sprint 3 deadline and considered moving the share reading list feature to the next sprint as the trip planner set-up has taken more time than anticipated.

#### Tuesday, February 27th
Talked about and pushing the reading list feature for the next sprint given that the trip planner setup ended up being more difficult and requiring more of the group members than initially planned. In fact, this additional feature was originally meant to make sure that the team as a whole had enough work and to facilitate an even distribution of commits. Nevertheless, the story was kept on for this sprint. A new task list was composed (with the entirety of the team now working on this feature) and can be seen in the the trip planner setup story issue. Also, discussed the need for UI tests given that a new activity and fragments are being created. 

#### Thursday, March 1st
Discussed progress on different aspects of the trip planner setup implementation and testing. Made sure everyone was on track.

#### Sunday, March 4th
Discussed trip planner setup subtasks, issues encountered and ways to integrate the tasks into a cohesive functional unit.

#### Monday, March 5th
Discussed demo plan and about future of trip planner for Sprint 4 (i.e. additional functionality, propagating trip data to fragments, etc.) 

## Sprint 4 (Release 2)

#### Tuesday, March 6th

Met with the TA Max.    
Main talking points:  
-->Ensure that theres an even distribution of tasks (and proof of this shared work on Github)      
-->Push the Private Browsing feature to the next release and add story points instead to the travis pipeline implementation and refactoring of Sprint 3 trip planner code  
-->Consider breaking the tasks within each story into separate issues to better keep track of what team members are responsible for. Assign risk and story points to each of said tasks to improve the team's current planning  
-->Importance of the implementation of end-to-end (espresso) tests for the second release  
-->Develop and enforce a policy for coding conventions (naming)  

Discussed/ organized the stories and tasks for Sprint 4. Also, considered addressing minor issues with the share reading list and trip planner setup.

#### Thursday, March 8th
Discussed ideas about the separation of the pipeline for travis, addition of UI tests and how to organize the enhancement of the trip planner. 

#### Sunday, March 11th
Talked about the finalization of trip integration, which has been causing some issues along with the best way to deal with trip database handling (both for the trip planners). Also, set internal deadlines for the tasks and stories for Sprint 4.

#### Tuesday, March 13th
Talked about the progression of enhancement tasks and stumbling blocks experienced during the implementation attempts. Figured out ways to smooth conflicts and complications over.

#### Thursday, March 15th
Discussed consolidation of the implementation of tasks for the enhancement of trip planner user story as well as features that would be considered creating for the final release. Complications arose in the implementation of the Destination history task that led to it not being included in the trip planner feature for the second release. However, it was decided to continue working on said feature to finalize this feature's implementation along with working on two additional features for the next sprint. 

#### Friday, March 16th
Planning for future features for Release 3 (sprint 5 and 6) and brief discussion about deadlines. Reflected on our shortcomings in the previous release and how to improve both our planning and development as a team moving forward.

## Sprint 5
#### Monday, March 19th
Played planning poker to assign story points for the user stories of Sprints 5 and 6 as well attributed risks and priorities to each user story. Discussed the scope and feasibility of the features that the team intends to implement.  

#### Tuesday, March 20th
Assigned the tasks to team members, re-assessed risks/priorities per user story and decided to readjust user stories between Sprints 5 and 6 to account for higher risk user stories. Moved trip planner finalization to Sprint 6 and Article Reading Tracker to Sprint 5 as a result. 

#### Friday, March 23rd
Talked about the release 2 meeting, progress (and further splitting) of tasks of the user stories for Sprint 5 and made internal deadlines for the tasks in Sprint 5. 

#### Monday, March 26th
Had release 2 meeting. Main feedback was to improve and have more unit tests, keep on commenting on PRs as well as issue numbering commits.   
Afterwards, discussed sprint 5 user stories and team member task implementation for each. 

#### Wednesday, March 28th
Went over the need to push some of the tasks and thus user stories onto the final sprint (as was initially expected). Also, discussed limitations and problems pertaining to current feature implementations.

## Sprint 6 (Release 3)
#### Sunday, April 1st
Re-played planning poker to assign story points for the user stories of Sprints 6 as well re-assessed risks and priorities for each user story. 

#### Tuesday, April 3rd 
Met with the TA Max.    
Main talking points:  
-->Main issue that needs to be addressed with the last release was the lack of comprehensive unit tests (those that properly test the germane functionality). If it is infeasible to write unit tests for a particular class (fragment, activity, etc.), do not write insufficient ones just for the sake of it. Instead, opt to write valid espresso/UI tests if they are applicable.    
-->Insert acceptance tests not only in the user story and task issues but also in the PR for better readability and easier access  
-->Plan for Sprint 6 was approved (to finalize the trip planner and implement a search by image feature)

Talked about further task/subtask divisions and ensured that team members are satisfied with the amount of worked needed to be done for the remainder of the sprint

#### Thursday, April 5th
Discussed problems with travis static analysis setup for repository, progress on the new feature implementation and tasks to focus on initially for the trip planner finalization

#### Sunday, April 8th
Talked about hurdles to implement search-by-image and compromises that may be made to complete the trip planner according to the task breakdown

#### Tuesday, April 10th
Discussed PR issues related to the static analysis integration and progress on task completion

#### Thursday, April 12th
Discussed importance of deadlines and the need to carry out the implementations as soon as possible. Also, discussed possible improvements to current level of unit testing
