# Embuni

Embuni is a WhatsApp bot for university past papers. Students message the
bot, pick their university, search by unit code, and get the paper as a PDF
document in the chat. It also answers questions with AI, solves papers with
AI-generated answer booklets, and handles music and lyrics requests.

Supported universities: University of Embu, Meru University of Science and
Technology, Murang'a University of Technology, Chuka University and
Kirinyaga University.

Embuni is a product of SadeNet and Vinnie Digital Hub.

## Before you deploy

You need a session ID for your own WhatsApp number.

1. Go to https://sila-md.cv and open the Connect section.
2. Pair with a pairing code or scan the QR code:
   WhatsApp, Settings, Linked Devices, Link a Device.
3. Your session ID is sent to your own WhatsApp number. Treat it like a
   password and never share it.

One session ID runs in one place only. Running the same session ID in two
deployments disconnects both.

## Deploy on SadeNet (recommended)

SadeNet is prepaid hosting priced in shillings, paid by the hour with
M-Pesa. New accounts start with a free trial.

1. Create a SadeNet account at https://panel.sadenet.tech
2. Deploy this repository from the panel, or use the Deploy to SadeNet
   button for this repo.
3. Set `SESSION_ID` to the session ID you received on WhatsApp.
4. Deploy, wait for the app to show as running, then message your number
   from another phone and search for a paper, for example `CCS 101`.

## Deploy on Render

1. Fork this repository.
2. In Render, create a new Web Service from your fork. The included
   `render.yaml` sets the build and start commands.
3. Add an environment variable `SESSION_ID` with your session ID.
4. Deploy and test from another phone.

Free instances sleep when idle and the bot will not reply while asleep.

## Deploy on Heroku

1. Fork this repository.
2. Create a Heroku app and connect it to your fork, or use the deploy
   button flow with `app.json`.
3. Under Settings, Config Vars, add `SESSION_ID` with your session ID.
4. Deploy the main branch and make sure the web dyno is on.
5. Test from another phone.

## How it works

This repository is the loader only. On start it downloads the current
Embuni release, verifies its checksum, installs dependencies on first run,
and starts the bot with your session. Updates arrive automatically on
restart, and your session is preserved across updates.

## Support

Built and maintained by Vinnie Digital Hub, hosted on SadeNet.
