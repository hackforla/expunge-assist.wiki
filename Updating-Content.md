This article is meant to help those who are not developers update the text content for the project. 

## Guide
1. To begin, go to the [translation.json file](https://github.com/hackforla/expunge-assist/blob/main/products/statement-generator/public/locales/en/translation.json) on GitHub.
2. Click the pencil icon to start editing.
![update_translation-edit-step](https://user-images.githubusercontent.com/2266545/167044212-cbe4d675-558b-4bf2-a0e7-4635b95e0379.png)
3. Find the text you want to change and edit it.
![update_translation-text-step](https://user-images.githubusercontent.com/2266545/167044248-d337ffe9-73cb-472b-bc0c-5c2510ff3ad6.png)
4. Scroll down and to the commit form. Fill out a meaningful commit title (description is optional). Select "create a new branch".
![update_translation-commit2-step](https://user-images.githubusercontent.com/2266545/167044704-78f12924-2f42-4c95-819c-b8f7223d62ed.png)
5. Propose changes so it may be reviewed.

## Troubleshooting
`json` is a specific file format for data, and has some structure in order to make it readable for the computer. Some notable oopsies that can occur are
* No comma between the different entries.
  - incorrect: 
      ```
      "paragraph1": "blah blah blah"
      "paragraph2": "blah blah blah"
      ```
  - correct: 
      ```
      "paragraph1": "blah blah blah",
      "paragraph2": "blah blah blah"
      ```

* Extra comma at the end of an entry that has nothing after it.
  - incorrect: 
      ```
      {
        "paragraph1": "blah blah blah",
        "paragraph2": "blah blah blah",
      }
      ```
  - correct: 
      ```
      {
        "paragraph1": "blah blah blah",
        "paragraph2": "blah blah blah"
      }
      ```

* Missing quotation marks.
  - incorrect: `"paragraph1": where are my quotes,`
  - correct: `"paragraph1": "there's my quotes",`

* Using quotation marks in an entry without using an escape `\` character.
  - incorrect: `"This sentence has multiple "quotes" inside the entry."`
  - correct: `"This sentence has multiple \"quotes\" inside the entry."`
