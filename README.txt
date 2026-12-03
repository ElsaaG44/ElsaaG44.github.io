MOONLIT PORTFOLIO STARTER

Files:
- index.html : page content and project cards
- style.css  : colors, moon, stars, layout and responsive styling

EDITING:
1. Open index.html in a text editor (VS Code is recommended).
2. Search for the text you want to change (name, intro, project title, descriptions, links).
3. To add a project, copy one complete <article class="project-card"> ... </article> block
   inside <div class="project-grid">, then update its title, description, tags, status and link.
4. Update LinkedIn and GitHub links near the Contact section.
5. Save and push/commit the changed files to GitHub.

PUBLISH:
Create a public repository named USERNAME.github.io, upload index.html and style.css
to the repository root, then open Settings > Pages > Deploy from a branch > main > /(root) > Save.
Replace USERNAME with your GitHub username.


PROJECT DETAIL PAGES:
Each project card on index.html opens a page inside the /projects folder:
- projects/big-mart.html
- projects/sales-profitability.html
- projects/clustering.html

To add another project:
1. Duplicate one project detail HTML file in the projects folder and rename it.
2. Edit its title, overview, sections, and sidebar information.
3. In index.html, duplicate one <article class="project-card"> block.
4. Update the card text and set its link to projects/your-new-project.html.
5. Commit the changes to GitHub.


PROJECT LINKS & SCREENSHOTS:
- Big Mart detail page now includes a button to the GitHub repository.
- Sales & Profitability detail page includes a button to the interactive Tableau dashboard.
- Screenshot areas are prepared as placeholders. To add your own images, create a folder named `assets` in the portfolio root and place these files inside it:
  * assets/big-mart-eda.png
  * assets/big-mart-model.png
  * assets/big-mart-results.png
  * assets/tableau-dashboard.png
- Then replace each matching preview-placeholder block in the project HTML with an image, for example:
  <img class="project-screenshot" src="../assets/big-mart-eda.png" alt="Big Mart EDA screenshot">
- Add this CSS rule if needed: .project-screenshot { width:100%; border-radius:14px; border:1px solid var(--line); }


Added: Project 3 — Google Ads ETL Pipeline (Pentaho).
The project presentation PDF is stored in assets/google-ads-etl-presentation.pdf and embedded on projects/google-ads-etl.html.
Project 4 — Multi-Source Data Mining & Clustering remains marked In Progress.
