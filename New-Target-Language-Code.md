******This page is under construction******

The questionnaire itself will be stored in translationDatabase (tD). It can be retrieved by accessing an endpoint that will return a JSON data with the following structure:

```
[
    {
        "slug": "myquestionslug",
        "group": "10",
        "sort": "10",
        "question": "What do you call your language?",
        "helpText": "",
        "input": "str",
        "required": true
    },
    ...
]
```