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

---

# Comma Separated Values

## Quick Summary

* CSV files are a quick and easy way to create list valuesets with localisations
* Uploaded CSV files must follow the required format for Composer to apply them
* Supported form languages must be created via Translations **before** uploading a multi-language CSV file, otherwise those language values will be ignored by Composer

[What is a valueset?](#valueset)  
[Required CSV format and notes](#format)  
[Localisation and valuesets](#localisation)  
[Simple outline of steps to list-building with CSV](#outline)  
[Step-by-step walkthrough: Build a single-language list with CSV](#walkthrough)  
[Important notes and troubleshooting multi-language list-building with CSV](#multilanguage)

---

## Overview

Uploading CSV files is a quick and easy way to create list valuesets with localisations, using your CSV editor of choice.  The uploaded file can then populate an empty list created within Composer, which you can apply to individual questions just like any Composer-created list.  
 
You can also download any list valuesets as a CSV file.

**NOTE**: If you plan to use CSV files for multi-language valueset creation, first check out [Important notes on list-building with localisations in CSV](#multilanguage)

---

### What is a valueset?{#valueset}

A valueset is the key-value pair for a list item (unique id + item text/description). See this example from a list entitled "animals":

<img width="809" alt="valueset" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/fe33fb4a-2480-483b-b228-a15b8a8dc325">

### Localisation and valuesets{#localisation}

Valuesets created via CSV files can be localised for a particular language, simply by adding additional columns with headers designating the language of that item using two-letter language codes. This localisation is explained in greater detail in the next section: _Required CSV format_.

---

### Required CSV format and notes {#format}

A CSV file must follow this format:

* The first row is the header row.
  * The first column of the header row must be `ID`.
  * The rest of the header columns must be two-letter language IDs for labels. [See two-letter language codes](https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes)
* The first column of the content rows is item ID.
* The rest of the content columns are the entries in the language corresponding to the two-letter language code in the column header.

The example below follows these rules. It contains three columns:

* Column A is the item ID
* Column B is the item value in English. The header includes the two-letter language code "en" for English.
* Column C is the item value in Estonian. The header includes the two-letter language code "et" for Estonian. 

<img width="350" alt="csv-format-example" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/94707651-8fdd-4d3c-838d-3d874bb15285">

#### Notes on CSV creation and uploading

* Empty rows are ignored
* The order of entries in the file is retained
* All **defined** languages on a form are imported. This means that, if your target form doesn't support the language specified in the CSV file, the values will remain hidden.  In practice, for example, if you specify Estonian language valuesets like we did above, but your form doesn't have Estonian language translations enabled, the values in the "et" column will not appear in your Lists, nor will they be accessible until you define the Estonian language and reupload your CSV.  Defining a language for your form is as simple as going to the [Translations](#001_advanced_operations/002_translations) feature in the top menu bar and activating your desired language.

_To avoid this issue, be sure to activate your desired languages via the Translations modal **before** uploading your CSV file._

* All entry IDs are imported exactly how you wrote them in your CSV file. In the case of conflicts or other problems, error messages will be displayed, and you will need to resolve these as normal.
* Valueset entries are downloaded as a CSV file in the same format as described above.
* The following import modes are supported:

  * **Replace all**: Replaces all valueset entries with the values from the CSV file.
  * **Append**: Appends values from the CSV file to the end of the existing valueset entries. This will cause ID conflicts if new CSV values have IDs which are the same as existing valueset entries' IDs.
  * **Update**: Updates existing entries by ID and adds new entries from file.  

---

### Simple outline of steps to list-building with CSV {#outline}

Below is a simple outline for creating a list using CSV files from Google Sheets. A more detailed walkthrough for this process follows the outline.

#### Steps to create and upload the CSV file

1. Create a csv file following the required format
2. Download file in .csv format (only .csv format is supported)
3. Create a new list in Composer and give it a name
4. Upload .csv file to that list via the upload button

#### Steps to apply the CSV file to your Dialob form

5. Use Composer to create the question to which you wish to append your list
6. If using multiple languages, open Translations and add your required language
6. Navigate to Translations/Fields, and translate the question to which you will append your list
7. Test the filling side by selecting an active language in the top right of the Composer window, followed by the Preview button.  

---

### Step-by-step walkthrough of single-language list-building with CSV {#walkthrough}

**1. Create a CSV file and download it in .csv format _only_**

For this walkthrough, we will use a CSV file containing key-value pairs for animals. The CSV file has one language localisation: English (en).  

Create your CSV file according to the guidelines for required CSV format above, and download it to your local machine.

<img width="253" alt="csv-format-example2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/055c8fb6-15b3-407f-9224-a600af25ebc9">

**2. Create a new list in Composer to hold your CSV values**

Navigate to "Lists" in the top menu, and create a new list. Give the list a name, but do not fill in any list items.

<img width="1131" alt="animals1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/76483c41-e5e4-464a-b106-d072f202903e">

**3. Upload your CSV file via the upload button in the Global Lists modal**

Click the "Upload CSV" icon.

<img width="1136" alt="upload-valueset2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/e2767069-c0a6-4f60-8122-98e55c0df78f">

Then, select your desired CSV file, followed by upload mode. For this example, we are going to select "Replace all" because we are dealing with a completely new list with no pre-existing values to edit or append to.

<img width="755" alt="upload-valueset1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/a176f39b-e655-4903-b3f9-9d0e6bbf1202">

Once you have uploaded your CSV file, you will see that the list will automatically be populated with your valuesets, which appear in English because the form's active language is English and the two-letter language codes used in the second column of the table determined this content to be of language "en".

<img width="1134" alt="upload-valueset3" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/6bab3bf1-ef12-4c26-bef8-555cd067b72e">

**4. Test your new list**

Append your list to a choice or multi-choice input type, write your question, and preview your form.

<img width="1142" alt="animals-csv-preview" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/de67d2b0-0f00-402e-b1f5-fe09b35669a9">

---

### Important notes and troubleshooting multi-language list-building with CSV {#multilanguage}

* To ensure that all of your CSV's languages are recognised and added to your form upon upload, supported form languages **must be created** via the [Translations](#001_advanced_operations/002_translations) feature **BEFORE** you upload your CSV file!  
* This means the following: Composer will ignore the values of a CSV file associated with a language that has not been defined in Composer prior to CSV upload.  
* If you forget to activate a desired language prior to CSV upload, or you just wish to add support for other languages after the initial upload, activate the desired language via the Translation function and **reupload your list.**
* When looking at your list in the Lists window, you will see only the values associated with the currently active language in Composer. Changing the active language will change the values in the list to the specified language.  
