# How to join the AutoSouq repo and commit your work

The repo: https://github.com/AbdullahALAmoudi20/autosouq

## 1. Join (once)
1. Create a GitHub account at https://github.com/signup if you don't have one, then send your **username** to Abdullah.
2. Abdullah sends you an invite. It arrives by email, or appears at https://github.com/notifications.
3. Open the invite and press **Accept invitation**.

## 2. Edit a file and commit it (no software needed, straight from the browser)
1. Open the repo and go to the file you want, for example `app/css/style.css`.
2. Press the pencil icon ✏️ (**Edit this file**).
3. Make your change.
4. Press **Commit changes...**:
   - In **Commit message**, write what you did in one English sentence, for example:
     `Fix the contact form spacing on small phones`.
   - Choose **Commit directly to the main branch**, then **Commit changes**.

Your commit shows in the history under your name with today's date.

> For many files at once: on the repo page press the `.` key on your keyboard. That opens a full editor (github.dev) in the browser.
> From the **Source Control** icon on the left, write the message and press **Commit & Push**.

## 3. If you have the project on your computer (GitHub Desktop)
1. Install https://desktop.github.com and sign in with your account.
2. **File → Clone repository** and choose `autosouq`.
3. Before you start: **Fetch origin**, then **Pull** (so you have the latest version).
4. Make your change, write the message at the bottom left, press **Commit to main**, then **Push origin**.

## Team rules
- **Commit your own work only, from your own account.** Don't put someone else's work under your name, or yours under theirs.
- **Don't change dates or rewrite old history.** GitHub records the real date anyway.
- **Pull before you start**, so you don't overwrite a teammate's work.
- **Never commit `app/includes/secrets.php` or any password or key.**
- After you push, tell Abdullah so he can test it and put it on the live site.

## Suggested task for each member (by role)
| Member | Role | Real task to do and commit |
|---|---|---|
| Ahmed Muaidi | Front-End and Accessibility | Test the site on your phone (menu, car page, checkout), fix any layout problem you find in `app/css/style.css`, and record what you tested in `README.txt` |
| Fadel Al Saif | Admin | Review the admin pages (`app/admin_dashboard.php`, `app/admin_manage.php`). Remove the manager passwords from `README.txt`, because they are public; give them to the doctor privately instead |
| Ali Alshehri | Product and JavaScript | Test comparison, the finance calculator and the cart (`app/js/compare.js`, `app/js/finance.js`). Fix a bug or improve a message, and add the test cases you ran |
| Nasser Alshammari | Database | Already has a commit. Review the new tables, and add `database/README` explaining the migration order |
