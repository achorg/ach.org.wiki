The following steps will help you create a **news post** and publish it on the ACH website.

> [!Note]
> These instructions assume you have a cloned copy of the `ach.org` GitHub repository open in your code editor of choice.

## File Structure
In the `ach.org` repo **news posts** live under the `pages/` folder. Inside `pages/`, **news posts** are added inside their corresponding year and month folder. For example, a *post* with date 2026-10-26 will live in `10/` found under `2026/`. All posts for October of 2026 will share the same file location.

<br>
<p align="center">
<img width="365" height="378" alt="Visual Studio Code screenshot of pages directory." src="https://github.com/user-attachments/assets/9b5c03e0-6526-42e1-94a6-5fc32349a61c"/>
<br><span><i>Figure 1. A screenshot of the pages/ directory and content opened in Visual Studio Code</i></span>
</p>
<br>

## Creating a News Post
The easiest and most accurate way to create a new page is to copy and paste a Markdown file from a previous news post into the folder for the month you are working on. This ensures you maintain the same metadata and syntax structure from previous posts in the Markdown file's frontmatter, which is key to avoid deployment issues. 

<br>
<p align="center">
<img width="1025" height="391" alt="News Post example with placeholder metadata content." src="https://github.com/user-attachments/assets/99bcf069-b33d-42f1-99ae-4612aa07ae1a" />
<br><span><i>Figure 2. A screenshot of a News Post example with placeholder metadata content.</i></span>
</p>
<br>

> [!Caution]
> Including frontmatter and following the established structure is vital for the site generator to generate the post's HTML file correctly. Do not stray from established syntax.

> [!Warning]
> Use `***` instead of `---` whenever you want to insert horizontal lines in your posts. Using `---` will indicate 11ty that all the text above those three dashes is part of the file's excerpt feature, and the content will be included in the HTML's head element without any styling. 


## Preparing to Commit
Before committing your **news post** to the `ach.org/` repository, don't forget to test the site locally with your changes. This testing step is essential for troubleshooting. You can see a post preview and confirm the text, images, and any externals display as expected before going live.   

Once you have a live local server, visit the News section on the navigation bar at the top of the home page. Next, click on your **news post**  title (generally, the first one on the list) and verify that everything looks as you intended. If it does, you are ready to publish!

In the example below, I changed the placeholder date `YYYY-MM-DD` from the example Markdown file to `2026-10-05` because the site does not generate posts without a date. 

<br>
<p align="center">
<kbd>
<img width="928" height="676" alt="local-server-check" src="https://github.com/user-attachments/assets/ae12de7e-1c5d-47a2-aeac-f571486e6351"/>
</kbd>
<br><span><i>Figure 3. A screenshot of a news post example locally deployed for testing.</i></span>
</p>
<br>