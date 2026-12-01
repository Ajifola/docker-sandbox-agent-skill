\# Acme Demo – Docker Sandbox Agent Skill



\## Project Overview



This project demonstrates how to package a custom AI agent skill using Docker Sandbox and Codex.



The skill helps an AI agent update a project's `CHANGELOG.md` file while following predefined formatting rules.



\## What the Skill Does



The `changelog-entry` skill instructs the agent to:



1\. Find the relevant Acme ticket ID.

2\. Check the `CHANGELOG.md` file.

3\. Locate the `Unreleased` section.

4\. Add the entry under the correct subsection.

5\. Follow the team's changelog formatting rules.



The skill never invents a ticket ID.



\## Technologies Used



\- Docker Desktop

\- Docker Buildx

\- Docker Sandbox

\- OpenAI Codex

\- PowerShell

\- Markdown

\- YAML



\## Project Structure



```text

acme-demo/

├── CHANGELOG.md

├── README.md

└── acme-skills/

\&#x20;   ├── acme-skills.yaml

\&#x20;   ├── acme-skills.dockerfile

\&#x20;   ├── context.md

\&#x20;   └── skills/

\&#x20;       └── changelog-entry/

\&#x20;           ├── SKILL.md

\&#x20;           └── references/

\&#x20;               └── format.md

```



\## Building the Docker Kit



Run this command from the project directory:



```powershell

docker buildx build -f acme-skills/acme-skills.yaml -t acme-skills:dev acme-skills/

```



\## Running the Sandbox



```powershell

sbx run docker/sbx-kit-codex:0.155.1 --name acme-codex-fixed --kit ./acme-skills

```



\## Testing the Skill



The skill was tested by asking Codex to add this changelog entry:



```text

Update CHANGELOG.md with a Fixed entry for ticket ACME-412.



Use the changelog-entry skill and follow its reference format.



The change is: Stop retrying API requests after five attempts.

```



Expected output:



```markdown

\\- Stop retrying API requests after five attempts. (\\\[ACME-412](https://tracker.acme.example.com/ACME-412))

```



The generated entry was verified in `CHANGELOG.md`.



\## Learning Outcome



This project demonstrates how to:



\- Package reusable AI agent skills.

\- Configure Docker Sandbox kits.

\- Provide instructions and context to an AI agent.

\- Use Codex to interact with project files.

\- Test and verify an automated file modification.



\## Important Note



The ticket URL uses an example domain. Replace it with your organization's actual issue tracker URL when adapting this project for real use.

