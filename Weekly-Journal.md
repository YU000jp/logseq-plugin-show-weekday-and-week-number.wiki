Provide automation to facilitate retrospectives. Using a weekly journal can help you reflect on your week. New features have been added. Additionally, navigation has been added, making it easier to access previous and next weeks.

Sample:

  ![image](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/assets/111847207/f351430c-be5e-4975-99c9-c6f5ba125a8b)

### How to access "Weekly Journal"

- Click the week number link to open it and generate a page.

  ![image](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/assets/111847207/9d9fa7ce-30f0-4139-b857-30ad59edcef8)

### "Weekly Journal" page title formatting options
  1. yyyy-Www -> 2024-W01
  1. *Quarterly* yyyy/qqq/Www -> 2024/Q1/W01 **
  1. yyyy/Www -> 2024/W01 **
  > **Valid as a hierarchical page title

### How to apply a user template to "Weekly Journal" page

- In Logseq, create a template block under a page as you normally would.
  > Right-click on the bullet point "・" and select "Make a Template" from the context menu.
- In plugin settings, set the template name.
- If there is no content available on the "Weekly Journal" page, a template will be inserted.

  ![image](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/assets/111847207/71b3d421-c09c-41a9-aafc-0277dcdcebf8)

- Inserting [Advanced queries](https://hub.logseq.com/features/av5LyiLi5xS7EFQXy4h4K8/getting-started-with-advanced-queries/8xwSRJNVKFJhGSvJUxs5B2) into the template increases flexibility.
  > Note: It is difficult to calculate the week number, date, day of the week, etc. If you have any good suggestions, we'll accept them in the Discussions. Like "Headline", it is possible to have queries built in when generating a page. One other possible way would be to specify some sort of dynamic variable in the template.
- Include rendering in template
     - [Full house Templates plugin](https://github.com/stdword/logseq13-full-house-plugin) ([How to call day.js function to get ISO week number? #31](https://github.com/stdword/logseq13-full-house-plugin/discussions/31))

---

🆕 New feature:

### Headline

- For each journal, enter a value for the "headline" property and it will be added to the table. Like `headline:: It was a very hot day today.`
- This is a function for summarizing the day. In addition to text, you can also reference, embed, and place images.
  > Note: The table will expand, so be careful. Editing is not possible within the table.

  ![image](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/assets/111847207/560aa50f-32cf-4860-91e8-f26691a6f8e0)

---

🆙 Update feature:

### "This Week" section

![image](https://github.com/user-attachments/assets/8b182590-f525-4839-8657-e7306cff0bd3)

- Enabling the page embed option allows you to view and edit the pages for each day of the week without having to navigate away from the page.
- This is a weekly workspace. Blocks can be dragged from the Weekly Journal or across dates.
> ⚠️Linked References cannot be displayed.

🚧(Under construction)
