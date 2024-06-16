Provide automation to facilitate retrospectives. Using a weekly journal can help you reflect on your week. New features have been added. Additionally, navigation has been added, making it easier to access previous and next weeks.

Sample:

  ![image](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/assets/111847207/f351430c-be5e-4975-99c9-c6f5ba125a8b)

How to access the Weekly Journal:

  ![image](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/assets/111847207/9d9fa7ce-30f0-4139-b857-30ad59edcef8)

- Click the week number link to open it and generate a page. If there is no content available on a page with a week number like `[[2023-W25]]`, a template will be inserted. In plugin settings, set the template name.

- "Weekly Journal" page title formatting options
  1. yyyy-Www -> 2024-W01
  1. *Quarterly* yyyy/qqq/Www -> 2024/Q1/W01 **
  1. yyyy/Www -> 2024/W01 **
  > **Valid as a hierarchical page title

### "This Week" section

- It is a link to access the dates of that week, but if you nest it, it will be valid as a reference. Also worth noting is that tooltips appear on hover.
- This can be changed in the plugin settings and there are several patterns available. There are options to display the day of the week or a day of the week link, as well as an option to place an embed instead of a date link.
- When open the section block itself in the sidebar, you'll see simple mini-journals.

  ![image](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/assets/111847207/a8aaebb9-bfaf-4c0e-8978-1a0724c760df)

- By expanding the page embed at the bottom right of the screen, you can edit and view each journal without moving pages. This is a different option than Open in Sidebar.

  ![image](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/assets/111847207/c29acade-57f2-4e2a-9c52-8fc3ff79ecbb)

New feature:

### Headline

- For each journal, enter a value for the "headline" property and it will be added to the table. Like `headline:: It was a very hot day today.`
- This is a function for summarizing the day. In addition to text, you can also reference, embed, and place images.
  > Note: The table will expand, so be careful. Editing is not possible within the table.

  ![image](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/assets/111847207/560aa50f-32cf-4860-91e8-f26691a6f8e0)
