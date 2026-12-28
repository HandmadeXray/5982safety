# FRC Shop Safety Training
 
Built by Merrill Robotics 5982 to give other FRC teams a starting point, and you are welcome to use it.
 
It is a static website that teaches students shop rules and tool use, quizzes them, and can track mentor sign-offs. No build step, nothing to install.
 
## Set it up for your team
1. Fork this repo, or download it and create a new GitHub repo with `index.html`, `README.md` and the `files/` folder.
2. Change the team name and welcome text (see below).
3. Replace our documents in `files/` with your own, and update the `RESOURCES` list to match.
4. Go to **Settings > Pages**, set Source to **Deploy from a branch**, choose `main` and `/ (root)`, and save.
5. Your site will be live at `https://<username>.github.io/<repo>/` in a minute or two.
 
The included documents reflect our shop and Michigan events. Check them against your own school, sponsor and event rules before using them.
 
## Make it yours
Open `index.html` and edit the top of the `<script>`:
- `CONFIG.team`: your team name.
- `CONFIG.welcomeText`: the message on the Welcome page.
- `CONFIG.passMark`: quiz pass percentage.
- `CONFIG.requireMentor`: `false` by default (quiz only). Set to `true` to require a mentor sign-off and show the Mentor tab.
- `MODULES`: add, remove, or edit tools, rules, and quiz questions.
 
## Notes
- Progress is saved in each browser's localStorage, so it is per device.
- If mentor sign-off is turned on, it is honor-system. Keep an official paper or spreadsheet log too.
- This is a training aid. It does not replace your school's or sponsor's safety rules, hands-on instruction, or mentor supervision.
 
## Resources tab (manual, SDS sheets, links)
Edit the `RESOURCES` list in `index.html`. Upload your PDFs to a `files/` folder in the repo (SDS sheets in `files/sds/`) and make the `url` match the file name, for example `files/sds/cutting-fluid.pdf`. Web links just start with `https://`. If a local file is missing, the site shows a red note under it.

## License
The website code and training text are under the MIT License (see LICENSE).
Third-party materials, including Safety Data Sheets in files/, belong to their
owners and are not covered by this license.
 
## Credits
Made by Merrill Robotics 5982, with help from Claude (Anthropic) and Gemini (Google).
 
