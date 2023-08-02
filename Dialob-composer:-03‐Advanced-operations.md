# Lists

## Quick Summary

* Lists
  * are **key**-_value_ pairs (**id**-_list_Item_) 
  * are used to populate drop-down menus, choice selections, and create survey button options
  * can have visibility rules, which are created via the Lists window
  * used in combination with Choice or Multi-choice types must be inserted **at the response level**.
  * used in combination with Survey Group or Vertical Survey Group must be inserted **at the group level**.


[Use cases of lists](#use-cases)  
[Creating a Global list](#creating-global-list)  
[Creating a Local list](#creating-local-list)  
[Setting list visibility rules](#list-visibility)  
[Using a List in a Choice or Multi-Choice Response Field](#using-list-choice-multichoice)  
[Using a List in a Survey Group or Survey Group Vertical Response Field](#using-list-survey-group)

---

## Overview

Lists are **key**-_value_ pairs (**id**-_list_Item_) that are used to populate drop-down menus, choice selections, and create survey button options.  There are two types of lists in Dialob:


**Global lists**: These lists exist independently from specific response fields, which means that they are not tied to any specific question and can easily be reused anywhere in the form. Any changes made to a global list will automatically be updated in all of the questions which use that list. Use a global list for drop-downs if the intent is to reuse the same list many times in different questions. For example, if a form requires the repeated reuse of a drop-down menu comprised of the same generic cars, a global list is the best choice.

**Local lists**: These lists are bound to the response in which they are created. In fact, you can only create them from within the question/response where they will be used. Changes to local lists will be reflected only within the question where they were created. Use a local list if the goal is simply a one-time use bound to a particular response field which will only apply to that particular question. For example, if a form requires one specific list of Italian sports cars and only one question will ask the user about these cars, a local list is the best choice.

---

### Creating a global list {#creating-global-list}

1. Select "Lists" option from the top menu of the Composer screen.
2. Create a new list by selecting "Add new list".
3. Give the list a name.
4. Give the list items their keys and texts.

* **Name** is the name of the list itself and is used by the form creator on the Composer side to identify the list.
* **Key** is the request ID and must be manually created by the form creator (at this time, list keys are not auto-generated). Keys must follow the [Request ID rules](#000_basic_operations/007_ids) for creation of IDs.
* **Text** is the actual words / sentences / numbers that the form filler will see when selecting an item from the list.

---

### Setting visibility rules for list items {#list-visibility}

* To write a visibility rule, click the "eye" icon to the left of the item's key. A gray eye indicates that no rule exists, whereas a black eye indicates that a rule does exist.
* The rule is edited at the bottom of the list window.
* Visibility rules can refer to ANY response ID in the Dialog except for attributes inside of a multi-row element.

For more information on writing visibility rules, see [Writing visibility and requirement rules](#003_dialob_expression_language:_DEL/010_writing_visibility_and_requirement_rules)

<img width="1125" alt="list-visibility1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/2cd617e7-6def-47d1-84a7-497e10412359">


**NOTE:** Next to the list name, you can utilise the "Users" option as a quick way to see how many responses are using this list and to identify unused lists.

---

### Creating a local list {#creating-local-list}

Local lists are created **at the response level** or **at the group level**.

* `Choice` and `Multi-choice` local lists are created at the response level.

* `Survey Group` and  `Survey Group (Vertical)` local lists are created at the group level.

Click the hamburger icon in the top-right corner of the response editor. Then select "Options". Select "Create new local list".  The process of creating a local list is identical to that of a global list.  The new local list will automatically be inserted into the question once "OK" is selected.

---

### Using a list in a Choice or Multi-Choice response field {#using-list-choice-multichoice}

Lists used in combination with `Choice` or `Multi-choice` types must be inserted **at the response level**.  
Lists used in combination with `Survey Group` or `Vertical Survey Group` must be inserted **at the group level**.


The following screenshots demonstrate how to use a list in a Choice or Multi-Choice response type:
 
1. To use a list in a `Choice` or `Multi-choice` response, insert the list **at the response level**. Create a group, then create a response of type `Choice` or `Multi-choice` within that group.
2. Click the hamburger icon in the top-right corner of the response editor. Then select Options. Select the desired list.
3. Preview the filling side.

<img width="1615" alt="list4" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/36ab3804-0088-40cc-a96b-b7dfa86060cb">

**Click the hamburger icon in the top-right corner of the response editor. Then select Options. Select the desired list.**

<img width="1611" alt="list5" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/f70f5f44-16ed-464b-92b1-b4103e61e1ca">

**Insert the list at the response level. To do this, create a group, then create a response of type Choice or Multi-choice within that group. Finally, select and insert the list.**

<img width="943" alt="list6" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/84a5e920-80af-4962-9cc8-45c20ebf8a47">

**Preview the filling side.**

<img width="1139" alt="list7" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/33a0eb5c-8526-460a-bf05-96af049f8200">

**NOTE**: There is currently no external or visual indication that a response has a list attached to it. To check whether a response has a list bound to it, click the hamburger icon, then "Options".

---

### Using a list in a Survey Group or Survey Group (Vertical) response field {#using-list-survey-group}

Creating a survey question is done at the **group level** through the creation of a "Survey Group" or "Survey Group (Vertical)".  

A complete survey question is comprised of three basic parts:

* A survey group (general container for the survey question)
* `Survey item` input type to provide the survey questions within the survey group
* A global or local list to provide the survey responses from which users can select

The following example follows these steps to create a survey about user opinions on car brands.  

1. Create a survey group by selecting "Add item/Structure/Survey Group".
2. Inside the survey group, create Survey Items. For this example, the Survey Items are the car brands we will ask opinions on.
3. Create the list to populate the Survey Responses. The list will comprise the range of opinion choices for the user to select.
4. Insert the list into the Survey Group by selecting the hamburger icon at the top-right of the **group**.
5. Preview the filling side.



**Create a survey group by selecting "Add item/Structure/Survey Group".**

<img width="1610" alt="survey3" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/9a7b4d5f-84ca-4ec5-a769-9a367ba4a568">

**Inside the survey group, create Survey Items. For this example, the Survey Items are the car brands we will ask opinions on.**

<img width="1593" alt="survey5" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/7d26a0c4-67db-46f7-8ed5-77c6f5d337fa">

 **Create the list to populate the Survey Responses. The list will comprise the range of opinion choices for the user to select.**

<img width="1134" alt="survey2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/33a8d358-256f-4cdc-a703-d1f65fd708a1">

**Insert the list into the Survey Group by selecting the hamburger icon at the top-right of the **group**.**

<img width="1601" alt="survey7" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/53145aa7-efec-454e-b762-a337a63d867d">

**Preview the filling side.**

<img width="1115" alt="survey6" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/d72cee8b-41c6-4ead-94a2-91e9fdabb04d">

---

# Lifecycle Management

## Quick Summary

* Dialob supports two kinds of tagging: Linear and Branching
* Dialob forms created via branching will not appear in Version History
* Multiple users editing the same dialog session simultaneously will result in unpredictable Dialob behaviour

[Examples of tagging: Linear and Branching](#examples)  
[How to create a tag](#create-tag)  
[Downloading tagged versions as JSON](#Downloading-tagged-versions)
[Multiple users accessing the same dialog session simultaneously](#multiple-users)  

---

## Overview

Managing the Dialob Lifecycle is simple with tagging. Creating a tag can be thought of as assigning a name to represent the state of a dialog at a certain point in time. This tag can then be referred back to at any time, and previously-created dialogs can be recalled and used whenever needed. Dialogs can be continually refined and managed in this way, with the tagging history providing a list of each tag, its creation date, and the ability to revisit/reactive previous tags. 

When making a new tag, Dialob Manager will save the dialog in its current state, which will then become immutable. Then, Dialob will create an exact copy of this dialog, which it will tag as the "latest version". Only the "latest version" can be edited. In this way, new versions can be built on top of old versions, using the older tags as a "starting off point" for the "latest versions".  

Dialob currently supports two forms of versioning: **Linear** and **Branching**. 

---

### Examples of Tagging: Linear and Branching {#examples}

**Branches** are created by copying the original version to create a duplicate to be edited. The branching functionality is not currently available in the "Version" menu, and branched versions will not appear in Version history.

**Linear tagging**: 

Possible use case: Create a singular, evolving form with a core set of elements which won't change much over time

* Create v1.0 with 10 core questions.
* Create v2.0, which is based on v1.0 **PLUS** additional 20 questions.
  * v2.0 now has 30 questions: 10 from v1.0 and 20 new, unique to v2.0
* Create v3.0 from v2.0.  Modify existing questions.

_Result: There are three different tags in this scenario which represent the same form at different periods in time, a sort of evolution. This scenario can save time if you need to reuse many of the same questions without making too many modifications._

**Branching**: 

Possible use case: Create multiple different forms based on the same core elements/original form, and modifying each core to suit different needs

* Create v1.0 with 10 core questions.
* Create v2.0 with modified v1.0 questions, tailored to a similar but different user base.
* Create v3.0 with modified v1.0 questions, tailored to a similar but different user base.
* Repeat for each version of v1.0 required.

_Result: Using one core set of questions, multiple different forms can be created, each sharing similarities of the original core._

In summary, creating version tags via the "Version" menu creates dialogs that are tagged in a straight line as a continuous process, which means, in practice, that the newer version is an evolution based on the version that came immediately before it.

Branching, on the other hand, produces "lateral" versions based on the same original copy. It works simply by copying the original version and creating a duplicate.  

---

### How to create a tag {#create-tag}

**Linear tags** are created via the "Version" menu in the Composer window.

1. Navigate to the "Version" menu. To the right of "Version", the current dialog's version tag in will be displayed. If the active dialog is the latest version, "Latest Version" will be displayed. If the active dialog of is a previous version, that version's tag will be displayed.

2. To create a new tag, navigate to "Version" / "Create version tag" and enter desired tag name. Enter a tag name and an optional description.

![create-tag](https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/aa0a8b2b-8a4c-4340-bd38-f2f8f367f90a)

![create-tag1](https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/dc3d416d-45e6-4e67-b229-6041be124f41)

3. When navigating back to "Version" / "Manage versions", a list of all tags and the dates at which they were created is displayed. Select "Activate" for a previous version.


---

### Downloading tagged versions {#Downloading-tagged-versions}

Previous tags can be downloaded as JSON files via the versioning window.

![version-json](https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/31c7cd43-071a-479e-aa06-697264a7722c)

---

### Multiple users accessing the same dialog session at the same time {#multiple-users}

In the Dialob lifecycle, it is possible for multiple versions of the same dialog to co-exist at the same time.  For example, a situation may occur when one user is working with an older version on the filling side, while, at the same time, another user decides to create a new version.  Because session IDs are associated with the user's login, the user with the older version will proceed with the older version while the user with the newer version will proceed with the newer version.  Dialob's default behaviour is to allow this, but it can be modified if needed.  

Also, when in the production environment, one user can be editing a dialog on the Composer side while another user can see the changes as they happen on the filling side.  However, multiple users editing the same dialog session at the same time is not supported and will result in unpredictable Dialob behaviour.
