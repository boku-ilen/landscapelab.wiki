# Translation

## Adding new Text
If you want to make a new UI-text, use the global ``tr("STRING_ID")`` method. First you have to make sure to add the ID and the translations into the translation ``.csv``-File. The language can be changed in the newly designed settings. If you want to change it from code use the global ``TranslationServer``.

## Adding a new language
Just add the shortform (e.g. "de", "en", "ru") to the file, godot will automatically import a ``.translation`` file then. Then you need to go into project settings and open the localize-tab and add the new translation file. 

## Notes
In order to function during runtime, the whole UI has to be reloaded once the Language is changed. 