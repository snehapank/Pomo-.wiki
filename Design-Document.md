# Pomo++
Pomo++ is a modern productivity application that allows users to accomplish tasks in 25-minute time-boxed intervals, separated by short breaks. 
​
## Audience
The primary audience for this application are students trying to beat procrastination by allowing them to plan and commit a small chunk of time to be focused, while rewarding them with short breaks in the process. In comparison to other productivity apps, Pomo++'s PomoTimer instills a sense of urgency to start on the task immediately as opposed to creating just a to-do list.
​
## Experience
A user opens the app when they are trying to beat procrastination. They enter their task plan and start the task timer, so that they can conquer their tasks.
Users are directed to an ACTION page, where they create new tasks or review existing tasks. Each task has an associated:
* user-defined category such as homework; health; chores etc.
* priority
* creation date
* due date
Users are able to filter using any of the aforementioned attributes, allowing for greater control over their workflow.

# Technical
## Models
Core Data Models for:
* Task
* Category
* Pomo
​
## Views
* Main: Allows the user to see all planned tasks or add new tasks
* Tasks: User can add tasks here while optionally adding a category
* Category: User can define categories for their tasks, allowing them to better manage and prioritize tasks
* Timer: Star of the show! This view kicks of the timer and allow the user to pause/start or stop PomoTimer
* Graph: Provides the user with metrics on how they have been spending their time using Pomo++
​
## Controllers
* MainViewController
* TaskViewController
* CategoryViewController
* TimerViewController
* GraphViewController
​
## Other
[Any other frameworks / things we will need? Helpers? Services?]
​
# Weekly Milestone
## Week 4 - Usable Build
- Devise user flow
- Identify
  * Storyboard elements
  * View Controllers
  * Data Models
  * Imports & Helper files
​
## Week 5 - Finish Features
- Implement View Controllers
- Implement timer functionality
- Implement "breaks" functionality

## Week 6 - Polish
- Resolve known bugs:
  * Add constraints to pause button
  * Add auto layout
  * Increase note text width
  * Implement edit functionality
  * Retract keyboard
  * Fix squished controls on timer
- Update application based on user feedback
  * Rounded timer
  * Allow task picking on timer screen
  * Make task title required
  * Prevent user from entering a date in the past


