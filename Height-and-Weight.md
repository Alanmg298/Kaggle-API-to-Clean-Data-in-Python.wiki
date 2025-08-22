I realize that the data types in the Height and Weight columns are incorrect
Please note that the data is a combination of numbers and characters



<img width="1395" height="725" alt="image" src="https://github.com/user-attachments/assets/f5bf2e22-bfb1-4c26-957a-91ecab240aaf" />

My first approach was trying to delete the "cm" and "kg" text and adding a numeric value to those columns but...
<img width="1395" height="100" alt="image" src="https://github.com/user-attachments/assets/d6e2b66c-f928-48c8-8a03-3b8643632340" />
The issue is that some height values are in feet/inches and lbs format instead of cm and kg


This is my attempt to clean those columns I added this piece of code
 
<img width="1395" height="264" alt="image" src="https://github.com/user-attachments/assets/46bd2ded-b10a-436f-8daf-ad47bb4e52a5" />

-The Height conversion

* Detects "cm" format → Directly converts to number
* Detects "in" format → Converts inches to cm (×2.54)
* Handles feet/inches (like "6'2") → Uses regex to extract numbers, converts feet to cm (×30.48) and inches to cm (×2.54)
* Rounds to whole numbers since height in cm doesn't need decimals

What it does:

-The Weight conversion

* Detects "kg" format → Directly converts to number
* Detects "lbs" format → Converts pounds to kg (×0.453592)
* Rounds to one decimal for appropriate precision

And now we can manipulate Height and Weight as numbers 

<img width="1395" height="603" alt="image" src="https://github.com/user-attachments/assets/dac34faa-ece0-46fb-88be-a82dfa774477" />

In this case, I use the mean to check if the cleaning was ok



