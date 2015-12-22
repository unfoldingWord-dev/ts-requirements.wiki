This page contains a draft of future versions of the [translationStudio API](https://door43.org/en/dev/api/translationstudio).

###These drafts are proposals and should not be relied upon in development.

> Values not currently defined are indicated by `[TBD]`

##Catalog
`https://api.unfoldingword.org/ts/txt/3/catalog.json`

You can edit this draft at http://www.jsoneditoronline.org/?id=b6377dd0ce7f9a0fd7cffd1babb7deab
```
{
  "projects": [
    {
      "slug": "gen",
      "sort": 1,
      "category_slugs": [
        "bible-ot"
      ],
      "languages": [
        {
          "name": "English",
          "dir": "ltr",
          "slug": "en",
          "proj_translation": {
            "name": "Genesis",
            "desc": "",
            "category_names": [
              "Bible: OT"
            ]
          },
          "resources": [
            {
              "name": "Unlocked Literal Bible",
              "slug": "ulb",
              "status": {
                "checking_ent": "Wycliffe Associates",
                "checking_lvl": "3",
                "comments": "Original source text.",
                "contributors": "Wycliffe Associates",
                "pub_date": "2015-12-17",
                "src_text": "en",
                "src_ver": "3",
                "ver": "3"
              },
              "catalogs": {
                "src": {
                  "mod": 20151222120130,
                  "link": "https://api.unfoldingword.org/ts/txt/3/gen/en/ulb/source.json"
                },
                "tn": {
                  "mod": 20151222120130,
                  "link": "https://api.unfoldingword.org/ts/txt/3/gen/en/notes.json"
                },
                "cq": {
                  "mod": 20151222120130,
                  "link": "https://api.unfoldingword.org/ts/txt/3/gen/en/questions.json"
                },
                "tw": {
                  "mod": 20151222120130,
                  "link": "https://api.unfoldingword.org/ts/txt/3/bible/en/words.json"
                },
                "twa": {
                  "mod": 20151222120130,
                  "link": "https://api.unfoldingword.org/ts/txt/3/gen/en/word_assignments.json"
                },
                "ta": {
                  "mod": 20151222120130,
                  "link": "https://api.unfoldingword.org/ts/txt/3/gen/en/translation_academy.json"
                }
              }
            },
            ...
          ]
        },
        ...
      ]
    },
    ...
  ]
}
```

##translationNotes (tN)
Provides a frame level definition of translationNotes

`https://api.unfoldingword.org/ts/txt/3/obs/en/tn/catalog.json`
```
{
  chapters:[
    {
      slug:"01"
      frames:[
        {
          slug:"01",
          items:[
            {
              slug:"[TBD]",
              ref:"the forth day",
              text: "The next in the orderly series of days in which God created."
            },
            {
              slug:"[TBD]",
              ref:"God spoke",
              text: "God created the sun, moon, and stars by speaking a command."
            },
            ...
          ]
        },
        {
          slug:"02",
          items:[
             ...
          ]
        }
      ]
    },
    {
      slug:"02",
      frames:[
        ...
      ]
    },
    ...
  ]
}
```

##checkingQuestions (cQ)
Profiles a frame level definition of checkingQuestions
> There can be some redundancy with checkingQuestions so we may separate it into two catalogs like we plan to with translationWords.

`https://api.unfoldingword.org/ts/txt/3/obs/en/cq/catalog.json`
```
{
  chapters: [
    {
      slug: "01"
      frames: [
        {
          slug: "01",
          items: [
            {
              slug:"[TBD]",
              q: "After the flood, did the people fill the earth as God had commanded?",
              a: "No. They gathered together and built a city.",
              ref: [
                "04-01",
                ...
              ]
            },
            {
              slug: "[TBD]",
              q: "How many different languages where there in the world at that time?",
              a: "There was only one language.",
              ref: [
                "04-01",
                ...
              ]
            },
            ...
          ]
        },
        {
          slug: "02",
          items: [
             ...
          ]
        }
      ]
    },
    {
      slug: "02",
      frames: [
        ...
      ]
    },
    ...
  ]
}
```

##translationWords (tW)
Provides a frame level definition of translationWords.
> Note: the actual definitions are supplied elsewhere due to common reuse of terms across projects. This eliminates redundant definitions.

`https://api.unfoldingword.org/ts/txt/3/obs/en/tw/catalog.json`
```
{
  chapters: [
    {
      slug: "01"
      frames: [
        {
          slug: "01",
          items: [
            {
              slug:"[TBD]"
            },
            ...
          ]
        },
        {
          slug: "02",
          items: [
             ...
          ]
        }
      ]
    },
    {
      slug: "02",
      frames: [
        ...
      ]
    },
    ...
  ]
}
```

##Translation Academy (tA)
First we have a list of all the articles
```
{
  "volumes": [
    {
      "id": "vol1",
      "title": "Vol 1",
      "manuals": [
        {
          "id": "translate",
          "title": "Translation Manual",
          "articles": [
            {
              "id": "translate_unknowns",
              "title": "Translate Unknowns",
              "text": "<h2 class=\"sectionedit1\" id=\"translate-unknowns\">\n Translate Unknowns..."
            },
            ...
          ]
        },
        ...
      ]
    },
    ...
  ]
}
```

Then we have a menu hierarchy
```
todo
```