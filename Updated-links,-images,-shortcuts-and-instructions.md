Greasy Fork lets user choose the language they want to browse the site in. The translations are provided by the community. This guide shows you how to contribute translations to Greasy Fork using the [Transifex](https://www.transifex.com) translation editor.

Note that the translations are for the Greasy Fork site itself and not for the individual scripts on the site. Translations of script content can only be done by the script's author.

## Sign up
To help translate Greasy Fork, you need to create an account on Transifex. Visit the [registration page](https://app.transifex.com/signup/open-source/) and follow the steps there to register.

## Transifex documentation
The below text needs a bit of an update but still contains useful info.
For complimentary info, Transifex's own user intro is a good starting point.
[Getting Started as a Translator](https://help.transifex.com/articles/6248698-getting-started-as-a-translator)

## Become part of the project
After registering, you can join the Greasy Fork project from its [project page](https://explore.transifex.com/greasy-fork/greasy-fork/). To receive email updates, for example when a file has changed, click the eye-icon (`Watch project`) in the header.
![Watch project button](https://github.com/user-attachments/assets/d41b5e56-7fe3-484a-a143-6617696985c5)

The next step depends on whether the language you want to translate to has already been set up.

### The language you want to translate is available
Click `View resource` button of the language you want to translate to see the language information page. To be able to translate a language, you must be part of the team for that language. Click on tree-dots, then in dropdown menu click `Join team` in the upper right corner of the table with the translation files and click `Join`.
![Join the team button](https://github.com/user-attachments/assets/6ec52ba0-df5a-4046-9c96-37a4fd886964)
Your request must be confirmed by a team coordinator before you can start translating.

### The language you want to translate is not available
Click `Languages`, click `Request language`, then select your language. When selecting for a language, keep in mind that all language names are in English and searching for language codes like `en` doesn't work. After selecting a language, click `Request` and wait for a team manager to confirm your request. Once you are confirmed, you can start translating.
![Request language button](https://github.com/user-attachments/assets/c0f213dc-ce59-4adb-b2bb-392137eadcaa)



## Translate
A short introduction on the translator can be found in the [Transifex Help Center](https://help.transifex.com/articles/6318216-translating-with-the-web-editor).

## Glossary
The [glossary](https://app.transifex.com/greasy-fork/glossary/) of the project is for phrases or words that have different translations in a language. Add those words to the glossary to keep the translation on Greasy Fork consistent. All words with a glossary entry are highlighted in the original language and the translation is provided to you.

## Making the changes on Greasy Fork
Translations should be made live on Greasy Fork within a few days. New translations must reach a minimum level before being put live. If your changes aren't being made live, file a GitHub issue or e-mail jason.barnabe@gmail.com.

## Translations outside of Greasy Fork
Greasy Fork uses libraries for certain things that have their own translation projects. You may wish to contribute to these projects as well, if translations are missing in them:
* [rails-i18n](https://github.com/svenfuchs/rails-i18n) - general translations for the framework Greasy Fork runs on
* [devise-i18n](https://github.com/tigrish/devise-i18n) - translations for things dealing with users (login, registration, etc.)
* [will-paginate-i18n](https://github.com/tigrish/will-paginate-i18n) - translations for pagination (1/2/3/next/previous links)

## FAQ
### How do I translate more than one language?
Transifex doesn't let you create a join request for more than one team. If you want to translate more than one language, file a GitHub issue or contact jason.barnabe@gmail.com with your request.

### What are the roles and what are they allowed to do?
An overview on the roles and their permissions can be found in the [Transifex Help Center](https://help.transifex.com/articles/6223416-understanding-user-roles).

### Does the translation editor have keyboard shortcuts?
Shortcuts are listed when clicking on tree-dots, then `Keyboard Shortcuts` in the editor view, but the most important are:
* <kbd>TAB</kbd> or <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>&#8595;</kbd> - Save translation and go to next string
* <kbd>Shift</kbd> + <kbd>TAB</kbd> or <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>&#8593;</kbd> - Save translation and select the previous string
* <kbd>Ctrl</kbd> + <kbd>&#8595;</kbd> or <kbd>Alt</kbd> + <kbd>&#8595;</kbd> - Select the next string (without saving)
* <kbd>Ctrl</kbd> + <kbd>&#8593;</kbd> or <kbd>Alt</kbd> + <kbd>&#8593;</kbd> - Select the previous string (without saving)

### How does reviewing translations work?

If you are the first translator for a language, you are able to review translations. All translations, reviewed or not, are included on Greasy Fork. Because reviewing a translation makes it so that other users cannot change the translation, we ask that you not review them. If someone has a reviewed a translation you would like to change, contact a Team Manager to unreview it..

### Can't save a string with a numeric parameter in plural form?

In the translation box click each of `one`, `few`, `many`, `other` and specify a correct translation for the selected quantity (see [declension](https://wikipedia.org/wiki/Declension#Declension_in_specific_languages)). Then the Save button will be enabled.