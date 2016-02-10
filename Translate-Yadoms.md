Translate Yadoms is quite easy. No need to be a developer to add a new language support to Yadoms.

Every Yadoms modules containing displayable messages, has a `locales` folder and in it, a text file by supported language (en.json for English, fr.json for French, etc...).
This text file contains the list of displayable labels for a given language.
Yadoms modules are : Yadoms web client, script interpreters, plugins and widgets.

#How to start
Let's take an example : you want to translate the Yadoms web client (the graphical user interface to use an configure Yadoms) into German :
First open an file explorer, go to your Yadoms executable folder, and enter to the module `locales` folder (`www/locales` for the web client). Here under Windows :

![Step 1](images/Translate_Yadoms/howTo_1.png)


Now copy the en.json file, an rename it using the [[language ISO code (2-letters code, see ISO 639-1 column in this link)|https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes]] to make Yadoms find it. Here, for German, the code is `de`.

![Step 2](images/Translate_Yadoms/howTo_2.png)

![Step 3](images/Translate_Yadoms/howTo_3.png)


Now open the copied file, with a simple text editor, we recommend [[Notepad++|https://notepad-plus-plus.org/fr/]] :

![Step 4](images/Translate_Yadoms/howTo_4.png)


This file is in [[JSON format|https://en.wikipedia.org/wiki/JSON]], composed of pairs of keys (used by Yadoms to retrieve labels) and value. You just have to change the values into your language (don't change the keys, or Yadoms will not be able to retrieve the labels), here highlighted in green :

![Step 5](images/Translate_Yadoms/howTo_5.png)


Once done (sorry for the translation...) :

![Step 6](images/Translate_Yadoms/howTo_6.png)


You can check that JSON format is still valid copying all the file content and pasting on this [[JSON validator|http://jsonlint.com]] :

![Step 7](images/Translate_Yadoms/howTo_7.png)


Once it's OK, save the file, and reload the web client (F5 on your internet browser) to see the result (Depending on the language of your system, it should be necessary to select the German language in the Yadoms dashboard).

#Modules to translate

#How to publish your translation
Some others user are probably interested by your translation, so publish it.

