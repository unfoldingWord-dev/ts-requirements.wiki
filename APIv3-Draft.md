> NOTE: we need to consider moving to using ints rather than strings for the chapter/frame ids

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

You can edit this draft at http://www.jsoneditoronline.org/?id=c78c4900508f31df1f81076c2350c529
```
{
  "chapters": [
    {
      "slug": "01",
      "frames": [
        {
          "slug": "01",
          "items": [
            {
              "ref": "the forth day",
              "text": "The next in the orderly series of days in which God created."
            },
            {
              "ref": "God spoke",
              "text": "God created the sun, mon, and stars by speaking a command."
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

##checkingQuestions (cQ)
Profiles a frame level definition of checkingQuestions
> There can be some redundancy with checkingQuestions so we may separate it into two catalogs like we plan to with translationWords.

`https://api.unfoldingword.org/ts/txt/3/obs/en/cq/catalog.json`

You can edit this draft at http://www.jsoneditoronline.org/?id=82a0479ca6107b2946ad9ff56de4b5c4
```
{
  "chapters": [
    {
      "slug": "01",
      "frames": [
        {
          "slug": "01",
          "items": [
            {
              "q": "the forth day",
              "a": "The next in the orderly series of days in which God created.",
              "ref": [
                "4:1", 
                ...
              ]
            },
            {
              "q": "God spoke",
              "a": "God created the sun, mon, and stars by speaking a command.",
              "ref": [
                "4:1-2",
                "4:1,3",
                "4:1-2,4",
                ...
              ]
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

##translationWords (tW)
Provides a list translationWord definitions.

`https://api.unfoldingword.org/ts/txt/3/obs/en/tw/catalog.json`

You can edit this draft at http://www.jsoneditoronline.org/?id=e67c4a2a672b0da9a33716974076eae4
```
[
  {
    "id": "arkofthecovenant",
    "term": "ark of the covenant, ark of the covenant decrees",
    "def_title": "Definition",
    "def": "These terms refer to a special wooden chest, overlaid with gold, that was constructed for the purpose of holding the two stone tablets on which the Ten Commandments were written.\n\n*   The ark of the covenant also contained Aaron's staff and a jar of manna.\n*   These objects were reminders of God's covenant with his people, the Israelites.\n*   The ark of the covenant was located in the most holy place of the tabernacle, and later, of the temple.\n*   When God desired to speak to Israel through Moses in the tabernacle, God's presence would appear over the ark of the covenant.\n*   The high priest was the only one who could go near the ark of the covenant in the most holy place of the temple, once a year on the Day of Atonement.\n*   The term \"ark of the covenant decrees\" is literally \"ark of the testimony.\" The \"testimony\" refers to the Ten Commandments, which bore witness to God's covenant with his people.",
    "see_also": [
      "covenant",
      "testimony"
    ]
  },
  ...
]
```

##translationWord Assignments (tWa)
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