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

---

# Downloading Dialog metadata

## Quick Summary

* Forms can be downloaded in JSON format

---

## Overview  

You can download a JSON file at any time which describes your current Dialog.  

Simply click on the download icon in the top right of the Composer window.

---

<img width="546" alt="download-json" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/3623624c-9c15-4958-8101-0d997aaf8465">

---

# Localisation

## Quick Summary

* Create multi-language forms with the Translation feature
* Built-in languages include English, Estonian, Finnish, and Swedish. Additional language support can be added according to your needs.
* If you start a filling session with incomplete translations, the untranslated items will not appear!
* There are two modes to use when creating/activating a new language: 
  * [Create Empty](#empty)
  * [Copy from Active](#active)
* Test your translations on the filling side by changing the active language either via the Translation window OR via the language dropdown in the Composer upper menu

[Activating a new language](#activating)  
[How to start translating items](#translating-items)  
[Testing](#testing)  

---

## Overview

Dialob enables you to create multi-language forms via a simple Translation feature.  There are three main items within the Translation window:

1. **Languages Tab**: All activated languages, including the currently active language of the filling side. Within this tab, you can also set the active language for your filling session. The active language is indicated with the language name inside of a blue highlighted box.

2. **Fields Tab**: All form fields, including Page, Group, and Question-level labels

3. **Lists Tab**: All list items

<img width="1133" alt="translation1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/4b1fbcdf-f931-4354-8503-ec7c9834e60a">

---

## Activating a new language {#activating}

When you activate a supported new language, any translations you have written for fields and items will appear in that language on the filling side as long as they have been defined.  Filling side buttons will automatically be translated into the active language.

From the screenshots above and below, you can see that English is the only supported language on our form. Also, the blue highlighted box indicates that English is the currently active language. 

To activate a new language, select it from the "Add new language" dropdown. Currently, English, Swedish, Finnish, and Estonian come built-in. Support for additional languages can be added per client request.

<img width="1131" alt="translation2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/e9854fc1-d1f9-45a7-99e4-77d68cc9c7a1">

Take note of the two creation method options: **Copy from Active** and **Create Empty**.  

### Copy from Active {#active}

This feature will create the new language and populate its values with a copy of the values in the currently active language. In practice, this means that if your currently active language is English, and you create a new language with the "Copy from Active" option, you will see your existing values copied to the new language's values, but they will still be in English. The copied values will need to be manually deleted and translated accordingly.

This is the result when selecting "Copy from Active":

<img width="1130" alt="copy-from-active" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/ca891244-744b-47ca-ab3c-f63a5b155654">

NOTE: When creating new translations via "Copy from Active", you can be assured that there will never be any blank fields or items on the filling side. If you forget to translate certain items into the active language of the filling side, they will appear in the language from which they were copied, thus ensuring that every field has at least some text in it.

### Create Empty {#empty}

This feature will activate the new language without copying the values from the currently active language, essentially leaving you with a "blank slate" with which to start writing your translations, no deleting needed.  

This is the result when selecting "Create Empty":

<img width="1130" alt="create-empty" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/5a9f18e1-5bed-4432-a41b-cecabd95aee7">

NOTE: If you forget to translate some fields and then start a filling session with incomplete translations, the untranslated items will not appear, causing empty fields on the flling side.  You can easily see if there are any remaining untranslated items by checking the "problems" box. If the "problems" box indicates a number other than zero, simply click on the box and you will be taken to the untranslated item.

---

## How to start translating items {#translating-items}

Upon activating a new language, you can begin to translate your items. In this example below, we activated the Estonian language and selected the "Create empty" option. We then navigated to the "Fields" tab.

There are two things to be aware of here.

* **Blue "Problems" message**: This will display how many untranslated items there are. Once all items have been translated, the "problems" will change to zero.
* **"Show language" dropdown**: Click here to select the language into which you want to translate your items. In our case, we will select Estonian language. Note that you cannot proceed with translations until you have chosen the language to show in the Translation window.

**NOTE**: To make additional languages appear in this dropdown into which you can translate, you need to activate them in the Languages tab first.  

<img width="1130" alt="translation3" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/0a8c02bc-3c9d-4cab-a650-b60123863e6a">

Once you have clicked your desired language inthe "Show language" dropdown, the translation text box will appear on the right.

To start additing translations, click the row/value you wish to translate, and write your translations in the Translation box.

<img width="1130" alt="translation4" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/86588f18-c000-4479-8a8a-5f1e6ab2cb35">

Now, we have written all the translations. Note that the "problems" message is now zero.

<img width="1130" alt="translation6" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/135de4c3-c9b9-4f89-bc33-3fff058f6c26">

---

## Testing {#testing}

You can test that your translations appear correctly on the filling side first by changing the active language either via the Translation window OR via the language dropdown in the Composer upper menu.

<img width="556" alt="activate-language" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/973e9247-3676-40e0-845c-ab8864f99422">

In this example, we select "Estonian" from the dropdown and then select "Preview", and on the filling side, everything is correct:

<img width="1114" alt="est-translation" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/11a8e3a7-49c7-4c42-845f-3c490b721ea6">

---

# Unique identifiers

## Quick Summary

* An item's (Request) ID is a unique variable name that ensures each Dialob item (question, list item, field, etc.) has a unique identifier across a Dialog session
* Requests consist of two parts: Request Type (string, boolean, number, etc.) and meta data (e.g. the question the user will be responding to on the filling side)
* Group, response (question), and Note IDs can be changed by clicking on their current ID in the top left corner of the item window
* Page IDs can be changed by clicking on the hamburger icon next to their names

[What is a Request?](#what-is-request)  
[Request IDs and rules for writing them](#request-id-rules)  
[How to change an ID](#change-id) 

---

## Overview 

All Dialob elements have globally unique identifiers:

* Dialog ID
* Page ID
* Group ID
* Input ID
* Output ID

The Dialog ID can be found in the Dialog Options/Information window, accessible from the upper menu.

The IDs for all other items can be seen in the top left corner of the items themselves. See example:

<img width="502" alt="id1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/eae7987e-22d1-480d-b34f-f078ad115fdd">

---

## What is a Request? {#what-is-request}

The main variable used in DEL is a special meta variable called **Request**. A Request is the meta variable used to gather (form user) input defined as **Response**.

A Request consists of two parts:

* **Request type**: Defines how user input is gathered. For example, a Text type will gather responses by the user in the form of text and return a String, whereas Integer type will gather numbers and return an Integer.  In other words, the request type is the type of data that a question will return; for example, a number, a paragraph, or an address.

* **Request meta data**: Contains a hint/rubric/question describing what it wants the form user to do. Examples of a request include prompts such as "What is your name?" Take a picture” or “Select from the list”.  This can be thought of as the question prompt for the user to answer. 

See example below of a request type, request meta data, and a validation rule:

<img width="1583" alt="request-id-example" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/ccf42be4-df8b-4bef-ad5f-94700d836120">

DEL also allows the defining of variables without binding to a Request, for example, [context variables](https://docs.dialob.io/dialob-variables/), and it also permits the creation of new types of variables.

---

## Request IDs and rules for writing them {#request-id-rules}

Request IDs (unique variable names) are automatically generated by Dialob Composer to speed up the development process and to ensure that each Request has a unique ID by default. The user can change them as desired, and user-defined Request IDs uniqueness is automatically checked in near real time. Dialob Composer’s built-in ID notation check is based on the following naming conventions:

* The request ID must start with letter [a-z,A-Z]
* It can be followed by a number [0-9]
* It cannot be any reserved name (logical operators, comparison operators etc.)
* It must be unique. This is automatically checked by Dialob.
* Request IDs are case-sensitive. E.g. _firstname_ is not the same as _Firstname_.
* All of the changes to existing Request IDs are automatically updated by Dialob Composer. This ensures that the previously-created control logic with DEL remains correct and up-to-date.

---

## How to change an ID {#change-id}

Changing an ID will update all references to this ID automatically.

### Page ID

The Page ID can be changed by clicking the hamburger icon to the right of the Page name and selecting "Change ID" from the dropdown.


### Group ID, Question ID, Note ID

These can all be changed simply by clicking on their current IDs in the top left corner of the items and creating a new ID.


If a new ID conflicts with an existing one, the ID editing field will turn red, and a new ID will not be set until the naming conflict is resolved.

---

# Custom variables and expressions

## Quick Summary

* Context Variables are static/immutable variables, available across the entire dialog session
* Expression Variables are user-defined functions, available across the entire dialog session
* Custom variables are only available for use when their values are set. If the values are not set, they will not be present or usable in the session

---

## Overview: Custom Variables and Expressions

**DEL** supports custom variables and custom expressions, called **Context Variables** and **Expression Variables** respectively, which can be used as part of dialog *visibility*, *required* or *validation* logic. These special variables/expressions are especially helpful for several situations where custom functionality is needed:

* If you need to pre-fill default data into a response field
* When a filling session is to be initialised with pre-defined data, often pulled from an outside resource
* Writing custom mathematical and logical functions

Context variables and expression variables can be of the following types: `Text`, `Number`, `Boolean`, `Date`, or `Time` with the exclusion of `Note` type.

Context variables and expression variables can be a combination of existing variables or function calls.  

---

## Context variables 

**In terms of a dialog session, a context variable is a static variable: it is immutable in the dialog session and is available across the entire session.**  

* A context variable has an ID, a type, and a default value.  
* A context variable can be called by using its ID.
  * Using a variable within a note: ID must be surrounded by curly braces. For example: ` {contextId}`.
  * Using a variable within a response field: ID must be surrounded by curly braces. For example: ` {contextId}`.
  * Using a variable within a logic rule/expression: Write variable name without curly braces. For example: `contextId`
* A context variable's value is set outside of the context of the given dialog session and is not tied to any specific request ID. It works like a "hidden field", and typically, it is used to preload a given dialog session with data, such as preloading CRM data of an identified user, which is known before launching the session.  
* A context variable  can also be any existing response ID in the current session. For example, if you have a Text type response with ID `myName`, you can output the value of `myName` in a `Note` type. Just surround the response ID with curley braces `{ }` from inside the `Note`. So, as a response ID: `myName` but as a context variable being called: `{myName}`.  

Below are some examples to demonstrate what context variables can look like.

<img width="1136" alt="context-variable-examples" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/8f3f383d-b1db-46e9-a434-3e0ce0f3b44e">

---

## Expression variables 
**An expression variable is a user-defined function which is not coupled to any specific request ID. It can be used, for example, to find the sum of two request IDs of type `Number` or to validate a text input in multiple different responses.** 

* An expression variable has an ID and an expression (function).
* An expression variable can be called with its ID surrounded by curley braces. For example: `{expressionId}`.
* An expression variable can be any of the response IDs in the current Dialob session, a logical expression, or a mathematical operation.
  * **Response ID in the current session**: Examples include default IDs such as `text1`, `date3`, `boolean2` or user-created IDs such as `isNewCustomer`, `postalCode2`, etc..
  * **Logical expression**: Example: `{date3 > date2}`, which can be read as "**If** date 3 is later (greater) than date 2, **then** return true".
  * **Mathematical operation**: Example: `{1 + 5 + 2 * (6 / 3)}`, which can be read as "6 divided by 3, 2 multiplied by 2, and then 1 plus 5.

Below are some examples to demonstrate what expression variables can look like.

<img width="1134" alt="expression-variable-examples" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/b239d91c-1f29-471f-ab21-2c828573f3a9">

**NOTE**: **Requests, expression variables or context variables** are *ONLY* available when their values are set. This means that if the value is not set, then they will not be not present in the given dialog context.  In other words, in **DEL**, there is no such thing in as a NULL as value for a variable.

The next page outline the use of context and expression variables.

---

# Using custom variables and expressions

## Quick Summary

* Custom variables are created in the "Variables" menu item at the top of the Composer screen
* Custom variables have many use cases, including
  * Pre-filling data on a question 
  * Initialising a form filling session with prefilled data
  * Creation of custom functions
  * Use in logic rules and expressions
* It is recommended to leave custom variables' "Published" value unselected as per default, unless special implementation is required
* A custom variable built using *question input data* becomes active only after all of its questions have been asked. This means that it must "wait" to receive input data before it can start working

[How to call custom variables within a Note, Response field, and logic rule/expression](#calling-variables)  
[Example basic use cases](#basic-use-cases)  
[Using context variables to pre-fill default data in a question](#pre-fill)  
[Using context variables to initialise a filling session with pre-defined data](#initialise-session)  
[Using expression variables to perform mathematical and logical operations](#expression-variable-function)  

---

## Overview: Creating custom variables and expressions


Context variables and expression variables can be created in the "Variables" menu at the top of the Composer window.  

<img width="1919" alt="variables-menu" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/cefa3b6d-4d37-488b-9016-39dbf977c4f6">

Selecting the "Variables" menu option will present you with the variables window. From here, you can choose to create context or expression variables via the tabs.

<img width="1129" alt="variables-menu2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/5c3bea13-7e3e-4b35-982a-3a25693627b8">

---

**NOTE**: When you create a variable, it is important to take note of the "Published" feature.

<img width="1138" alt="variables-published" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/66b5cd35-b167-49f2-98a3-62de851818be">

**Context and expression variables both have the "Published" option.  Publishing a variable will make its value available on the filling side UI.**

It is recommended that, unless required by a specific implementation, the "Published" setting remain unselected.

**"Published" is unselected by default.**

---

### General example of creating and injecting a custom variable into a dialog

For this example, we create a custom variable called `{age}` which will be of type `Number` and will have a default value of 15. This variable will be used in a Boolean response field and will prompt the user on the filling side with the following:

`Is your age 15?`
`YES/NO`

We begin by creating our context variable.

<img width="1138" alt="age3" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/31d5d0f0-95db-4dd5-a181-aadfa22ae5d8">

Now that we have a variable created, we want to put it to use by inserting it into a response field. To do this, the we take the variable ID, surround it with curly braces`{ }`, and insert it in the field where we want to use it. In this case, it is in the "Label" field of ageQuestion1. 

So, the variable's ID is `age`, but when used in a response field, we must refer to it as `{age}`.  

In this next step, we create a boolean response field and place our context variable inside, remembering to surround it with curly braces: `{age}`. This boolean response field will ask the user if his/her age is equivalent to the default value set by the context variable, which we set to 15.  We then preview the variable on the filling side:

<img width="1920" alt="age-context-variable-preview1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/e32f0d1b-9ccf-4249-bb96-6ce5598fb008">

Before you can actually preview the form, it is important to remember that, whenever context variables are exist in a dialog, whether or not they are being used at the time, you will need to declare or check their default values before the filling side preview mode can be shown. This means that, after you click Preview but before you see your form, you will be presented with the Context Variable Preview window as seen below. This window will show you your context variables and any default values you have given them.

In the example below, you can see here that a value of 15, which we set for our `{age}` context variable, shows up as the default value. This value will appear on the filling side unless we type in a different value.

<img width="945" alt="is-your-age2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/c10e29d1-e1c5-40b9-82b1-4c3db99ba204">

Finally, on the filling side, this is the output:

<img width="1099" alt="is-your-age3" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/11f34334-9f0c-480d-9c5b-928a44f7bcf6">

---

## How to call and use custom variables {#calling-variables}

* To use a variable within a note: ID must be surrounded by curly braces. For example: ` {addAges}`
* To use a variable within a response field: ID must be surrounded by curly braces. For example: ` {addAges}`
* To use a variable within a logic rule/expression: Write variable name without curly braces. For example: `addAges`


---

## Example basic use cases {#basic-use-cases}

[Using context variables to pre-fill default data in a question](#pre-fill)  
[Using context variables to initialise a filling session with pre-defined data](#initialise-session)  
[Using expression variables to create a function to add two numbers together](#expression-variable-function)  

---

### Using context variables to pre-fill data in a question {#pre-fill}

In this use case, a context variable is used to pre-fill a dialog response field with a default value for a customer's age.

#### Step 1: Create context variable, specify its ID, type, and default value. Leave "Published" unchecked.

<img width="1137" alt="age-context1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/c0560a32-6c19-47cc-a978-a4d214e3daa1">

#### Step 2: Insert context variable into response field in Composer

Create your response field and enter the context variable, surrounded by curly braces, right into your response field.

<img width="1602" alt="age-context2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/deced35e-58c9-40ae-b4f4-111227182186">

#### Step 3: Hit the Preview button to bring up the Context Variable preview before viewing the filling side

<img width="939" alt="age-context3" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/9d7ac4a2-a6ec-49f6-98f4-c44389ea3b89">

#### Step 4: Preview the filling side with the custom default value

<img width="1119" alt="age-context4" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/f9f6ed59-fd3b-4001-a033-6f56c482e70e">

---

### Using context variables to initialise the filling session with pre-filled data {#initialise-session}

Similarly to setting default values with context variables, DEL also supports a way to initialize the filling session with predefined data already prepared. This is done by declaring a set of attributes via context variables that are passed to the dialog as the filling session is started.

In the same way as the previous example, you need to declare or confirm the values of the context variables on the Composer side before you can preview the form on the filling side. 

In this next use case, we are going to create a filling session that outputs predefined data and does not require any user inputs to produce that data.  We will display three predefined values: `firstName`, `surname`, `age`.

#### Step 1: Create context variables, specify their IDs, types, and default values. Leave "Published" unchecked.

<img width="1135" alt="pre-fill1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/65e7e128-ba5e-4160-a5de-16c1f8c44ea4">

 **Note**: Variable names must be the same, one-to-one, on both sides (variable and Composer side) in order for mapping to work.

#### Step 2: Enter context variables in a `Note` Output type (for the sake of this exercise)

Ensure that variable names are the same both in the Variable editor as well as on the Composer side.

<img width="1608" alt="pre-fill2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/09e9d627-7c68-4482-b15f-b2894db321b6">

#### Step 3: Before previewing filling side, set default values for context variables  

Before context variables can work, their default values must be set. If you create context variables without also assigning their default values, Composer will prompt you to assign their default values before dialog Preview mode for the filling side can be activated.

The window below will appear when you hit the "Preview" button. You'll be prompted to input the context variable default values.

<img width="946" alt="pre-fill3" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/4ab70c91-ccdc-47da-8ee1-f72698dee773">

#### Step 4: Replace the variables' default values with the data you want pre-filled on the filling side

<img width="946" alt="pre-fill4" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/2de801be-e32a-4c25-9994-2a1699c13bd9">

#### Step 5: View output on filling side

<img width="1123" alt="pre-fill5" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/570311a3-3d16-4bae-9344-b5187ec58335">

---

### Using expression variables to create and execute mathematical functions {#expression-variable-function}

In this example, we create several expression variables which will perform mathematical and logical operations on data that the user inputs on the filling side. 

#### Step 1: Create form inputs

Before we create our expression variables, let's first create the inputs that the expression variables will perform operations on. We will create two inputs of type Integer: `number1` and `number2`.

<img width="1607" alt="fun-with-numbers1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/5b4c041f-dfe3-4d50-a06d-1346a482958b">

Previewing the filling side gives us this:

<img width="1122" alt="fun-with-numbers2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/004836f6-38b2-435e-985c-3b1cb1a83a4d">

#### Step 2: Write expression variable functions

Next, we will create several expressions to perform operations on whatever integer input we get from the filling side.  Keep in mind that **creating an expression variable is almost the same as creating a context variable**:  

* In the ID field, write the desired name of the custom function. This is how you will call this function later.
* In the Expression field, write the ID(s) of the responses to process with the function as well as the mathematical / logical operators that will be used.
* Remember to leave "Published" unchecked unless your specific implementation requires it be checked.
* Expressions can be broken into multiple lines. The reason for this is to increase readability if the expressions grow long.

The expressions we will create are as follows:  

| ID                | Expression           |
|-------------------|----------------------|
| add               | number1 + number2    |
| subtract          | number1 - number2    |
| multiply          | number1 * number2    |
| comboOperation    | (number1 + number2) * (number1 + number2) |
| isGreater         | number1 > number2    |
| isDifferentNumber | number1 != number2   |

And in Composer, they look like this:

<img width="1137" alt="fun-with-numbers4" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/3a2300d9-c337-42db-aa2c-386810d4ca36">

**Calling an expression variable** works in the same way as calling a context variable. For this example, we are going to call the expression variables in a note output, where we will be able to view the outcome of their mathematical operations after the user has input integers into the filling side.  

#### Step 3: Create a note output into which you can insert your expression variables and view the outcome of your operations

Create a new output type: `note` in your group and enter the following:

```markdown

The sum after adding is: {add}.  

The remainder after subtracting is: {subtract}.  

The product after multiplying is: {multiply}.  

The super fun comboOperation result is: {comboOperation}.  

Is number1 greater than number2?  {isGreater}.

Is number1 a different number than number2?  {isDifferentNumber}.  

```

Depending on how you laid out your group/input structure, on the Composer side, you should see something like this:

<img width="1622" alt="fun-with-numbers5" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/241f98ca-b873-48b1-9892-b86b8c00fc60">

#### Step 4: Preview and test

Finally, hit the Preview button and test your form to see if everything is working correctly.

<img width="1115" alt="fun-with-numbers6" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/defbd1ee-9dad-4a05-9f37-21db6c82fd92">

**NOTE** A custom variable built using *question input data* becomes active only after all of its questions have been asked!
This means that, for example, the expression variables created above in the previous cannot work until number1 and number2 have been answered on the filling side.
