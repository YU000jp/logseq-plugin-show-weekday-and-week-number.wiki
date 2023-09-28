- Week number format: select
  > Week numbers differ between like `US format`(America) and `ISO format`(Europe) when transitioning across years. [document](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/wiki/Week-number-format)
  - `US format`
  - `ISO(EU) format` default
  - `Japanese format`
- ~~**Journal title**, Alignment of journal page title: select~~ delete🆙
  - ~~`left` default~~
  - ~~`space-around`~~
- **Day of the week**, Select language Localize(:default) or English(:en): select
  - `default` default
  - `en`

## Behind journal title

- Enable the day of week: toggle
  - `true` default
  - `false`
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
- Show week number of the year or month (unit): select
  - `Year` default
  - `Month`
- Coloring to the word of Saturday or Sunday: toggle
  - `true` default
  - `false`

## Behind journal title ~~/ Localize journal link~~

- Enable relative time: toggle
  - `true` default
  - `false`
 
## Journal boundaries

- Enable feature: toggle
  > Show the boundaries of days before and after the day on the single journal page
  - `true` default
  - `false`
- Use also on journals: toggle
  - `true` default
  - `false`
- If no page found, create the journal page: toggle
  - `true`
  - `false` default

 ## Weekly Journal
 
- Enable feature: toggle [#65](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/issues/65)
  > Enable the link and function. If there is no content available on a page with a week number like `2023-W25`, a template will be inserted.
  - `true` default
  - `false`
- Template name: input
  - default: blank
- Set page tag (Add to tags property): input
  - default: blank
- Enable "This Week" section: toggle [#55](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/issues/55)
  - `true` default
  - `false`
- Convert the day of the week in the "This Week" section into links.: toggle
  - `true`
  - `false` default
- Weekly Journal, `This Week` section position 🆕 [#96](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/issues/96)
  - `top` default
  - `bottom`
- Weekly Journal, Page-tags type 🆕 [#93](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/issues/93)
- `yyyy, yyyy/MM, yyyy-Ww, yyyy-Ww` default
- `yyyy, yyyy-Ww, yyyy-Ww`
- `yyyy-Ww, yyyy-Ww`
- `unset`

## Localize journal title 🆙

- If the day of the week is included in user date format, localize the day of the week in the date link: toggle [#68](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/issues/68)
  - `true` default
  - `false`

### ~~Localize journal link~~

> delete🆙 (split to [Flex date format plugin](https://github.com/YU000jp/logseq-plugin-flex-date-format))

- ~~If the day of the week is included in user date format, localize the day of the week in the date link: toggle [#68](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/issues/68)~~
  - ~~`true` default~~
  - ~~`false`~~
- ~~If the day of the week is not included in user date format, add the localized day of the week to the date link: toggle [#68](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/issues/68)~~
  - ~~`true` default~~
  - ~~`false`~~
 
### ~~Journal title~~

- ~~If user date format is yyyy/mm/dd, Enable hierarchy link (split to 3 journal link) on single journal page: toggle [#77](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/issues/77)~~
  - ~~`true` default~~
  - ~~`false`~~
  > delete🆙 (split to [Page-tags and Hierarchy plugin](https://github.com/YU000jp/logseq-page-tags-and-hierarchy#show-hierarchy-links-to-page-title-22-))
