This page is about creating users and managing which part's of the site they have access to.  

## Creating a new Person
As admin, we begin by going to the add new resource page for the Person model.  
This can be done by going to the resource manager  
![Screenshot from 2024-10-21 09-50-58](https://github.com/user-attachments/assets/131cd380-430e-41c4-a230-d1c5d233342a)  

![image](https://github.com/user-attachments/assets/b0ec8822-e703-42aa-8fc7-f92f646d5ea7)  
Or by using the quick menu by hovering over the resource manager button.  
![image](https://github.com/user-attachments/assets/4ca8eab8-10d8-4d1b-b4e5-34df3ab08417)  

All that's needed for the person at this stage is a Full name, First Name and Last Name.  
![Screenshot from 2024-10-21 09-34-42](https://github.com/user-attachments/assets/e9cc108f-a1df-46de-a559-1174f8e3ea77)  

Once the person is created the admin can choose to create the user registration link or assign permissions to the person first.  

### Create User for person
After creating the new user on the resource page, you can quickly get to their report page by changing the highlighted "resource" to "report" in the url.  
![Screenshot from 2024-10-21 09-35-33](https://github.com/user-attachments/assets/4491157d-7f22-4356-9822-6a917cf104e2)  
Or, if you prefer, you can search for the user and click the display name at the top of the result.  
![Screenshot from 2024-10-21 09-36-02](https://github.com/user-attachments/assets/704f2cbb-9a56-4268-ab4d-b2152bb31a26)  
Then go to the user section and click the copy sign up link.  
![image](https://github.com/user-attachments/assets/3f8dac57-4824-405e-82f9-2f2165432e9a)  

This can then be sent to the user to complete the registration page.  

### Assigning Permissions
First, every user will need added to the basic access permission group. This allows them to access the workflow page, the open-workflow pages and the enforcement workflow.  
It also gives them read only access for Persons, Organizations, and Heritage Assets so that they can select them from drop down lists.  
![Screenshot from 2024-10-21 09-38-16](https://github.com/user-attachments/assets/8fe12cd5-35b4-4556-921b-d54bbaba9a98)  
Simply search for the Basic Access and click it's 'edit' button  
![Screenshot from 2024-10-21 09-39-20](https://github.com/user-attachments/assets/d780f205-ab13-4f05-ad52-ef4a0f9b884f)  
then add the new user as a member.  

**NOTE: we intend to have basic access automatically apply to new users in future**  

After basic access has been assigned you can search for the specific permissions the user need in the same way and add them as members.  
![Screenshot from 2024-10-21 09-41-15](https://github.com/user-attachments/assets/25fd6064-fbb0-4eb2-877c-98225eee2317)  

![Screenshot from 2024-10-21 09-41-45](https://github.com/user-attachments/assets/b4ae8c58-4b74-4595-b490-30e96924a583)  

When user's are added to multiple groups they will gain all of the permissions from each of the groups.  

## Creating New Permission Groups
If the group you're looking for does not yet exist it is easy to set them up.  
Follow the same instructions for getting to the Person's add new resource page but this time select Group  
![image](https://github.com/user-attachments/assets/791e5483-2d06-4d0b-b42c-bddbc09efaa8)  

Be sure to name the group.  
The Arches plugin contains a list of all the workflows and other plugins in the application.  
Any plugins selected here will be visible to users who are members of the group. 
![image](https://github.com/user-attachments/assets/de08e94a-ff6b-41ba-89e6-592202ecf6f4)  

In the permissions tab you can select read, write, execute, and or delete actions to be permitted on any chosen set or logset.  
![Screenshot from 2024-10-21 10-22-04](https://github.com/user-attachments/assets/ea04b4a0-1203-4620-b111-dcbbfc67b85e)  
It's important to give at least read access for any types of resource which are used in dropdowns for their workflows.  
  
**TODO: documentation on Global Group**

## Creating Logsets
If none of the options for resources are specific enough for the group you're making you are able to define a new logset.  
Once again, go to the resource manager and this time select Logical Set.  
![image](https://github.com/user-attachments/assets/b768b40d-5d97-44fe-a967-0669837205dc)  

Name the set and then you'll need to set the member definition.  

![Screenshot from 2024-10-21 10-30-26](https://github.com/user-attachments/assets/5891756a-8633-4723-a82a-d863cb7fb940)  

This text box accepts any search string that works on the search page. 
Due to this you can use the search page to create these strings or to test them and ensure they are configured correctly for the group.

For example:
![image](https://github.com/user-attachments/assets/fbef8a4b-6273-4984-8245-46b883113fc3)  
If you go to the search page and change the resource type it will append a valid resource-type-filter to the url  
![image](https://github.com/user-attachments/assets/ada4ca3e-f370-4b62-bbdf-1e7a75ee0be0)  
If you copied that string into the member definition then permissions acting on this logset would apply for all Consultations  
![image](https://github.com/user-attachments/assets/de5497c8-7d6a-4ba3-b865-a911b23deb28)  

To limit the reach of this logset we could use the advanced search tab to create more specific criteria.
For example, to create a logset that only influenced consultations that require a HM action we could do the following.  
![image](https://github.com/user-attachments/assets/048362bb-7be5-4769-bfa3-c6dc02f9eb6c)  
1. click the advanced tab
2. in the side panel find the consultation section then the Action node group
3. in the options that appear set the Action Type node to "equals" and "HM"  

Now an advanced-search-filter will be appended onto the end of the url  
![image](https://github.com/user-attachments/assets/df221511-4efa-41da-aedf-85eb467a6e06)  
And this can be added as a member definition  
![image](https://github.com/user-attachments/assets/d9b52389-0a3b-4f41-b805-14120aedf673)





