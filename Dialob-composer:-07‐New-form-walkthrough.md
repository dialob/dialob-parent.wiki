# New form walkthrough 

Welcome to Dialob! In this guide, you will use Dialob Composer and learn how to create a simple dialog using structures, inputs, and response types. You will create a basic input validation, learn how to show/hide fields, and write a requirement rule for a question, all using Composer's built-in features and Dialob Expression Language, **DEL**.

After completing this new user guide, you will be familiar with Dialob's basic features and have a better idea how to organise your workflows while using the platform. Note that this basic guide does not include advanced features such as custom variables and complex validations, visibility, or requirement rules.

Let's get started in making our first dialog.  Below is a screenshot of the end-result we are going to build: A simple questionnaire to collect user personal data on foods and restaurant opinions.

<img width="1096" alt="complete-form" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/0eebb5fc-c442-4142-9be0-aab5e04198bf">

To make this example, we will follow these steps:

1. Create a new form

2. Create a new page

3. Create a new group

4. Create a response (form question)

5. Create list and apply it to a group / question

6. Create a survey input

7. Write simple validation, visibility, and requirement rules

8. Preview your form

---

### Step 1: Create a new form 

All dialogs (forms) are built using Dialob Composer, the user interface that you see on the front-end side, and these dialogs are processed by Dialob Manager, which is the engine running in the background, processing all of your changes in near real-time. There is no need for a "save" button anywhere, as each change you make is automatically processed by Manager.

Let's begin our work with Composer by creating a new form.

<img width="947" alt="create-new-form" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/2207b6dc-d256-4607-be26-2c3b0fa6dbb1">

---

### Step 2: Create a new page 

Pages form the base containers for all inputs in Dialob. Pages contains groups. Groups contain questions. To get started, click the `add` icon to create your first page.

<img width="1909" alt="new-form-empty" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/ea2ee332-12da-4bdc-8c77-1e6923af9649">

---

### Step 3: Create a group 

Now that you have a page, you can create a group inside of it. Click the `Add item` button to add a "standard" group. The other forms of group -- _Survey group, Survey Group (Vertical), Multirow group_ -- will be discussed later.

<img width="1909" alt="page-add-group" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/b5c76ce1-dea2-46ae-997c-f60bcf8fc7bf">

---

### Step 4: Create a response (form question) 

Now that you have a group, you can give the group a _label_. The label is the name or title of the group which will appear on the filling side above all the questions contained within that group. The group label can be left empty if you don't want to have any visible text as a group label. In our case, we want this group to have a visible label, called "Personal Data", since that is the nature of the question we will be asking the user.  

Next, let's create our first response (question). Click the `Add item` button in the bottom left corner of the Group window. Add a question of type Text.

<img width="1919" alt="create-new-response" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/13424074-5eda-4bfd-99bc-4c7138a923c4">

You can see below that the tree view on the left side of the screen is automatically updated with groups and questions as you go. Our group label (title) has been updated with the name we have given it. `text1` is the default ID of the question we have just created and will be updated if we choose to rename this ID later on.  

<img width="1919" alt="create-new-text-input" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/d4b645eb-7412-46e3-bd1c-9c02ab889dcd">

Now, let's create our first question. Since this group is intended to collect personal data, it is logical that our first question should be a Text input to collect a user's full legal name.  In the `Text field label`, write your question: "Please enter your full legal name".

<img width="1919" alt="full-legal-name" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/2b273f8e-ef8f-49ae-a6e6-7b9c45f2ea40">

For now, do not worry about filling in `Visibility`, `Required`, `Default Value`, or `Validation Rules`--they can be left empty.  

Let's preview this on the filling side. Click the `Preview` button in the top right of the Composer screen.  Note how the Group Label (title) is displayed above the question.

<img width="1208" alt="full-legal-name-filling-side" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/bab612d7-4200-4cb9-a8a9-846b6bbc857e">

Now, we have a text response field to collect someone's full legal name, but it would make more sense to collect each name individually, so as to create a clear differentiation between a first, middle, and last name. We will create a `Multi-Row` response type to collect these names individually.  

`Multi-Row` response types need to be created in a separate, `Multi-Row` group, which we will create now.

<img width="1920" alt="multi-row-group" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/4442021e-0586-468a-87e0-e10cd9e454bb">

`Multi-Row` creates inline fields, and the number of inputs you add to the group will determine the number of input fields. For this demonstration, we will create three text fields for the collection of a user's first, middle, and last name.

Be sure to add a group label here, as the group label will serve as the question prompt to tell the user what to do.  In this case, our group label will be the following: "Please enter your full legal name".

<img width="1920" alt="multi-row-group-add-text" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/3b75d650-c989-498c-b724-29cb4fb9d4a8">

Now, you should have something that looks like this:

<img width="1920" alt="multi-row-group-three-inputs" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/bc5d4ce3-db47-47f7-a3d8-f65f3ee765b4">

On the filling side, the user will see this:

<img width="1464" alt="multi-row-group-three-inputs-filling" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/315f2041-f943-411f-b2d6-984194f4df0a">

Since we now have a `Multi-Row` group to collect a user's legal name, we do not need our first text input anymore, so it can be deleted. To delete, click on the hamburger icon in the top right corner of the desired question. In the picture below, we are deleting the entire group, since it holds only the one question that we don't want anyway. Groups and questions can be deleted from the hamburger icon. However, **keep in mind that there is no undo button!  Once a group or question has been deleted, the only way to get it back is to recreate it!**

<img width="1920" alt="delete-question" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/9689c4a2-096f-4c99-9b9f-37311ef8e983">

Our dialog now has one question. Next, we will add our second, third, and fourth questions: A single-choice dropdown, a multiple-choice dropdown, and a survey question, respectively.

---

### Step 5: Create a list and apply it to a group / question 

A single `Choice` input gives the user the option of selecting only **one** option from a list, whereas the `Multi-choice` input allows the user to select **one or more than one** input. 

_Note: For more advanced use cases, if you want to specify that the user must select a certain number of inputs from a `Multi-choice` question, this can be determined by writing a validation rule which includes your specification._

`Choice` and `Multi-choice` can be created within a "standard" group.

Let's create a group to house our two new questions:  `Add-item` --> `Structure` --> `Group`

Be sure to select the `Add-item` button which is **outside** of any existing group. If you select the `Add-item` button within a group, you will create a nested group within that group, which, in this case, is not needed.

<img width="1920" alt="add-new-group" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/f6978782-8b78-4103-b380-c3990d95877f">

Give the group a label of "Favourite Foods".

<img width="1920" alt="new-group-choice" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/f6231222-79d8-4b4e-b437-0572bd6d8242">

Notice that, within the group, the `Choice` input type will produce a `List` ID. This is telling us that, to create the drop-down menu for the user to select from, we need to create a list.

To create a list, go to the upper menu bar and select `Lists`.

<img width="1920" alt="choice-make-list" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/0773fe31-4023-4260-aa82-dbbc78510f06">

Select "Add new list".

<img width="1157" alt="new-global-list" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/91fbcc1a-7bc7-45e0-88f7-05b2e6a2e235">

In this example, we are creating a Global List. Global Lists can be applied to any number of questions across the dialog.  Any changes made to a global list will be reflected across all questions which use that list.  This is a good thing to use if you wish to reuse the same list over and over.

<img width="1155" alt="anatomy-of-list" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/a0907b73-d485-49a5-a33e-ba7f965eeadf">

To add a new list item, click the `add` button (plus sign) and enter a key and text.  **NOTE**: When creating lists, the key (ID) is not auto-generated, and it must be set manually by the form creator. Any changes to the ID will be auto-updated globally, however.

Let's fill in the name and options in our list of Favourite Foods. You should see something similar to the following:

<img width="1152" alt="anatomy-of-list2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/d85b39a8-893c-44e4-9145-aac466f2b4ba">

Now that we have a list, we need to apply it to our `Choice` question and give our `Choice` question some text to prompt the user on the filling side.  Click the hamburger icon in the top right corner of the question and select `Options`.

<img width="1597" alt="choice-attach-list" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/09c4336d-46b5-412d-8c0d-30afab82bc47">

Now, select the global list you just created.  If you had wanted to create a one-time list which is bound to this question in specific, you could create a local list here.

<img width="965" alt="select-global-list" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/bd1d0f16-24c7-4508-8d20-f03755c9d7b5">

Let's preview this on the filling side:

<img width="1143" alt="choice-list-filling" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/3482e1c9-98d3-40fd-b9f0-a730ad40a12b">

Now that we have seen how to create a global list, next, we will create a `Multi-choice` input type and connect it with a local list, which follows basically the same process.

<img width="1607" alt="add-multi-choice" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/f7db8ebe-0f02-4133-887e-9ddc01f6e056">

Create a local list. For this case, we will create a "Food Preferences" list.

<img width="1607" alt="add-multi-choice2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/36ee464a-0d8e-478d-9e69-796d95c608f7">

Create the local list of food preferences. Remember that this list is bound to this specific question only and cannot be reused in a different question.

Your food preferences list should look something like this:

<img width="968" alt="food-preferences-local-list" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/11ce8565-c4a2-47a0-8466-87a652038aea">

Let's preview the filling side now.

<img width="1116" alt="preview-filling-2lists" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/979cf5f2-d090-4de4-bc36-2b1343902297">

---

### Step 6: Create a Survey input 

Like `Multi-Row` input types, questions involving survey buttons require being placed in their own specific group: `Survey Group` or `Survey Group Vertical`.  In this section, we will create our fourth question: An opinion survey on restaurants.

The first thing you need to do is create a `Survey Group`.  

`Add item` --> `Structure` --> `Survey Group`. This will create a single group with as many survey options as needed. The Group Label will be the singular prompt for the user, unifying all of the survey options under one question text.

<img width="1592" alt="create-survey-group" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/5bcf25d5-4186-4820-8b66-2789fed7a0ec">

Next, add the categories for the survey options by selecting `Survey item`.

<img width="1598" alt="create-survey-group2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/ab3276d5-dd14-4665-8944-263b2739592b">

Note that the number of inputs directly corresponds to the number of survey categories the user will be able to choose from.

<img width="1595" alt="create-survey-group3" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/1c63b731-b8d7-42b8-8e25-0e43cfc5d45f">

Now that we have the categories, it is time to add the survey buttons themselves. This is done by creating a list. For this question, we will create a local list.  Select the hamburger icon in the top right corner of the group, then select `Options` and `Create local list`.

<img width="938" alt="survey-group-list" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/65e39105-42cb-4952-8fb3-b604430bf105">

This is what we see on the filling side preview:

<img width="1117" alt="survey-group-filling-side" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/58319bba-4b6f-41c7-9c27-c33ddf27443a">

---

### Step 7: Write simple validation, visibility, and requirement rules 

To create a more dynamic and appropriate user experience, the dialog should be crafted in such a way that it responds to user inputs efficiently and logically. For example, it would not make sense to ask a user about a favourite restaurant if he/she had previously specified that he/she doesn't eat at restaurants. Likewise, if a question asks the user for an email address, and the email address is to be used in the future for sending follow-up emails, it would be reasonable to expect that this field is required to be filled and that the input conforms to valid email address specifications. Validation, visibility, and requirement rules allow you to accomplish these things with ease.  These rules are written in Dialob Expression Language (DEL), a "programming" language so simple that even those who have never touched programming can use it.  It resembles a combination of algebra and the most basic of English grammatical structures.

Before we begin writing rules, however, it is important to understand that there is are two ways/places to write rules: In the "Rule Editor" and  in the "In-line editor".

**_Visibility_ and _Requirement_ rules are read-only within the question. These are edited with the Rule Editor at the bottom of the screen.  You cannot edit them simply by moving your mouse curser to their empty fields and starting to type. To edit them, first you need to click the question itself to make it active, and then look at the bottom part of your screen: You will see the Visibility and Requirement rule editor there and it will be populated with the empty visibility and requirement fields.  After writing your rules, you can look up to see that they have appeared in the question's read-only fields.**

**Validation messages, validation rules, and Default Value are editable directly within the question. To edit these, simply click the question and put your curser inside the field. Then, you can type your rules directly into the question.  These rules will not show up in the rule editor at the bottom of the screen.**

Below is an example of the rule editor when empty. Nothing appears.

![inactive-rule-editor](https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/3c0b6162-5d4e-4c58-af74-4c4121cd8ea4)

Below is an example of the rule editor when a question is active. You can tell that a question is active if it has a blue highlight above the question text field.  When the question is active, the rule editor appears with the visibility and requirement fields ready for editing.

![active-rule-editor](https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/e56c78ee-b1eb-4c5a-8118-effeee427ac4)

**Now that we know where to write and edit rules, from this point forward, please remember that rules demonstrated in the screenshots are created in the manner specified above.**

Let's begin by adding a simple requirement rule to our first `Multi-Row` input. 

This is achieved simply by writing `true` in the `Required` field, which you find in the question editor at the bottom of the screen.  If a question has `Required` set to `true`, the dialog session cannot be completed until the question is answered (Complete button will be greyed out).

Note that all questions default to `false`, which means that, unless otherwise specified, there is no requirement that questions be answered before completion of the dialog is permitted.

<img width="1918" alt="adding-requirement-rule" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/e07fcf33-45e8-4cb6-9ebf-4fe0fbefe413">

Next, after collecting the user's name, it might be nice to collect additional information if the user selects "other" from the favourite food `Choice` drop-down list. However, we did not add the option to select "other" before when we created the original global list. We will edit the global list to add that option, and then we will make a text box response field and set it to be visible if the user selects "other".

First, go up to the top menu bar and select `Lists`. Then, select your global list, `Favourite Foods`.  Adding another option is as simple as clicking the `Add` icon and setting your key-value pair.

<img width="1128" alt="edit-global-list" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/7cfe619d-e99c-4921-b947-3b866b990208">

Return to `group1`: Favourite Foods. Click the `Add item` button within the group to add a new input. Select the `Text Box` input type.  The text box question editor will appear at the bottom of the group. If you wish to reorder it and place it after the first `Choice` question, drag it into place from the tree view on the left.

<img width="1896" alt="add-move-text-box" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/551f01dc-7b80-4c14-b75c-2a8e085846df">

At this point, we will begin writing a visibility rule. We want to show `textBox1` **only if** a user selects "other" from the drop-down list in the preceeding question.  Using DEL, we will write the following into the `Visibility Rule` field:

`list1 = "other"`

Breaking it down, this rule is saying that, if the value "other" from the global list is selected in the question whose ID is `list1`, the expression will be `true`, and if this expression is `true`, `textBox1` is shown.  We can also make this a `Required` field.

<img width="1896" alt="text-box-visibility" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/e252ce6b-a849-488e-b536-897f264ac630">

On the filling side, we see this:

<img width="1115" alt="text-box-visibility-filling" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/08421c99-ce2c-47ec-975b-a9864f7f788b">

It would be nice if our `textBox1` required the user to submit an input of a certain length so as to ensure a more detailed response. We can write a validation rule to specify the minimum / maximum length of a response.  We will also want to write a validation message, which will appear on the filling side if the user enters data that we don't want to accept, which is specified by our validation rule. The validation message will alert the user that the input is not valid and prompt him/her to re-enter it correctly.

Validations work in this way: Dialob will evaluate the user's inputs against the rules you write, and if your validation rule evaluates to `true`, the validation message will be displayed. The message will continue to be displayed until the rule evaluates to `false`. Please keep this in mind when writing validation rules.

**Remember that validation rules and messages are edited in-line, in the question itself.**

Using the `lengthOf( )` function, we tell Dialob to check that the input of the item in parenthesis (in this case, `textBox1`) is less than 25 characters. If the user provides an input of fewer than 25 characters, the validation will evaluate to `true` and the validation message will be shown, prompting the user to continue entering characters, until the user enters more than 25 characters. At that time, the validation will evaluate to `false` and the message will stop being displayed. The form will also be completable, as a form cannot be completed with any outstanding invalid inputs.

<img width="1587" alt="text-box-validation-writing" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/e5ade31c-7167-4fd1-a78b-6b0c851506ed">

On the filling side:

<img width="1115" alt="text-box-filling-side" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/a8d5c476-851b-43e4-8880-240c35c0d35e">

---

### Step 8: Preview your Dialog 

Congratulations! You have now gone through the basic steps in creating a dialog using Dialob Composer. Preview your form to see your end product!

This guide has been a simple beginning to help you become aware of Dialob's features and how the platform works in the dialog creation process. Of course, there are many more functionalities to explore and advanced options available to leverage the power of Dialob in the creation of highly complex, flexible dialogs. Please see the other sections of the documentation for an additional, more in-depth look.
