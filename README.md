<a href="https://junionsun.github.io/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/night.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/day.svg">
    <img width="100%" src="assets/day.svg" alt="Junion Sun — Independent developer and founder">
  </picture>
</a>

I build **local-first tools for people who work solo**. I’m exploring how one developer can review the work of several AI agents without reading every conversation.

### What should an agent show when it says “done”?

Take a CSV export. The tests pass, but does the file contain exactly the rows you selected?

<a href="https://junionsun.github.io/#example">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/export-night.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/export-day.svg">
    <img width="100%" src="assets/export-day.svg" alt="Try the interactive CSV example. Change the selected rows and compare them with the exported file.">
  </picture>
</a>

[**Try the example ↗**](https://junionsun.github.io/#example) &nbsp; · &nbsp; [Read the design note](https://junionsun.github.io/#note) &nbsp; · &nbsp; [View source](https://github.com/junionsun/junionsun.github.io)

<details>
<summary>My checklist for reviewing agent work</summary>

- **Inspect the result.** Open one real output and compare it with the request.
- **Reproduce it.** Repeat the steps with different inputs, including an empty selection.
- **Name the gaps.** A three-row example leaves large files and spreadsheet compatibility untested.

</details>
