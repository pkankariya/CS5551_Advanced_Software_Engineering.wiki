# Android Studio Basics

[Android Concepts - Extra Credit](https://github.com/pkankariya/CS5551_Student23_ICP/wiki/ICP_4_Extra_Credit)

### Objective:
Business use case of the ICP is to successfully log into the translation application based on the username and password hard-coded. The application shall allow the user to translate content from one language into another. The user shall also be allowed to successfully logout of the application once the translation activity is complete.

### Project Plan:
An android based application shall be made available launching the "Translate Activity" application. Upon successful login, the user shall be navigated to the translate activity page of the application. The default language of origin is set to "English" and the default language to translate to is set to "Hindi". The user shall be able to change this using the drop down option made available. Once done, the user shall be able to logout of the application.
The credentials to access the application's functionality are:
* Username: test
* Password: asdf

### Development Tools:
Android Studio is going to be the major tool in the development of the application. The coding for the functions shall be done in Java, while the elements and user interface updates shall be made using XML. 
The code shall be drafted in a way to follow the steps as follows.
1. User accesses the application & access the login page.
2. User shall be provide the appropriate credentials to successfully log into the application. The system shall use the Java code to verify the credentials on the back end.
3. Upon success, the user shall be navigated to the Translate Activity page, the layout presented resulting from the corresponding XML file.
4. User shall be able to input text in the field made available.
5. Upon click of the Translate button, the system shall access the TranslateActivity function from the Java code to complete the action.
6. On clicking the Logout button, the system shall access the LogoutActivity function from the Java code to exit the application.

Include the screen shot of the language code list made available and its link in references below.

### Source Code:
Functional coding has been done using Java that helps complete the action upon clicks of different buttons. XML has been used to add the layout of the various elements of the application and their styling.

_**Video link to code execution:**_

[Code execution validation ](https://www.youtube.com/watch?v=Z0IfEVXM-rM)

> _**JAVA CODE**_

_**Login Activity:**_

_**`PART 1:`**_

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Login%20Activity%20Code_Part%201.png)

_**`PART 2:`**_

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Login%20Activity%20Code_Part%202.png)

**_`PART 3:`_**

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Login%20Activity%20Code_Part%203.png)

_**Translate Activity:**_

**_`PART 1:`_**

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Translate%20Activity%20Code_Part%201.png)

**_`PART 2:`_**

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Translate%20Activity%20Code_Part%202.png)

**_`PART 3:`_**

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Translate%20Activity%20Code_Part%203.png)

**_`PART 4:`_**

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Translate%20Activity%20Code_Part%204.png)

**_`PART 5:`_**

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Translate%20Activity%20Code_Part%205.png)

**_`PART 6:`_**

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Translate%20Activity%20Code_Part%206.png)

**_`PART 7:`_**

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Translate%20Activity%20Code_Part%207.png)

**_`PART 8:`_**

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Translate%20Activity%20Code_Part%208.png)

**_`PART 9:`_**

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Translate%20Activity%20Code_Part%209.png)

> _**XML CODE**_

_**Activity Login:**_

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Activity%20Login%20XML%20Code.png)

**_Activity Translate:_**

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Activity%20Translate%20XML%20Code.png)

**_Content Login:_**

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Content%20Login%20XML%20Code.png)

**_Content Translate:_**

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Content%20Translate%20XML%20Code.png)

### Application Access:

_**Access Translate Activity App:**_
User shall be displayed the following page upon the launch of the Translate Activity application.

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Application%20Launch%20Screen.png)

**_Entering Incorrect Credentials:_**
User shall be prompted to enter the correct credentials to successfully log into the application.

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Credential%20Validation_Wrong%20Password.png)

_**Successful Login:**_
User shall be allowed to use the application features when correct credentials are used to successfully login. The default source language is set to English and the language to translate to is set to Hindi.
* Username: _**test**_
* Password: _**asdf**_

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Successful%20Login.png)

### User Input:

_**Initial Input for Default Language Translation:**_
On the Translate Activity page, the user shall have the ability to input content that needs to be translated.

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/User%20Input%201.png)

### User Output:

**_Successful Default Translation:_**
User shall be displayed the output in Hindi for the input provided in English by default.

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Translation%20Complete%201.png)

_**Change Destination Language:**_
User shall be allowed to choose a different language to translate their input.

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Change%20Language%20Translation%20Success.png)

_**Change Content to Translate:**_
User shall be able to input new content to be translated to the new destination language.

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Change%20Content%20Translation%20Success.png)

### Application Logout:
User shall be able to logout successfully upon completion of the activity as and when required using the action button made available.

![](https://github.com/pkankariya/CS5551_Student23_ICP/blob/master/ICP4_PK_9-14-2018/Images/Logout%20Successful.png)

### Reference:
* https://github.com/rjmfff/CS5551_Student46_ICP/wiki/ICP-%234-tutorial
* https://www.w3schools.com/
* https://umkc.app.box.com/s/cpxd3bl0jpseqjyr1y4d68pj4wboakk4 (Language Codes)
* https://developer.android.com/training/basics/firstapp/
* https://www.youtube.com/watch?v=Z0IfEVXM-rM
* https://github.com/pkankariya/CS5551_Student23_ICP/wiki/ICP_4_Extra_Credit
