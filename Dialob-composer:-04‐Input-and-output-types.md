# Text and Textbox types

## Quick Summary

* Text and Textbox both return text (string)
* The only difference between them is how they are rendered on the filling side

---

## Overview  

Both text and textbox return text (string) values. There is no length difference between the maximum text length for either of these. 

The only difference between them is how they appear on the filling side.

* **Text**: A single-line text field
* **Textbox**: A multi-line text field

---

On the Composer side, they both look the same:

<img width="1586" alt="text-textbox1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/91377a97-ae5f-4903-a314-74621d33af73">


But on the filling side, the rendering difference is visible:

<img width="1092" alt="text-textbox" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/9e21b39f-f127-4160-bf09-dca000221fdf">

## Creating a new text response

1. Select "Add item" --> "Structure" --> "Group" 
2. Select "Add item" --> "Inputs" --> "Text" / "Text box"

---

# Number type

## Quick Summary

* Number responses may only be whole numbers
* Number return type is `Integer`

---

## Overview

Number responses are used in the case where whole numbers are required. Decimal points will be ignored on the filling side so as to provide "automatic validation" that only whole numbers are entered. See examples:

<img width="1087" alt="number-example" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/e9fdb04e-1ba2-40a8-999a-becfa7b03e09">

---

## Creating a new Boolean response

Creating a new Number response works in the same way as other types:

1. Select "Add item" --> "Structure" --> "Group"
2. Select "Add item" --> "Inputs" --> "Integer"

---

## Validation example

### Ensuring a number falls within a specified range

In this example, we create a response where the user is required to enter a number between 1 and 10. If a response is not within that range, our validation message will appear. This example shows a situation where the input does not match the validation requirements.

**Validation expression**: `answer < 1 or answer > 10`
**Another version of a valid expression**: `number1 < 1 or number1 > 10`

**Validation message**: "Number must be between 1 and 10, and your number doesn't fall in this range!"

**Expected result**: The user is going to enter a response of 15. This will fall outside of the acceptable range and cause the validation message to appear. 

On the Composer side

<img width="1571" alt="number-validation1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/591cc10f-4ad1-4428-97a1-43973b3ca2e4">


On the filling side

<img width="1116" alt="number-validation2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/08f38431-e0c4-4922-88f8-c97d0f4d8955">

---

# Decimal type

## Quick Summary

* Decimal responses may be entered as whole numbers and as decimal values
* Decimal return type is a decimal number 

---

## Overview

Decimal responses are used in cases where more precision is needed than whole numbers can provide:

See example:

<img width="1086" alt="decimal-example" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/ae4195ec-9af5-46a4-b0df-a556bf5c9645">

---

## Creating a new decimal response

Creating a new Number response works in the same way as other types:

1. Select "Add item" --> "Structure" --> "Group"
2. Select "Add item" --> "Inputs" --> "Decimal"

---

## Validation example

### Checking that a decimal value is greater than or less than zero

In this example, we are going to validate that a user enters a decimal value greater than zero. If the input is less than or equal to zero, we will trigger a validation message.

**Validation expression**: `answer <= 0`
Another version of a valid expression: `decimal1 <= 0`  

**Validation message**: "You cannot add 0 or less to your account!"

**Expected result**: The user is going to enter a response of -5. This will fall outside of the acceptable range and cause the validation message to appear. 

On the Composer side

<img width="1572" alt="decimal-validation1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/2e4646d7-d865-4fa7-a1f8-2cda3f899795">


On the filling side

<img width="1085" alt="decimal-validation2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/50a2c952-6933-4810-82c7-014868cba288">

---

# Boolean type

## Quick Summary

* Boolean is used for yes/no or true/false questions.
* Return type will be a boolean value: `true` or `false`. 

---

## Overview

Boolean responses are used for true/false situations. When you create a Boolean response, a button will be rendered on the filling side with YES/NO selection options. See example:

<img width="1089" alt="boolean-example" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/f8cd58b2-ad84-4fe7-b7c0-d555b2007ff8">

---

## Creating a new Boolean response

Creating a new Boolean response works in the same way as other types:

1. Select "Add item" --> "Structure" --> "Group"
2. Select "Add item" --> "Inputs" --> "Boolean"


## Validation examples

### Example: Checking that user-entered information is correct

In situations where typos are easy to make, such as when entering addresses, it is useful to add a boolean check to prompt the user to confirm that the information they entered is correct.
For this example, we will create the following:

1. An address input type
2. A boolean input type with
  * A _visibility rule_ to trigger the input's appearance once the address input type has been edited 
  * A _requirement rule_ set to `true`, which will force the user to answer it before the form can be completed


**Validation message**: "Is the above information correct?"  
**Visibility rule**: `address1 is answered`  
**Requirement rule**: `true`  

On the Composer side: 

![boolean](https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/708fb484-900f-4a4d-b5b8-067dd7562967)

On the filling side:

![boolean1](https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/b67ae997-f30b-415c-804f-020b874be141)

---

# Date type

## Quick Summary

* Date type creates a date picker on the filling side
* Date type returns a date in the format of “yyyy-mm-dd”. [See more on ISO Date](https://www.w3.org/QA/Tips/iso-date)

---

## Overview

Date type creates a date picker in the form of a calendar on the filling side:

<img width="1185" alt="date-picker" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/3c2c50a7-8cb7-4381-b3ef-5a37fbe81ffb">

---

## Creating a new date response 


Creating a new Date response works in the same way as other types:

1. Select "Add item" --> "Structure" --> "Group"
2. Select "Add item" --> "Inputs" --> "Date"

---

## Validation examples

### Example A: A date is not in the past

A typical use case for Date type is verification that a user-selected date is **not** in the past. This operation can be accomplished with the `today()` function and the following DEL notation entered into the date response type validation field:

`responseId < today()`

In the following case, our response id is `date1`, and the expression is validating whether `date1` is **earlier** than today's date:

`date1 < today()`

<img width="1607" alt="date-in-past1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/f658f5b8-612e-42d8-9e55-d4055fd0fe91">

This validation expression will trigger our validation message when a user selects a date in 1995:

<img width="1170" alt="date-in-past2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/1caaff39-ded4-4372-a87e-71fa500f22b1">


### Example B: A date is not in the past, not in the future, and a time limit applies to the situation 

Another typical use case builds on the first example. In the context of an insurance claim, we want to ensure three things:

1. A user-entered date is not in the past
2. The claim data cannot be in the future
3. If the incident happened more than 30 days ago, the claim is no longer valid


**Validation message**: "Incident date cannot be in the future, and incident date cannot be more than 30 days in the past. Please check entered dates for these criteria."  
**Validation expression**: `incidentDate > today() or incidentDate < today() -30 days`

In plain language, this Validation expression says   

_"incidentDate cannot be later than today, and incidentDate cannot be earlier than 30 days before today"_

**Expected result**: The user is going to enter a date which is more than 30 days in the past. This will trigger the validation message. 

On the Composer side:

<img width="1589" alt="date-validation1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/db88a3e6-2600-4cd1-929b-869a02749763">


On the filling side: 

<img width="1106" alt="date-validation2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/440b936c-a05a-4ee4-a462-0b2d64a67c71">

---

# Choice type

## Quick Summary

* Choice type functions with an attached list
* It allows users to choose **only one** option from the list
* A Choice return type will be an ID of selected row in the list
* Creating a Choice and a Multi-choice type follows the same process

---

## Overview

Choice type utilises a global or local list to populate a single-choice selection menu.

---

### Creating a new choice response 


**To create a Choice type, follow the steps of creating a multi-choice input type:**

1. Create a group to contain your choice response: Select "Add item" --> "Structure" --> "Group"
2. Create the choice input item: Select "Add item" --> "Inputs" --> "Choice"
3. Create or apply global or local list which will form the individual choice items: Select the hamburger icon in the top right corner of the question window and select "Options". You will then be given the option to apply a global list or create a local list.

Below is an example of a choice type on the filling side. The choice list has four items, and their associated IDs are `opt1`, `opt2`, `opt3`, `opt4`.

<img width="1077" alt="choice1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/f8a7fb7a-ae47-4bbf-819c-dccd03b06a18">

---

## Syntax for Choice type logic writing

When using logic with Choice type, the syntax is as following:

When matching a single item: `responseId = "listItemId"`  
Evaluates true when the return value of question1 is opt1.

When matching multiple items: `responseId in ("listItemId1", "listItemId2", "listItemId3")`  
This evaluates true when the return value of question1 is one of the following: opt1, opt3 or opt4 possible *Choice* key values.  

When matching multiple items: `responseId not in ("listItemId1", "listItemId2", "listItemId3")`  
This evaluates true when the return value of question1 is NOT one of the following opt1, opt3 or opt4 possible *Choice* key values.

---

##  Validation example 

In this example, we want to evaluate against a single choice option. Depending on this choice, a corresponding note output will be displayed.

To do this, we create a group with a Choice type. The Choice type has a local list attached to it with three values. We have two note outputs. We write visibility rules for the note outputs and set them to be shown depending on which option the user selects from the Choice list.

**Note visibility expression**: `list2 = "countryside`  

**Expected behaviour**: When a client selects "Rural Countryside" from the Choice list, the Note output visibility rule will be triggered, and note content will be output.

On the Composer side:

<img width="1581" alt="choice-example1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/3e325c71-5ce2-4a40-a5a8-6ea6c8b3b155">

On the filling side:

<img width="1091" alt="choice-example2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/39f63bee-1cb6-4884-8929-7b87659d01a9">

---

