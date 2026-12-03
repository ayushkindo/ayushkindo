<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="./assets/proof-mobile.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/proof.png">
  <source media="(max-width: 600px)" srcset="./assets/proof-mobile.gif">
  <img src="./assets/proof.gif" width="100%" alt="Ayush Kindo. Two paper strips encode the same seven bytes, AYUSH K. A scanner compares the original and restored patterns, one byte at a time.">
</picture>

I’m Ayush, a BCA student studying AI and Data Science at K.R. Mangalam University. The animation above illustrates a question from my first-semester capstone: **when a backup script says it succeeded, how do I know I can get my file back?**

## One file, round trip

I archived a folder, extracted it into a fresh directory, then ran this check:

```bash
cmp project/docs/notes.txt restored/project/docs/notes.txt && echo "Restore matches original"
```

The message printed. Both copies contained the same bytes. I also gave the script a missing folder and checked that it exited with an error. [Read the terminal runs in Lab 02](https://github.com/ayushkindo/DeveloperPortfolio/blob/main/Lab-02/Lab-02.pdf)

## On my workbench

| Project | What to look for |
| --- | --- |
| [DeveloperPortfolio](https://github.com/ayushkindo/DeveloperPortfolio) | Four lab reports, the Bash scripts that produced my system report and backup, and a [six-page guide](https://github.com/ayushkindo/DeveloperPortfolio/blob/main/Portfolio/Capstone_Report.pdf). |
| [GitHub collaboration and APIs](https://github.com/ayushkindo/cse103-lab-LAB3) | Follow a JSON post from a raw curl response to a readable object and a list of keys with jq. |
| [Learning roadmap](https://github.com/ayushkindo/DeveloperPortfolio/blob/main/Portfolio/learning_roadmap.md) | My next build is a Flask and SQLite task manager that can create, find and complete tasks. |

## Skills

| Area | Tools I use |
| --- | --- |
| Scripting | Bash, Python, Linux |
| Collaboration | Git, GitHub, Markdown |
| Inspecting APIs | curl, jq, Postman |

[Portfolio website](https://ayushkindo.github.io/DeveloperPortfolio/) · [LinkedIn](https://www.linkedin.com/in/ayushkindo)
