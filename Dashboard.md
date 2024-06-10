The dashboard is setup to display a series of cards related to a user or group. Depending on the group/user permissions, they will see tasks that are related to them.

The cards for the resource are custom created to display information that has been requested by the team.

Separate cards are created for each team.

Counters are displayed at the top of the dashboard showing a count for different categories. These can be set in ```dashboard.py```

## Front end

The front end is written in Knockout.js and comprises of two files


```dashboard.htm```

`dashboard.js`

`counters` - this contains the categories at the top of the page that show the counts. These are formatted as an object:

```jsx
{
	counter1:{
		status1: 2,
		status2: 12,
		status3: 8
	},
	counter2:{
		status1: 6,
		status2: 9,
		status3:1,
		status4: 6
	}
}
```

In knockout this will display each counter in a new box and then list its values as key value pairs underneath.

### Loading States


`loading`

`loadingCards`

There are two loading states. Loading is activated on the initial load to compensate for the slow response when building the tasks. This activates loading across the whole page.

loadingCards activates a small loading sequence over the cards only. This is used when changing the filter


### Sorting

`sortBy`

Determines the filters that can be used. These are set in the backend

`sortOrder`

This is always set to `asc` `desc` and will change the order


### Functions

`getTasks`

This calls the api endpoint `dashboard/resources` and gets the task information from the back end.

This returns a paginated response. There are several parameters that can be set for this:

- page (int): determines which page number is returned
- itemsPerPage (int): how many pages should be returned per page
- sortBy (string): the sorting filter to use
- sortOrder (string): the order in which to sort the tasks
- update (bool): whether to rebuild the tasks or call from the cache


`openFlagged`

The function that will open the associated workflow.

An item is set in local storage

```jsx
workflow-open-mode: true
```

This allows the workflow to be edited.

You then need to call the correct `reponseSlug` for the workflow and the `resourceId` of the resource to be edited


`updateItemsPerPage`

This controls the amount of items displayed based on the screen size. This is to prevent the cards from overflowing the page.

An event listener is tracking a change in the screen size and will call `getTasks` requesting a new response with a change to the items per page.


## Back end

An endpoint is set up `dashboard/resources` which calls the `Dashboard` class in `dashboard.py`

To build the resources the arches orm is being used.

Currently this is working independently of the permissions. The orm is run with `with admin()` to allow access to all the resources. These are then filtered out depending on the groups the user is a part of.



`get`

This gets the Person resource linked to the user account

It will then check to pull from the cache if data is present otherwise it will run the logic for building the resources.

A check is done to see what groups the user is part of. From this output we can then determine what resources to build for the user.


```jsx
for groupId in userGroupIds:
    if groupId in [PLANNING_GROUP, HM_GROUP, HB_GROUP, HM_MANAGER, HB_MANAGER]:
        planning_tasks = self.get_planning_consultations(groupId, person_resource[0].id, sort_by, sort_order)
        task_resources.extend(planning_tasks)
        counters = self.get_count_groups(planning_tasks, ['status', 'hierarchy_type'])
        sort_options = [{'id': 'deadline', 'name': 'Deadline'}, {'id': 'date', 'name': 'Date'}]
        break
```

This logic determines how the resources are built for each group

In the current example it checks for all groups related to the planning team and then applies custom functions to build the tasks.

To add logic for additional groups/teams additional `if` statements need to be applied to this.



`planning_tasks`

Calls `get_planning_consultations` which builds a task specific to the planning team


`task_resources`

Is the full list of tasks to return to the front end.


`counters`

This calls `get_count_groups` which is a function to build the counters. This is where you can adjust the categories that are returned by adding to the list


```python
counters = self.get_count_groups(planning_tasks, ['status', 'hierarchy_type'])
```

Here we are creating counters for ‘status’ and ‘hierarchy_type’

The string is determined by the key output in the `planning_tasks`


`sort_options`

This determines the options used to sort the tasks

This is a list of dictionaries with key value pairs


`id` - sets an id for the select on the front end

`name` - the string displayed in the select drop down


`cache`

A cache is set to eliminate the need to build the resources with each call. This can be slow.

`cache_key` is set to give the user a unique cache

`cache_data` stores several bits of data:

`task_resources`

`counters`

`sort_options`

`Paginator`

This is set up to work with the arches built-in pagination


`get_planning_consultation`

This is the logic to determine what tasks the user should receive.

It filters the Planning Consultations and checks a group and builds the appropriate tasks for that user.

Inputs:

`groupId` (string) - resource id for the group

`userResourceId` (uuid) - the user resource id

`sort_by` (string) - set to deadline but can be adjusted to any key output

`sort_order` (string) - set to either `asc` or `desc`

```python
for consultation in planning_consultations:
        action_status = consultation.action[0].action_status if consultation.action else None
        action_type = consultation.action[0].action_type if consultation.action else None
        action_by = consultation.action[0].action_by[0].id if consultation.action and consultation.action[0].action_by else None

        is_assigned_to_user = action_by == userResouceId

        conditions_for_task = (
            (is_manager and action_status == STATUS_OPEN and action_type in [TYPE_ASSIGN_HM, TYPE_ASSIGN_BOTH]) or
            (is_manager and action_status == STATUS_OPEN and action_type in [TYPE_ASSIGN_HB, TYPE_ASSIGN_BOTH]) or
            (is_user and is_assigned_to_user and action_status == STATUS_OPEN and action_type in [TYPE_ASSIGN_HM, TYPE_ASSIGN_BOTH]) or
            (is_user and is_assigned_to_user and action_status == STATUS_OPEN and action_type in [TYPE_ASSIGN_HB, TYPE_ASSIGN_BOTH]) or
            (is_admin)
        )
        if conditions_for_task:                 
            task = self.build_planning_resource_data(consultation)
            if task:
                resources.append(task)
```

This logic grabs the appropriate nodes: `action_status` `action_type` `action_by` that determine what group the task is assigned to.

`conditions_for_task` is a boolean expression which contains the logic for determining the group. 

If additional logic is needed it should be added to this variable.


`get_count_groups` 

Inputs:

`resources` (list) - the list of task resources that is generated

`count_groups` (list) - this is the categories you want to show as counters. These must match the keys output by the resource.


`build_planning_resource_data`

This is specific to the planning consultations and builds a task resource based on data requested from the client

Output is:

`id` (string) - This is the resource id of the consultation

`displayname` (string) - The name shown on the resource card

`displaydescription` (string) - The description shown on the resource card

`status` (string) - Status node that is shown on the consultation

`hierarchy_type` (string) - Hierarchy node shown on the consultation wither Statutory or Non-Statutory

`data` - Consultation date

`deadline` - Consultation deadline

`address`- address

`responseslug`- This is the string used to open the consultation workflow