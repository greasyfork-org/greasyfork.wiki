Greasy Fork lets user choose the language they want to browse the site in. The translations are provided by the community. This guide shows you how to contribute translations to Greasy Fork using the [Transifex](https://www.transifex.com) translation editor.

Note that the translations are for the Greasy Fork site itself and not for the individual scripts on the site. Translations of script content can only be done by the script's author.

This is the current status of translations:

![](http://www.transifex.net/projects/p/greasy-fork/resource/enyml-19/chart/image_png)

## Sign up
To help translate Greasy Fork, you need to create an account on Transifex. Visit the [registration page](https://www.transifex.com/signup/open-source/) and follow the steps there to register.

## Transifex documentation
The below text needs a bit of an update but still contains useful info.
For complimentary info, Transifex' own user intro is a good starting point.
[Getting Started as a Translator](https://docs.transifex.com/getting-started-1/translators)

## Become part of the project
After registering, you can join the Greasy Fork project from its [project page](https://www.transifex.com/greasy-fork/greasy-fork/). To receive email updates, for example when a file has changed, click the eye-icon (`Watch project`) in the header.
![Watch project button](https://cloud.githubusercontent.com/assets/5681598/6554911/bfe96502-c660-11e4-9a21-a8c164c0e9a4.png)

The next step depends on whether the language you want to translate to has already been set up.

### The language you want to translate is available
Click the name of the language you want to translate to see the language information page. To be able to translate a language, you must be part of the team for that language. Click `Join team` in the upper right corner of the table with the translation files and confirm the dialog.
![Join the team button](https://cloud.githubusercontent.com/assets/5681598/6554868/55ff7320-c660-11e4-9d3f-eb7ef85700dc.png)
Your request must be confirmed by a team coordinator before you can start translating.

### The language you want to translate is not available
Click `Request language`, then select your language. When selecting for a language, keep in mind that all language names are in English and searching for language codes like `en` doesn't work. After selecting a language, click `Submit` and wait for a team manager to confirm your request. Once you are confirmed, you can start translating.
![Request language button](https://cloud.githubusercontent.com/assets/5681598/6554894/a36580c8-c660-11e4-94a2-f7644a2ae1fd.png)

## Translate
A short introduction on the translator can be found in the [Transifex support portal](https://docs.transifex.com/translation/translating-with-the-web-editor).

## Glossary
The [glossary](https://www.transifex.com/greasy-fork/glossary/) of the project is for phrases or words that have different translations in a language. Add those words to the glossary to keep the translation on Greasy Fork consistent. All words with a glossary entry are highlighted in the original language and the translation is provided to you.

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
An overview on the roles and their permissions can be found in the [Transifex FAQ](http://docs.transifex.com/faq/#transifexs-roles).

### Does the translation editor have keyboard shortcuts?
Shortcuts are listed when clicking on the gear in the editor view, but the most important are:
* TAB - Save translation and go to next string
* Shift + TAB -  Save translation and go to previous string
* Ctrl(or Alt) + Down - Go to next string (without saving)
* Ctrl(or Alt) + Up - Go to previous string (without saving)

### How does reviewing translations work?

If you are the first translator for a language, you are able to review translations. All translations, reviewed or not, are included on Greasy Fork. Because reviewing a translation makes it so that other users cannot change the translation, we ask that you not review them. If someone has a reviewed a translation you would like to change, contact a Team Manager to unreview it..

### Can't save a string with a numeric parameter in plural form?

In the translation box click each of `one`, `few`, `many`, `other` and specify a correct translation for the selected quantity (see [declension](https://wikipedia.org/wiki/Declension#Declension_in_specific_languages)). Then the Save button will be enabled.