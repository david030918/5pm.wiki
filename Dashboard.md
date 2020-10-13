# DASHBOARD

![statsoverview](https://i.imgur.com/8ylpq7G.png)
### Stats Overview
Located at the top of the dashboard page, each card contains the most frequently used stats overviews. 

* **Productivity:**
This is a percentage figure that represents the employee productivity of the day. This figure is calculated using the total logged timesheet hours of the current selected week. Generally, employee productivity percentage is set to be 80%, however it can be modified by managers in setttings page. 

* **Weekly WIP:**
This dollar figure is calculated by using the hours recorded in the timesheet for the current week * employee hourly rate. This figure will only take into account the manager approved hours. Hours that are under manager review will not be included until it has been approved. 

* **Invoiced:**
This dollar figure is calculated by adding all invoiced jobs of the current week, jobs in the invoiced status are awaiting client sign off. 

* **Aging WIP:**
This dollar figure is calculated by using all current exisiting WIP (status from waiting until invoiced)regardless of time * employee hourly rate. 

* **WIP Day:**
This is the number of days that are currently accumulated for WIP to be completed. The formula used to calculate this is:
SUM(WIP hrs) / ((52-4-2)* working hours per week * Productivity %). 52 = weeks of the year, 4 = annual leave (wk), 2 = public holiday (wk).

 * **Write On:**
This dollar figure represents the current period write on amount. Write on occurs when the job has taken less time than originally logged, however if this number is negative, the dollar amount will be write off amount, meaning loss has occurred. 

***
![wip cards](https://i.imgur.com/XXqPkme.png)
### Weekly Timesheet by Group 
By default, the dashboard will display stats relevant to the current week. Using the drop down menu on the top left corner of the page, user and week can be selected. 
1. Double clicking on the bar graph will trigger the **[Detailed Weekly WIP]** card to display details of the selected day. 
2. Clicking **[Clear Filter]** will reset all filters and return all display data to current week, you can also remove individual tags to remove single filters as they appear next to the week selection drop down (see image below) 
3. Hovering over the bar graph will bring up a popover showing hours used by group of hovered day
4. Clicking on the Group name tiles up top will hide the group from displaying on bar graph
![dashboard use](https://i.imgur.com/dbZMrxI.png)

***

### Detailed Weekly WIP
This card will change depending on filter selected, data are sorted by groups
- **Allocated Hrs:** Hours that are allocated to this group for the selected week
- **Hours:** Overall accumulated hours of the group
- **Budget:** Budget given for the group
- **WIP:** Current WIP hours * employee hourly rate 
- **Sum:** Sum of each table column 

***

![Active Task Timesheet](https://i.imgur.com/EnsHnE6.png)
### Current Active Tasks
This card displays the current active tasks of the selected employee. 
- **Group:** Group name
- **Client:** Client name
- **Task:** Task name - i=internal 
- **WIP:** WIP value of task
- **Allocate:** x/y x= hours already logged for task | y= hours allocated for task 
- **Request:** Request manager for additional hours for task, requested time will not be added to allocated hours until manager approval.

### Requesting more hours for task: 
1. Find task in **[Current Active Tasks]** card by using the search filter on the top right side 
2. Click on the plus icon to bring up popover window 
3. Type in number of hours required (decimals allowed), add reasoning for request in notes section, please make sure to write clearly so that manager can easily understand and approve
4. The number shown in the box next to the plus symbol is the current requested hour, once approved, the hour will automatically be added to the **[Allocate]** column. 

***

### Temporary Timesheet & Timesheet
This card is for the use of timesheet and temporary timesheets. Temporary timesheet is for employee's own noting purposes and will not be taken into any reporting calculations. 

To **add a new timesheet/temporary timesheet**, start by clicking on the plus icon on the top right hand side of the card, fill in relevant info and click the blue edit icon again to save. 

To **switch between temporary timesheet and timesheet**, click on the blue button on the top right corner of card. 

**Temporary Timesheet**
- **Park:** This is a note section for employee to write down whether this timesheet is for job/task/client etc. 
- **Date:** Date this timesheet is intended for
- **Hrs:** Hours used for this job/task
- **Note:** Detail of this timesheet
- **Active:** Operational buttons - Blue = Edit, Green = Finalise timesheet, Red= Delete 

**Timesheet**
- **Date:** Date this timesheet is intended for
- **Hrs:** Hours used for this job/task
- **Note:** Detail of this timesheet
- **Active:** Operational buttons - Blue = Edit, Red= Delete 