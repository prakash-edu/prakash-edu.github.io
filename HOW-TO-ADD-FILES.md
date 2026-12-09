# How to add files to your website

Everything is done on github.com in your browser. No software to install.

## Add a new PDF (lecture slides, tutorial or lab sheet)

**Step 1: Upload the file**

1. Go to your repository: https://github.com/prakash-edu/prakash-edu.github.io
2. Open the folder `files`, then the right sub-folder:
   - `lectures` for lecture slides
   - `tutorials` for tutorials
   - `labs` for lab sheets
3. Click **Add file → Upload files**, drag your PDF in, and click **Commit changes**.

Tip: use simple file names without spaces, e.g. `cs101-week03.pdf`.

**Step 2: Add it to the list**

1. Open the folder `_data` and click the matching list: `lectures.yml`, `tutorials.yml` or `labs.yml`.
2. Click the pencil icon (Edit).
3. At the bottom, add a block like this (keep the same spacing, two spaces before `title`, `file`, `date`):

```yaml
- course: "CS101 · Introduction to Programming"
  title: "Week 3: Loops"
  file: "cs101-week03.pdf"
  date: 2027-01-26
```

4. Click **Commit changes**.

Your website updates by itself within about 1–2 minutes.

### Handy extras

- **No file yet?** Leave out the `file:` line and students will see "Coming soon".
- **File too big (over 25 MB) or a PowerPoint on Google Drive / OneDrive?** Put the full web link in `file:` instead, e.g. `file: "https://drive.google.com/..."`.
- **Add a note** with an extra line: `note: "Solutions posted after class"`.
- **New course?** Just type a new name after `course:`. It gets its own heading automatically.
- **Remove an item:** delete its block from the list (and the PDF from the folder if you like).

## Change your name, institution or contact details

Edit `_config.yml` and change the text inside the quotes.

## Change the "About me" text and course list

Edit `index.md`. Replace the text in square brackets with your own.

## If something looks broken

Usually it is the spacing in a `.yml` list. Each block starts with `- course:` and the lines below it start with exactly two spaces. Check the **Actions** tab on GitHub: a red ✗ means the last change has a mistake; fixing the list will turn it green again.
