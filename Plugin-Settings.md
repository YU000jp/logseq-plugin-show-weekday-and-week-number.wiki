- Week number calculation (across years): select
  > Week numbers differ between like `US format`(America) and `ISO format`(Europe) when transitioning across years. [document](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/wiki/Week-number-format)
  - `US format`
  - `ISO(EU) format` default
  - `Japanese format`⚠️
- **Day of the week**, Select language Localize(:default) or English(:en): select
  - `default` default
  - `en`

## Behind Journal Title

- Day of the week long or short: select
  - `long` default
  - `short`
- Enable week number: toggle
  - `true` default
  - `false`
- Hide the year of week number: toggle [#84](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/issues/84) 🆕
  - `true`
  - `false` default
  > Enabling this setting conceals the year representation in the date format. For instance, 2023-W30 displays as W30. Typically, the notation of week numbers follows the rules based on ISO 8601. The reason for distinguishing the year is that the first week of a year might be included in the last week of the previous year. Only in such cases does it display as 2023-W53.
- Show settings button: toggle
  - `true` default
  - `false`
- Show week number of the year or month (unit): select
  - `Year` default
  - `Month`
- Coloring to the word of Saturday or Sunday: toggle
  - `true` default
  - `false`
- Enable relative time: toggle
  - `true` default
  - `false`
- Enable the day of week: toggle
  - `true` default
  - `false`
- Localize journal title, If the day of the week is included in user date format, localize the day of the week in the date link: toggle [#68](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/issues/68)
  - `true` default
  - `false`
 
## Journal Boundaries

- Enable feature: toggle
  > Show the boundaries of days before and after the day on the single journal page
  - `true` default
  - `false`
- Use also on journals: toggle
  - `true` default
  - `false`
- Use also on Weekly Journal: toggle
  - `true` default
  - `false`
- Show boundaries on bottom: toggle
  - `true`
  - `false` default
- Highlight color (single page): color
  - default-color: `#f59e0b`
- Highlight color (today): color
  - default: `#22c55e`
- If no page found, not create page (before today): toggle
  - `true` default
  - `false`
- Open future page: toggle
  - `true` default
  - `false`
- Show month: toggle
  - `true` default
  - `false`
- Week start (Unset: by the selected format): select
  - `unset`
  - `Sunday`
  - `Monday`
  - `Saturday`
- Show week number (calculate from the date of Monday): toggle
  - `true` default
  - `false`

 ## Weekly Journal
 
- Enable feature: toggle [#65](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/issues/65)
  > Enable the link and function. If there is no content available on a page with a week number like `2023-W25`, a template will be inserted.
  - `true` default
  - `false`
- Page-tags type: select 🆕 [#93](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/issues/93)
  - `yyyy, yyyy/MM, yyyy-Ww, yyyy-Ww` default
  - `yyyy, yyyy-Ww, yyyy-Ww`
  - `yyyy-Ww, yyyy-Ww`
  - `unset`
- Set page tag (Add to tags property): input
  - default: blank
- Template name: input
  - default: blank
- Enable "This Week" section: toggle [#55](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/issues/55)
  - `true` default
  - `false`
- Enable embedding for each journal: toggle
  - `true`
  - `false` default
- Convert the day of the week in the "This Week" section into links.: toggle
  - `true`
  - `false` default
- `This Week` section position: toggle 🆕 [#96](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/issues/96)
  - `top` default
  - `bottom`
