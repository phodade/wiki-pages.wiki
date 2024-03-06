### What is Regex Practice?
* Regex Practice refers to the act of practicing regular expressions (regex), which are sequences of characters that define a search pattern.
*  Regular expressions are used for string manipulation tasks such as searching, replacing, and extracting text based on patterns.
*  Regex Practice typically involves creating, testing, and refining regular expressions to match specific patterns within text data. 
* This can be done through various online platforms, regex testing tools, or by writing code in programming languages.

### Examples of Regex Practice:

**1.Email:**

-Should have a minimum of 3 to 50 characters.

-Should be all lowercase letters.

-Should include the "@" and "." special characters.

=> [a-z]{3,50}(@)[a-z]{3,50}(.)[a-z]{2,3}


**2.Password:**

-Should be minimum of 8 character.

-Should have atleast 1 capital letter.

-Should have atleast 1 small letter.

-Should have atleast 1 special character from => @ _-


=> [a-zA-Z]{8,15}[@,-,_]


**3.userName:**

-Should have 3 to 20 character.

-Should be all lowercase letters.

-Should have atleast 1 number.

=>[a-z0-9]{3,20}


**4.Mobile No.:**

-Should have a minimum of 10 to 12 digit.

-Should include the "+" special characters.

=>\+\d{10,12}

**5.DateOfBirth:**

-Format:YYYY-MM-DD

=>\d{4}-\d{2}-\d{2}

**8.Name:**

-Should have upper case or lower case.

-length of the name between 3 and 20 characters.

=>[a-zA-Z]{3,20}


**9.Credit Card Number:**

-only digits and is between 13 to 16 characters in length.

=>[0-9]{13,16}


**10.ifscCode**

-The first 4 characters represent the bank code.

-5th character is a 0 and is reserved for future use.

-The last 6 characters represent the branch code .

=>[A-Z]{4}0[A-Z0-9]{6}




