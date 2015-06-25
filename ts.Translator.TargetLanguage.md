A target language is any language *to* which a project ([[ts.Translator.Project]]) is being translated. 

##Interface
* `setReady(ts.Translator.Project p, boolean ready=true)` flags the translation as being complete
* `getTranslation(ts.Translator.Frame f)` returns the translation for the frame
* `saveTranslation(ts.Translator.Frame f, string text)` saves the translation for the frame
* `getTitleTranslation(ts.Translator.Chapter c)` returns the title translation for the chapter
* `saveTitleTranslation(ts.Translator.Chapter c, string text)` saves the title translation for the chapter
* `getReferenceTranslation(ts.Translator.Chapter c)` returns the reference translation for the chapter
* `saveReferenceTranslation(ts.Translator.Chapter c, string text)` saves the reference translation for the chapter