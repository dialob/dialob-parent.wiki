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
