# Writing Guides
---

1. The sections of a guide must end with a horizontal rule, separated from other text by a newline before and after. <br>
Remember to include a newline after the last horizontal rule in the file to ensure that the final section is rendered.
> `\n`  <br>
> `---` <br>
> `\n`

<br>

2. The scenario guide should be titled using a header 1, `#`, and sections should be titled using a header 2, `##`.
> `# Title Section`   <br>
> `\n`                <br>
> `---`               <br>
> `\n`                <br>
> `## Section header` <br>
> `\n`

<br>

3. The title section can either just display the scenario title or also have content of its own. Content in the title section should be limited to general information about the scenario.
> `# Title Section`    <br>
> `\n`                 <br>
> `[Optional content]` <br>
> `\n`                 <br>
> `---`                <br>
> `\n` 

<br>

4. The subsections of a section can be made collapsible by using an HTML header 2 with the class `colH3`. This will make all subsections in the section collapsible. Subsections must be titled using a header 3, `###`. Content may be displayed under the section before the collapsible subsections.
> `<h2 class="colH3"> Section header </h2>` <br>
> `\n`                                      <br>
> `[Optional section content]`              <br>
> `### Subsection header`                   <br>
> `\n`                                      <br>
> `[Subsection content]`                    <br>
> `\n`                                      <br>
> `---`                                     <br>
> `\n`

<br>

5. Section content can contain any markdown as long as it does not interfere with the section and subsection headers or the horizontal rules.

<br>

---

The following example shows the format that will be properly rendered by EDURange, with blank lines shown.

<br>

> `# Scenario Title Section`           <br>
> `\n`                                 <br>
> `[Optional title section content]`   <br>
> `\n`                                 <br>
> `---`                                <br>
> `\n`                                 <br>
> `## Section 1`                       <br>
> `\n`                                 <br>
> `[Optional section 1 content]`       <br>
> `\n`                                 <br>
> `### Subsection 1.1`                 <br>
> `\n`                                 <br>
> `[Subsection 1.1 content]`           <br>
> `\n`                                 <br>
> `---`                                <br>
> `\n`                                 <br>
> `<h2 class="colH3"> Section 2 </h2>` <br>
> `\n`                                 <br>
> `[Optional section 2 content]`       <br>
> `\n`                                 <br>
> `### Collapsible subsection 2.1`     <br>
> `\n`                                 <br>
> `[subsection 2.1 content]`           <br>
> `\n`                                 <br>
> `---`                                <br>
> `\n`                                 <br>
> `## Section 3`                       <br>
> `\n`                                 <br>
> `[Section 3 content]`                <br>
> `\n`                                 <br>
> `---`                                <br>
> `\n`

---
