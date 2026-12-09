# Team project
Our project name: Car rating app. (Potentially Carate)

## What this is


Car rating app

A simple car ratings app where you add a car and a rating from 1 to 10. 
It also creates a table with the cars and the ratings which are put by the user.


## How to run it

### With Docker

You need Docker. Our image is on Docker Hub as `maruskinshere/team-16:v1`.

```bash
docker run -d --name things -p 8080:8000 maruskinshere/team-16:v1
```

Then open http://localhost:8080. Stop it with `docker stop things`, remove it with `docker rm things`.

Or build it yourself from this repository: `docker build -t things:dev .`

### Without Docker

You need Python 3.10 or newer.

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Then open http://127.0.0.1:8000 in your browser. Stop it with `Ctrl+C`.

The entries are kept in memory: after a restart the list is empty again.

## Team

<!-- One row per person: GitHub username and what you mainly take care of.
No real names: this repository is public. -->

| GitHub | Role |
|S3MXL|Pull Request Review, Branch Merge, README Changes|
|sshieru|Python Programming, Pull Request Review|
|maruskinshere|Changes to README, Changelog, Pull Request Review|
## How we work

<!-- How your team uses Git. For example:
- one branch per issue, named after it: `12-add-glossary`
- every pull request needs one approval from another team member
- the author merges after the approval
- every pull request adds a line to CHANGELOG.md
-->

## Sources

<!-- One entry per source, added on the day you use it:
- 2026-11-05: <title or link>, used for <what>
-->

## Use of AI

AI helped us to change the code in the template to adapt the app to our idea

- 2026-12-09: sshieru, Claude, used for a first version of docs/container.md and the Docker part of "How to run it" in README.md, checked by reading it against our Dockerfile and running the docker command from the README
