******This page is under construction******

This page describes the processes around creating a new target language code in translationStudio. For an overview of the entire process please see the [Google Doc](https://docs.google.com/document/d/139IdvveCE2-zjal9smsJAt4GUA1HhavFfZRJ32u5IE4).

## Questionnaire API
When a new target language code is required users must first complete a questionnaire. The purpose of this questionnaire is twofold:

* avoid needlessly creating new target language codes by suggesting to the user existing language codes
* collect the information necessary for correctly identifying the represented target language.

The questionnaire itself will be available on the server via an api.

###Endpoint
`http://td.unfoldingword.org/api/new-language-questions/`

Sample data:
```
{
    "meta": {
        "order": [
            [1, 2, 3],
            [4, 6, 12],
            ...
        ]
    },
    "data": [
        {
            "id": 1,
            "question": "What do you call your language?",
            "helpText": "",
            "input": "str",
            "required": true,
            "query": ""
        },
        ...
    ]
```

### Field descriptions

- `meta` - non-data info
   - `order` - question `id`s sorted in the way it should be displayed
- `data` - collection of questions to be displayed
   - `id` - DB primary key according to translationDatabase
   - `question` - Question string
   - `helpText` - Info that may be helpful to user (optional)
   - `input` - Type of user input interface
   - `required` - Indicate whether user can skip this question
   - `query` - DB command to execute based on user's answer (optional)

## Language Code Generation
If a user completes the questionnaire without identifying the target language then a new *temporary* target language code will be generated for them. These language codes will use the `qaa` prefix followed by the private use code `x` e.g. `qaa-x-`. After the `x` we will add the unique code to represent the target language.

The algorithm for generating the language code is as follows:

1. Retrieve the device id (UUID for mobile devices, MAC address for PC's)
2. Retrieve the current system time in milliseconds
3. Concat the device id with the current time
4. calculate the `sha1` value from of the previous step. (Note: the result is alphanumeric)
5. take the first 6 characters of the `sha1` value to be used in the temporary target language code.
6. concat the code prefix and private use code with the generated language code and make the entire string lowercase e.g. `qaa-x-[6 character code]`

Example
```
device = "c48267e3-a035-4e0b-a634-4803cfe300af";
time = 1457372113338;
concatedString = device + time;
hash = sha1(concatedString);
code = hash.subString(0, 6);
newTargetLanguageCode = "qaa-x-" + code.toLowerCase();
print newTargetLanguageCode;
$ "qaa-x-47eaa8"
```

###Algorithm Background
One constraint of new target language codes is they must be unique. In order to provide sufficiently unique codes we must use 6 characters in the private portion of the IETF code. Without going into the math, a 6 character code has less than 0.1% chance of encountering duplicate language codes. A 5 character code has greater than 1% chance. And a 4 character code has a 30% chance of encountering duplicates.

Using a 6 character code will allow the generation of statistically unique target language codes.