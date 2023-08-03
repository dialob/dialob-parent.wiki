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

