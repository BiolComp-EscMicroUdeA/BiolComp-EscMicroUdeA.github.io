# BiolComp group website

Source code of the website of the Computational Biology Research Group (BiolComp-EscMicroUdeA), School of Microbiology, Universidad de Antioquia.

- Live site: https://biolcomp-escmicroudea.github.io
- Built with [Quarto](https://quarto.org) (`.qmd` files = Markdown + HTML) and hosted for free on GitHub Pages.
- Repository: `BiolComp-EscMicroUdeA/BiolComp-EscMicroUdeA.github.io`

## How it works

You edit the `.qmd` files. Quarto converts them into the web pages and saves them in the `docs/` folder. GitHub Pages publishes whatever is in `docs/` on the `main` branch.

**Never edit `docs/` by hand.** It is regenerated every time you run `quarto render`.

## Where to edit what

| To change...                     | Edit this file                                        |
| -------------------------------- | ----------------------------------------------------- |
| Home page text                   | `index.qmd`                                           |
| Research page                    | `research.qmd`                                        |
| Team members (cards)             | `team.qmd` (copy an existing card and change the text) |
| Collaborators (map and cards)    | `collaborations.qmd` (edit the list that starts with `var P=[`) |
| Publications                     | `publications.qmd`                                    |
| Contact information              | `contact.qmd`                                         |
| Menu (navbar) and site title     | `_quarto.yml`                                         |
| Colors and fonts                 | `styles.css`                                          |
| Photos                           | put the file in `images/` and reference it in the page |

## One-time setup (new maintainer)

1. Ask a group owner to add you to the GitHub organization and give you **Write** access to this repository.
2. Install: [Git](https://git-scm.com), [Quarto](https://quarto.org/docs/get-started/), and [VS Code](https://code.visualstudio.com) with the **Quarto** extension.
3. In VS Code, use **View > Command Palette**, choose **Git: Clone**, paste the repository URL and pick a folder. Sign in to GitHub when VS Code asks.
4. Open **Terminal > New Terminal** (PowerShell on Windows). Every command below runs there.

## Update workflow

```bash
git pull                      # get the latest version first
quarto preview                # optional: live preview in the browser
```

Make your edits and save the files. Stop the preview (trash icon in the terminal panel), then:

```bash
quarto render                 # rebuilds docs/
git add .
git commit -m "Describe your change"
git push
```

The live site updates 1 to 2 minutes after the push. Hard-refresh the page if you do not see the change.

## Common tasks

**Add a team member.** In `team.qmd`, copy a full card block (from its opening `<div` to its closing `</div>`), paste it next to the others and change name, role and email. For a photo, put the image in `images/` and add the `<img>` line used by the other cards.

**Add a collaborator.** In `collaborations.qmd`, copy one line of the `var P=[ ... ]` list, change its fields (`n` name, `role`, `inst` institution, `c` country in English, `reg` is `"eu"` or `"la"`, `u` profile link) and keep a comma after every line except the last. The map and counters update by themselves.

**Add a page.** Create `newpage.qmd` with a title between `---` lines, then add it to the `navbar` list in `_quarto.yml`.

## Troubleshooting

- **`git push` is rejected:** run `git pull`, resolve conflicts if Git reports any, then push again.
- **Site did not change:** check that you ran `quarto render` before committing, and that the `docs/` folder is part of the commit.
- **Preview blocks the terminal:** stop it with the trash icon, or open a second terminal.
- **Collaborators map is blank:** it loads data from the internet; check your connection. The cards still work.

## Ownership and access

The repository lives in the organization, not in a personal account. Keep at least two organization owners so the site never depends on one person.
