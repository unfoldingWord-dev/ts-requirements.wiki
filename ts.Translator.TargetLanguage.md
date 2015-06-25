A target language is any language *to* which a project ([[ts.Translator.Project]]) is being translated. 

##Interface
* `setReady(ts.Translator.Project p, boolean ready=true)` flags the translation as being complete
* `getTranslation(ts.Translator.Frame f)` returns the translation for the given frame
* `saveTranslation(ts.Translator.Frame f, string text)` saves the translation for the given frame
