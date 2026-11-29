# CMSC426- In-Class Activity 3 Victoria Castagnola

A small Python calculator used to demonstrate Continuous Integration with Jenkins and GitHub webhooks.

## Repository layout

```
calculator.py            Application: add, subtract, multiply, divide
tests/test_calculator.py Unit tests (Python unittest)
build.bat                CI script that Jenkins runs (Windows)
README.md                This file
```

## Requirements

- Python 3.8 or later (no extra packages needed)
- For CI: Jenkins with the Git and GitHub plugins, and Git installed on the Jenkins machine

## Run locally

```
python calculator.py
python -m unittest discover -s tests -v
```

Run both commands from the repository root. All 6 tests should pass.

## Run the CI script locally (Windows)

```
build.bat
echo %errorlevel%
```

`0` means the build passed; `1` means a test or the app failed.

## Jenkins job

- Job name: `Student-CI-Project` (Freestyle project)
- Source Code Management: Git, this repository's URL, branch `*/main`
- Build Triggers: **GitHub hook trigger for GITScm polling**
- Build Steps → Execute Windows batch command: `call build.bat`

## GitHub webhook

- Payload URL: `https://<your-ngrok-address>/github-webhook/` (keep the trailing slash)
- Content type: `application/json`
- Secret: the same value stored in Jenkins as a Secret text credential
- Events: Just the push event
