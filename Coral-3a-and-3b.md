The deadline for 3a and 3b is 31st of March. 
There are 34 stories marked as critical for this deadline.
## Epics
#### Refine Permissions
A lot of these tasks *should* already be working or just need minor tweaks to the groups. As mentioned in the risks; permissions have regularly ended up being more complicated than they should have been.

### Integrations with HED systems
As far as I can tell from the stories there are two main systems that must be integrated with. 
- Collection Index Plus
- internal asset viewer
There are also tasks for integrating with
- DAMS
- CM (content manager?)
but these are currently marked as not critical for 31.3  

### Public Access
Some HED content must be made available for members of the public outside of HED.

### New Workflows
These are currently marked as non-critical for 31.3
- Agriculture and Forestry Consultation Workflow
- DAERA workflow
- grants/funds workflow for heritage conservation projects
The first two have penpots created. There are a couple custom components in the plans similar to ones already made for other workflows. 

Currently there is no information about the grants/funds workflow

### New Dashboards
It appears that every team must have a dashboard now. There are quite a few teams that we have no information on what they would need in a dashboard.

### Enhancements of existing workflows / dashboards
As far as I've seen so far these changes seem small and achievable. 

## Risks
- Refine Permissions
	- There have been quite a few problems with permissions so far
	- Upgrading permissions on all environments can be challenging
	- We haven't accounted for the likely reality where HED might add permissions for more of their hierarchy which they don't want on dev or they make their own permission changes which they don't want overwritten
- Integrations
	- Curently the Dev's don't really know anything about the systems being integrated, the api's available, or even the expectations of HED.
- Public Access
	- Dev's don't know the expectations here. Even if the intention is to create users with restricted permissions or a separate site?
	- No templates nor design specification
	- There will be ongoing discussion on what should or should not be public
- Workflows
	- New workflows have a few custom components
	- need to check the penpots against the actual resource models
- Dashboards
	- Dev's don't know how many dashboards are needed nor what is wanted for specific dashboards
	- Do some users need access to multiple dashboards? Unclear
- scope creep risks
	- Mobile application (Extrados)
		Not currently tagged as critical for 31.3.  
		When last worked on there was an iPhone specific bug loading the workflow page. ID auto-generation widgets might need recreated for it.
		The feature drawing for the map is very much a prototype and would need UX improvements
		There is definitely time that needs spent here if it is to be completed by March
		
	- Farallon will want coral to be an arches application on release, we haven't made any tasks for this
	- Migration tasks
		So far we have regularly experienced issues promoting on different environments and ensuring changes occur across the board. The stories/tasks to account for these still need developed.
	- A number of stories that aren't marked as critical might be
- Infrastructure risks
	- There can be issues with the capacity of the servers
	- It hasn't been load tested

## Resources available:
| Staff      | estimated days per week      | comment                                 |
| ---------- | ---------------------------- | --------------------------------------- |
| Hristiyana |                              |                                         |
| Jana       |                              |                                         |
| Stuart     |                              | On Crimson                              |
| Dylan      | 4                            | New start, some on-boarding time needed |
| Owen       | 5 for Sprint 1, 3 afterwards | also on annual leave 03/02 - 07/02      |



```mermaid
timeline
    title Coral 3a/b Timeline
    Sprint 1 (08/01 - 22/01): Sprint Planning
    Sprint 2 (22/01 - 05/02): Sprint Planning
	    : Owen Annual Leave from 03/02 - 07/02
    Sprint 3 (05/02 - 19/02): Sprint Planning
	    : Owen Annual Leave from 03/02 - 07/02
    Sprint 4 (19/02 - 05/03): Sprint Planning
    Sprint 5 (05/03 - 19/03): Sprint Planning
    Final Sprint (19/03 - 31/03): Sprint Planning
	    : 31/03 deadline
```



## Critical task overview 
*and also possible scope risks*
```
Refine Permissions
#2835    #2794    #2812   #2836
#2722    #2799    #2729   #2727
#2710    #2724

Scope Risks (i.e not marked critical but might be)
#2711    #2726    #2731

```
```
Dashboards
#2821    #2814    

Scope Risk: A story claims all teams need a dashboard but it's not marked as critical for the 31st
#2830    #2832?    #2831?    
```
```
New workflows
Scope Risk: New workflows aren't marked as critical for the 31st
#2834    #2827
```
```
Workflow Changes
#2826    

Scope Risk:
#2766

```
```
Integrations
#2811 (Collection Index Plus)
#2718    #2719   (internal asset viewer)

```

```
Public Site
#2638    #2639    #2640   #2648    #2649    
#2641    #2642    #2643   #2644    #2652    #2653

```
```
Misc
#2818 (responses pdf)
#2820 (search state care)
#2819 (Damage Type is FISH Threat)
#2810 (Fresh DB?)
#2809 (Ordnance Survey Base map)
#2716 (ability to report publicly available)
#2723 (Maybe doable with a logset like #2724, see enforcements filed but not details)
#2833 (No idea what this is asking for)
```




```
Other Stories with Potential Scope Creep
#9 (enhanced asset viewer)
#881 #1169 (pen testing)
#883 #1165 (data security)
#1790 (Extrados)
```
