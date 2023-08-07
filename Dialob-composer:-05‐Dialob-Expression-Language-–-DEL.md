# Basics of DEL

## Quick Summary

* DEL expressions resemble traditional grammar and have a subject (Request ID), verb (operator or function), and condition (elements or values to compare against or evaulate against).
* DEL reserved words operate similarly to verbs (is answered, is not answered, is valid, etc.) or connecting words (and, or).
* Functions are actions. Functions are reserved words followed by parenthesis. The thing you want to perform the action on goes into the parenthesis. Not all functions require inputs in the parenthesis. 
* A String type is the same as a "text" type, which includes letters, numbers, and punctuation.
* DEL expressions do not end in any punctuation such as full stops or semi-colons.
* DEL expressions are if/then statements, where the **if** part is written by the user, and the **then** part is handled and evaluated by Dialob Manager

---

## Overview: Introduction to Dialob Expression Language (DEL)

* **DEL: Dialob Expression Language** was designed for use with Dialob Composer
  * It is used to powerfully yet simply define the control logic of online forms. 
* DEL is continuously enhanced and improved with new features to cover more complex cases and extend its usability to new areas.

---

### Concepts of DEL in linguistic terms

Let's think about DEL in terms of simple grammar. All sentences have a subject and a verb.

A **subject** is what the sentence is about.  
A **verb** shows the action in the sentence. 

Let's see an example:

"A customer's age is at least 21."

In this sentence, _customer_ is the subject, and _is_ is the verb. In Dialob, you will be writing expressions both similar and more complex than this, which will comprise the core of your form logic.  So, let's "translate" this English sentence into DEL to see what it looks like. 

For one of our form questions, we need to validate that a customer is at least 21 years of age, because if he/she is younger than 21, we cannot sell certain products. In DEL, you can write this expression as follows:
#/003_dialob_expression_language:_DEL/004_overview-_functions_and_reserved_words)
`customerAge >= 21`

In this example, `customerAge` is the Request ID (subject), `>=` is the logical operator (verb), and "21" is the value that we are to validate against.  We will revisit these terms shortly.

---

### Syntax of a DEL expression: Examples

A DEL expression is basically an **If/Then statement**.  The "If" part is written by the user, and the "Then" part represents the result of the expression. The "then" part can evaluate to `true` or `false` based on how the user writes the "If" part.  For example, here we have two questions. The second question should only appear if the user specifies in the previous question that his/her age is greater than 25. 

```javascript
question1:  How old are you?
Answer1: 25

question2: Are you married?
Visibility Rule: question1 > 25 
```

Here, `question1 < 25` is the "if" part of the DEL expression. The "then" part is implied.  **If** the user enters his age as 26, **then** the statement will evaluate to true, and **then** this Question 2 will be displayed. However, **If** the user enters his age as 16, **then** this statement will evaluate to false, and **then** Question 2 will not be displayed.


A DEL expression can have several basic parts:

* [Request ID](#001_advanced_operations/005_requests_and_ids) or reference to a request ID (not required to be used in `Required` fields)
* [Logical operator](https://endjin.com/blog/2013/07/learning-to-program-a-beginners-guide-part-eight-working-with-logic)
* [Reserved word](https://www.bouraspage.com/repository/algorithmic-thinking/what-are-reserved-words)
* [Function](https://www.makeuseof.com/what-is-a-function-programming/)

[List of Dialob Expression Language Operators](#003_dialob_expression_language/001_del_operators)  
[Overview of Dialob Expression Language Functions and Reserved Words](#003_dialob_expression_language/004_overview-functions_and_reserved_words)  

In the following expression, we can see three of these elements:

`text1 = "happy"`  

`text1` is the Request ID  
`=` is the logical operator  
`"happy"` is the String value we wish to validate against  

**NOTE: "String" is a programming term which means "text". Text can be any character, including punctuation, letters, and numbers.**

`text1` can be thought of as the subject, `=` is the verb (is / is equal to), and `"happy"` is akin to the condition.

Let's look at some more examples:

`age > 25 and favouriteColour = "green"`  

In this expression, we have two Request IDs: `age` and `favouriteColour`. There are two logical operators: `>` and `and`.  There are also two predicate expressions: 25 and "green".

This sentence can be "translated" into English as the following: "**If** age is greater than 25 and favourite color is green, **then**..."  

---

### Response types and punctuation

In the examples above, you might have noticed that some elements were surrounded by quotation marks and others were not.  Here is the explanation:

**No quotation marks**: If you are referencing a number, there are no quotation marks around the number.

`numberOfCats >= 35`  

**Quotation marks**: If you are referencing a String (text), the text has to have quotation marks around it.

`catName = "Tiger"`

**Referencing a particular selection from a Choice list**: If you want to reference a particular choice that a user selected from a `Choice` drop down list, the ID of the choice must be surrounded with quotation marks and the requestID of the question to which the choice list is attached must be in the beginning of the expression.

`question1 = "opt1"` **Translation**: The selection from question1 must be opt1.

**Referencing more than one selection from a Choice list**: If you want to specify more than one predicate (answer), you still need quotation marks around the individual answers, but all of the answers must be grouped and surrounded by parenthesis.  

`coloursList = ("green", "orange")` **Translation**: The selection from coloursList must be green OR orange.  

DEL expressions do not end with any punctuation like full stops or semi-colons.

---

### Using reserved words

Reserved words function as "verbs" in DEL expressions. They will go after the "subject" of the sentence (Request ID).  

Here are some examples:

`text1 is answered and text1 is valid` **Translation**: If the question whose ID is text1 has been answered **and** the answer to text1 is valid, then...  

`survey4 not in "cat"` **Translation**: If the user does NOT select "cat" from the survey question whose ID is survey4, then...

The next example shows a validation rule for multiple selections from a mult-choice list:

`carsOwned in ("Opel", "Renault", "Audi")` **Translation**: If the question whose ID is carsOwned has been answered by the user, who selected either Opel, Renault, or Audi....  

---

### Using functions

Functions are statements that perform actions. A DEL function is a reserved word followed by parenthesis `( )`.  The word will trigger an action, and this action will be performed on whatever is inside the parenthesis. An example function is as follows:

`wash()`  

**Translation:** The `( )` show that this is a function (action). However, there is nothing inside the parenthesis for our wash function to actually wash. As it is written, this function will simply wash, but becasue we haven't defined what it will wash, it will just wash in a generic sense.  So, let's add something to wash.

`wash(laundry)`  

Now, our function will perform the action of wash on the object of laundry.  Functions in DEL work the same way. Here are some real examples:

`lengthOf(text1)`  **Translation**: This function will check the length of the question whose ID is text1.  

`lengthOf(text1) > 5` **Translation**: This function will check that the length of text1 is greater than 5 characters.

Not all functions need to have anything entered into the parenthesis. For example, the function `now()` will simply fetch the current system time.  

---

# DEL operators

## Quick Summary

* Use operators to write logic rules
* Basic DEL comparison operators: `=` , `!=` , `>`, `>=` , `<` , `<=`
* Basic DEL keyword-based basic operators: `and`, `or`, `in`, `not in`
* Advanced operators include the keyword phrases `is answered`, and `is valid`
  * These two operators produce different behaviours on the filling side

---

## Overview

Operators are symbols or words used to connect and evaluate two or more expressions to produce a result.  In Dialob, operators are used for writing the various logic rules (validation, visibility, and requirement).

DEL utilises several types of operators, including:

* Comparison operators
* Symbol-based operators
* Keyword-based operators

---

## Available operators

Below is a description of the basic DEL operators, which includes comparison operators, symbol-based logical operators, and keyword-based basic operators and their corresponding input types.

### Basic Comparison Operators

* **=**: **Equal to** is valid with all default Response types

* **!=**: **Not equal to** is valid with all default Response types

* **>**, **<**: **Greater than** and **Less than** are valid with Integer, Decimal, Date and Time Response types

* **>=**, **<=**: **Greater than or Equal to**, and **Less than or Equal to** are valid with Integer, Decimal, Date and Time Response types

### Basic Keyword-based operators

* **and**: To combine a set of comparisons for evaluation as one entity

* **or**: To evaluate a set of comparisons as separate entities

* **in**: Checks if a given set of unique key(s) is found in the list to which it is compared. Valid Response types are Choice and Multi-choice

* **not in**: Checks if a given set of unique key(s) are found in the list to which it is compared. Valid Response types are Choice and Multi-choice

---

### Advanced Keyword-based operators 

* **`is answered`**: Checks if a given request has a response.  Useful in cases where visibility of a particular question is based on whether a previous question has been answered on the filling side.
* **`is valid`**: A special comparison that checks if all Required and Validation conditions are passed for a given, answered request. `is valid ` can be used in a situation, for example, to define that a particular page, group, or question will not be displayed until all Required and Validation errors have been addressed and will only be displayed **while** the validation and required conditions **are being met.**  

## How are `is valid` and `is answered` different? 

The behaviour of these two operators can be seen in how questions are displayed on the filling side. 

`is answered` can be used in situations where a request field is to be displayed **only when a response to a previous question is entered, regardless of whether it passes validation rules**, i.e.: _it does not matter if the previous response's validation rule has been met._  The question field will remain visible as long as there is some data entered in the previous response field.
  * Example: `vatNumber is answered and europeanCountries = "germany"` will cause a response field to appear as soon as there is some data entered into VAT number field and "Germany" has been selected from a list.  If VAT number field is deleted by the form filler or "Germany" is deselected from the list, the response field will also disappear until data is entered again in VAT field and "Germany" is selected.

`is valid` can be used in situations where a request field will **only** be displayed **while a previous response is currently entered _and_ that response _is currently passing_ all validation rules.** If the response is edited and no longer matches validation rules **or** that response is deleted, the response field with `is valid` in its validation/visibility will disappear. It will only appear again once validation / required rules have been met.
  * `vatNumber is valid and list1 = "estonia"` will cause a response field to appear **only as long as** an entered VAT number is passing validation **and** "Estonia" is currently selected from a list. If either condition is altered, the field in which this validation/visibility rule is written will disappear until the conditions are met again.

---

# DEL functions and reserved words

## Quick Summary

* Dialob Expression Language (DEL) comes with built-in functions and keywords to help create form logic

---

## Overview  

* **DEL** functions are built via Java and Groovy and are automatically loaded into the dialog context when creating a new dialog.
* **DEL** function library is continuously being improved, and it is possible to extend it.

---

### Existing DEL functions: 

* **`today()`**: Gets the system date (where **Dialob Manager** is deployed) in ISO format "yyyy-mm-dd". Return type is *Date*.  

* **`now()`**  Gets the system time (where **Dialob Manager** is deployed) in ISO format "hh:mm:ss.sss". Return type is *Time*.

* **`lengthOf(*Text*)`**: Provides the length of *Text* type. White spaces before and after the response are counted. Return type is *Number*.

* **`isLyt(*Text*)`**: Checks if a given input is a valid FI company ID. Format is nnnnnnnn-n (for example, 12345678-3). Return type is *Boolean*.

* **`isHetu(*Text*)`**: Validates if given FIN personal ID (Hetu) is valid. The format of ID is ddmmyy-nnnl. Return type is *Boolean*.

* **`birthDateFromHetu()`**: Calculates a birthday from FIN personal ID (Hetu). Return type is *Date*.

* **`count(*Multi-choice type*)`**: Provides the number of selected items of **Multi-choice** type of request. Return type is *Number*.

* **`isIban()` , `isNotIban()`**: Used for validating IBAN numbers. Can contain spaces.

**NOTE**: Although the list of inbuilt functions can be extended via Java or Groovy, users should consider using service requests instead as an alternative to functions. This especially true in cases where the scope of functions is growing larger and more complex.  

---

### DEL reserved words summary table

There are three basic categories of reserved words used when writing logic expressions in DEL: **Logic-building**, **time and date**, and **language specification**.

Language specification follows ISO-639-1 two-character abbreviations. [See list here](https://www.wikimass.com/html/language-code)

| Logic-building    |      Time and Date  |  Language       |
|-------------------|---------------------|-----------------|
|  `and`            |  `day`              | `language = ''` |
| `answer`          |  `days`             |                 |
| `answered`        |  `hour`             |                 |
|  `false`          |  `hours`            |                 |
| `in`              |  `minute`           |                 |
| `is`              |  `minutes`          |                 |
| `lengthOf`        |  `now()`            |                 |
| `matches`         |  `second`           |                 |
| `not`             |  `seconds`          |                 |
| `or`              |  `today()`          |                 |
| `true`            |  `week`             |                 |
| `valid`           |  `weeks`            |                 |
|                   |  `year`             |                 |
|                   |  `years`            |                 |

---

# Functions and reserved words: Example use cases

## Quick Summary

* DEL built-in functions and keywords are a powerful and simple way to build logic rules
* This page will give several examples of common use cases of these keywords in logic-building

---

## Overview: Keywords in use

**DEL** comes with a set of inbuilt functions and keywords that help in the creation of dialog logic. These functions are built via Java and Groovy and are automatically loaded into the dialog context when creating a new dialog.

The following examples feature various logic-building keywords across common use cases and should provide a basic working reference. The examples feature groups of words that are commonly used together.

* Example set 1: `answer`, `answered`, `and`, `is`, `valid`, `not`, `or`, `in`, `true`, `false`, `matches`
* Example set 2: `true`, `false`
* Example set 3: `matches`, `not matches`

---

## Example set 1: `answer`, `answered`, `and`, `is`, `valid`, `not`, `or`, `in`, `true`, `false`, `matches`

`answer`: Refers to the answer of the current question. `answer` can not be used to reference the answer from a different question. 

<img width="1592" alt="answer" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/abfa7e55-aebd-4e92-8440-1945045f0e99">

In this case, `answer` is referring to the specific answer to `number1`. 

---

`answered`: Refers to the answer of a previous question.  

`and`: Used when joining two statements together. Both statements must evaluate to either `true` or `false`

`is`: Used in boolean logic calculations involving `answered` and `valid`

<img width="1580" alt="is-answered2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/16a0d19f-e350-446c-b24f-d3698f35128f">

Another example:

<img width="1599" alt="is-answered1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/1a47c264-7b64-4015-aade-8d11f059c1a4">

---

`valid`: Used when showing/hiding/requiring/validating a field is dependent on a previous input being valid (passes validation rules). Used in combination with `is` and `not`

`not`: Used to negate an expression / part of an expression

<img width="1582" alt="is-valid" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/8f23fd03-5fd5-4956-8381-dc1302750242">

`or`: Used when specifying one given statement in an expression and excluding the other(s). One of the statements must evaluate differently than the others. 

**Mini-example A: Visibility using OR**

This rule below specifies `text1` to be visible only if the left or the right side of the visibility rule statement, separated by `or`, returns `true`.

text1: `Who is your current car insurance provider?`

Visibility rule: `age > 18 or age is not answered`

**Mini-example B: Visibility using OR**

<img width="1581" alt="or" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/a40b1848-6dc8-4030-b1f6-41a9d202e763">

---
`in`: Used in combination with `Choice` or `Multi-Choice` type questions.  Evaluates to `true` if the answer(s) it refers to is/are selected from a list.

<img width="1576" alt="in" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/7e363aaf-5af9-403a-9126-f80a6de87fd0">

---

## Example set 2: `true`, `false`

`true` and `false` are used in evaluating boolean logic statements. They are preceeded by `=` or `!=` operator.

**Mini-example A: Visibility rule**

A following question will be displayed if the answer to isHappy is yes (true)

_Question 1_: `Are you happy? Select 'yes' or 'no.'`  
_Answer evaluation_: `isHappy = true`

_Question 2_: `You are happy. You may continue with the survey.`  
`Please explain what makes you happy.`

**Mini-example B: Validation rule**

A question will not pass validation if the answer is false  

_Question 1_: `You must be 25 or older to participate. Are you 25 or older?`  
_Answer evaluation_: `answer != true`  

_Question 2_: `How did you hear about this competition?`

---

## Example set 3: `matches`, `not matches`

`matches`: Used when matching an input against a formula to see whether they are the same. Used in Regular Expression validations/visibility rules.

The following example shows a Java regex which validates that an input matches a date format (YYYY-MM-DD) and that if the month is April, June, September, or November, the input should match for between 1 and 30 days:

<img width="1566" alt="matches" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/b4ed4844-75b6-4c73-9b56-3cce4780a92d">

**NOTE**: Why is the validation written as `answer not matches` if we are trying to use a regex to match a pattern?  

When using validations, the logic works opposite to visibility and required logic.  Validations can be thought of as "Answer CANNOT be" whereas visibility and requirement can be thought of as "Answer MUST be".

---

# Introduction to DEL logic rules

## Quick Summary

* Dialob has three types of logic rules:
  * Validation rules
  * Visibility rules
  * Requirement rules
* Different types of rules are written in different places in Composer

---

## Overview

DEL creates the logic to control the behavior of a dialog via three main control elements (rules): **Visibility**, **Validation**, and **Requirement**.  Combined with Request IDs, DEL logic rules will determine the complexity of the end-user filling experience.

There are three basic types of DEL rules:

* **Visibility logic**: Defines if a given form element (unique request, group of requests or set of groups) is available in a given dialog when compared against a set of user inputs.  
In other words, visibility logic can be used to decide whether to show or to hide a certain question or group of questions based on a previous answer: E.g. If a user specifies that his/her age is 15, then visibility rules can be set to hide questions about spousal income, and these will not be asked.

* **Required logic**: Defines if a response (user interaction) is required for a given Request. The request must be visible.  
Required logic can be used in situations where, for example, a question about total household income can be required to be answered if a user's previous answer indicates that he/she is married and both partners work.  

* **Validation logic**: Validates that the user response (user interaction) for a given Request is valid. The request must be visible.
The current state of Required and Validations is also "monitored" across all visible requests and the online rendering application (UI) is made "aware" if there are Required and / or Validation violations within a visible set of Requests.  
  * As a basic example, validation logic can be used to require a user to answer a question about his/her age with numbers only. If the user enters a short text or series of letters in the "age" field, the validation logic will catch this mistake and require the user to enter input in the specified correct format: Integer.  Validations are highly-customizable and can be written in a rich and complex manner.
  * Validation logic can also be written with Java Regular Expressions

**Important notes**:

* When logic rules perform their evaluations, the only outcome that counts is `true`. This means that if expressions do not validate to `true`, then the Visibility, Required, and Validation form control elements will not do anything, as they only operate based on evaluations of `true`. These rule elements will not exist in the context of the form.

* Rules for visibility and requirement are read-only within the question itself. They can be edited by clicking inside a question to make it active and then editing them in the field editor window located at the bottom of the screen. 

---

### Where to write rules

The type of rule will determine where in Composer you need to write it.

* **Visibility Rule**: 
  * For individual responses, the visibility rule is written directly into the response itself
  * For list items, the visibility rule is written at the bottom of the Lists window

* **Requirement Rule**: This is written in the rule editor window at the bottom of the Composer screen.

* **Validation Rule**: This is written in the rule editor window at the bottom of the Composer screen. 

To write Requirement and Validation rules in the editor window, click on the response that you wish to edit. This will make the response the currently active item.  The rule editor at the bottom of the screen will then be populated with the Requirement and Validation rule editing fields. 

On the actual response level, Requirement and Validation rules are read-only.

See example:

<img width="1886" alt="rule-editor" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/d94d0083-0e95-4e31-a218-58feb7b52f36">

---

# Language Keywords

## Quick Summary

* Dialob Expression Language (DEL) comes with built-in keywords to specify languages for localisation purposes
* Languages can be specified by using this syntax: `language = 'fi'` (Language is Finnish), where `fi` is the two-letter language code

---

## Overview  

It is possible to show and/or hide different language fields and note outputs on the filling side based on the currently active language of a filling session. For example, you may want certain inputs to appear based on the form user's active language: If a client is using the English version of a form, but the client's active language is Finnish, it is possible to set outputs to appear, in Finnish. These Finnish outputs will only appear for Finnish-language users of this form and will be invisible to everyone else.

Using the ISO 639-1 standard, two-character language codes can be specified, which store the language that the current Dialob session is using. The `language` keyword can be used to write logic rules based on language. A list of two-character language codes [can be found here](https://www.wikimass.com/html/language-code).

---

## Example of the language keyword in use

In DEL, a language is designated with the keyword `language` followed by **equal to** `=` operator  or **not equal to** `!=` operator and completed with the two-character abbreviation.

Example:

`language = 'xx'`

Language specification is written into the visibility or required fields as an expression seen below:

`language = 'fi'` (Language is Finnish)  
`language != 'en'` (Language is not English)

**Example**

A form has two languages for the filling side: Finnish and English, depending on the client/user needs. Depending on the currently-displayed language of the form, note outputs will appear in Finnish or English.

<img width="1912" alt="language-fi" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/2e2d576a-aa95-4543-971e-e2bf5f0ba828">

On the filling side, the note specified to appear if the form language is set to Finnish is displayed.

<img width="1907" alt="languages-visibility" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/8e311c75-e25e-4b7e-816c-037b8b5a31c9">

---

# Time and Date: Keywords and functions

## Quick Summary

* Time and date types can be used to calculate durations, perform mathematical operations on time, and validate times in relation to each other
* Example use cases of Time and Date keywords and functions can be found on this page.
  * Calculating a time duration in hours, minutes, seconds
  * Returning the difference between different times in hours and minutes
  * Checking that one time is earlier or later than another time
  * Calculating a date period in years, months, days
  * Building logic to add or subtract years, months, or days
  * Validating that one date has occurred before or after another date

---

## Overview  

**Time and date keywords** can be used to write logic connected to the following:

* **Time durations** (time in hours, minutes, seconds)
* **Date periods** (time in months, days, years)


**Time and date functions** can be used to return the system time and date to write logic in connection with the current time and date.

The `today()` function returns the system date in MM/DD/YY format.  
The `now()` function returns the system time in 12-hour format (hh:mm AM/PM): For example 8:58 AM.

---

### Time and date keywords and functions overview table

| Time in Years, Months, Weeks, Days    |  Time in Hours, Minutes, Seconds  |
|---------------------------------------|-----------------------------------|
| `day`                                 |  `hour`                           |
| `days`                                |  `hours`                          |
| `week`                                |  `minute`                         |
| `weeks`                               |  `minutes`                        |
| `year`                                |  `second`                         |
| `years`                               |  `seconds`                        |
| `today()`                             |  `now()`                          |


---

### Time type reserved words

Time type reserved keywords work in the same way as Date type reserved words; accordingly, they can be used for the following functionalities:

* Calculating and returning a duration of a time period between times in hours, minutes, and seconds

* Building logic to perform mathematical operations on time such as adding time in hours or subtracting time in minutes

* Building logic to validate that one time is earlier or later than another time

Date type words are frequently used in combination with the `now()` function.

**Basic operations**:  

* [Time] **-** or **+** [Time] => [Duration]. Outcome is in the format "PT**hh**H**mm**M**ss**S" , "PT12H34M55S" where:
  * **P** marks that this is a period of time
  * **T** marks that the type of period is time
  * **hh** is the difference in hours
  * **mm** is the difference in minutes
  * **ss** is the difference in seconds

* [Time] **-** or **+** [Duration] => [time]. The outcome of time format is "hh:mm:ss"

For example, we will calculate the duration of a workday. The following will return the difference between two times, `time1` and `time2`, in Hours, Minutes, and Seconds in the PT**hh**H**mm**M**ss**S format:

**Expression variable ID**: `{durationOfWorkday}`  
**Expression variable value**: `time2 - time1`  
**Times used for comparison**: `time1 = 08:00` and `time2 = 17:15`  
**Note output text**: `Your workday is {durationOfWorkday} long.`  
**Return**: `Your workday is PT9H15M long.`

*In other words, this return value says that the time difference between time1 and time2 is a **Period** of **Time** of 9 **H**ours, 15 **M**inutes.*

**Time duration** can be used also to build logic with the following notation:  
`8 hours + 30 minutes + 22 seconds`

Using **Time** type examples: 

`question1 > "05:00"`  
Is true if *question1* is later than "05:00" (5 am).

`question1 + 2 hours + 30 minutes > "18:30"`  
Is true if *question1* is no earlier than "17:00".

**Example 3**: Checking one time against another time, validating that one is later than the other by a certain number of hours and minutes.

---

### Date type reserved words 

Date type reserved keywords can be used for the following functionalities:

* Calculating and returning a duration of a time period between dates in years, months, and/or days

* Building logic to perform mathematical operations on dates such as adding time in months or subtracting time in days

* Building logic to validate that one date is earlier or later than another date

Date type words are frequently used in combination with the `today()` function.

## Calculating date periods

**Basic operations**:  

* [Date] **-** or **+** [Date] => [Period]. The period format is "P**y**Y**m**M**d**D" where:

  * **P** marks that this type is a period of time
  * **y** is the difference in years  
  * **m** is the difference in months
  * **d** is the difference in days

* [Date] **-** or **+** [Period] => [Date]. Outcome is in the format "yyyy-mm-dd".

For example, the following will return the difference between two dates, `date1` and `date2`, in Years, Months, and Days in the P**y**Y**m**M**d**D format:

**Expression variable ID**: `{timeDifference}`  
**Expression variable value**: `date2 - date1`  
**Dates used for comparison**: `date1 = 05/11/2005` and `date2 = 10/24/2020`  
**Note output text**: `The time difference between date1 and date2 is {timeDifference}`  
**Return**: `The time difference between date1 and date2 is P15Y5M13D`

*In other words, this return value says that the time difference between these two dates is a **Period** of 15 **Y**ears, 5 **M**onths, and 13 **D**ays.*

### Building logic to add or subtract years, months, or days 

**Date period** can also be used to build logic with the following notation:  
 `1 years + 3 months + 14 days`

### Validating that one date has occurred before or after another date 

`question1 > "2005-01-01" `  
Is true if question1 is later than the 1st of January, 2005.

`question1 + 4 years < "2005-01-01" `  
Is true if *question1 + 4 years* is earlier than the 1st of January, 2005.  

For example, if the answer to `question1` is "2000-01-01", then this would evaluate to true, as `question1 + 4 years`  would evaluate to "2004-01-01", which is earlier than "2005-01-01".

`question1  - "2005-01-01" > 1 year + 2 months + 10 days`  
Is true if *question1* is later than "2006-03-12".

`question1  in ("2005-01-01",  "2006-01-01", 2007-01-01")`  
Is true if *question1* is one of following dates: "2005-01-01", "2006-01-01" or "2007-01-01".

**Example 1**: Validating that, as of today's date, a client's age is at least 18 years old.

1. Add a new date input to capture client's birthdate.
2. Create expression variable for output: `today() > date3 + 18 years`. This will trigger the validation message if the client's date of birth is 18 years earlier than today's date.
3. Add an output `note` and insert the expression variable along with some contextual information:

```Markdown
Customer birthdate is {date3}

Customer must be at least 18 years old to purchase this product.

Possibility to sell product to this customer is {isOver18}.
```

4. Preview behaviour on filling side

<img width="1131" alt="date-expression-variable2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/e04f5c6f-d598-41c7-ab82-e6d97fcf8ddd">

<img width="1582" alt="date-expression-variable1" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/fa8f07de-59b4-4bdf-bac9-8fd76d12a5f8">

**Example 2**: Validating that an entered date is both in the past and one day ago (checking for yesterday's date)

1. Create two inputs of type `Date`. date1 is for today's date, date2 is for yesterday's date.
2. Write your validation rule and validation message in date2.

**Validation message**: "Yesterday's date must be in the past, and it can only be one day ago!"  
**Validation rule**: `date2 <= date1 or date2 - date1 != 1 day`  

3. Preview and test.

Composer side

<img width="1593" alt="date-validation" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/3fb0421c-06ea-466e-8392-8f7590c2426b">

Filling side preview

<img width="1151" alt="date-validation2-2" src="https://github.com/digiexpress-io/digiexpress-parent/assets/88784555/1ecbd52e-6711-4273-879c-67bc64157e1d">
