# What you do

## UptimeWatch (SkillMe, same repo for all weeks)
If you already pushed earlier weeks, copy these files into that repo and compare before replacing.
Update the badge URLs in README.md if your repo name is not `uptimewatch`.

Week 1 (at least 4 commits):
    git init -b main
    git add .gitignore requirements.txt && git commit -m "Add project setup"
    git add sites.txt && git commit -m "Add site list"
    git add check.py && git commit -m "Add uptime checker"
    git add README.md results/.gitkeep && git commit -m "Add README"
Week 2:
    git add Dockerfile .dockerignore && git commit -m "Dockerize checker"
Week 3:
    git add tests pytest.ini requirements-dev.txt && git commit -m "Add tests"
    git add .github && git commit -m "Add CI and monitor workflows"

Then create the GitHub repo, add it as origin and push.
These are the final (Week 3) versions of check.py and README.md, so they already include
Week 2 and 3 features. Push each week's commits before posting about that week.
In GitHub: Actions > Monitor > Run workflow. If the push step is refused, check
Settings > Actions > General > Workflow permissions and any branch protection.
After the bot commits, run `git pull` before your next push.

## AWS website
Follow aws-website/README.md, using its own separate GitHub repo.

## LinkedIn
Post only after that task runs on your side. Replace [repo link], attach your
screenshots or demo video, select the real SkillMe page when typing @, then
submit the post link on the dashboard.
