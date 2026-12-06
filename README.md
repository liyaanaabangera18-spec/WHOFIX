# WhoFix

## About

WhoFix is a civic-tech prototype for Mumbai residents. It helps you find the office responsible for a local issue, prepare a complaint, and keep track of the updates you receive after filing it.

The project brings ward lookup, complaint drafting, and follow-up into one place. Residents submit their complaints through official channels and can record the acknowledgement number in WhoFix to keep their own timeline.

## Try it locally

Clone the repository and start a local server with Python 3. There are no dependencies to install or build steps to run.

```sh
git clone https://github.com/liyaanaabangera18-spec/WHOFIX.git
cd WHOFIX
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [WhoFix in your browser](http://localhost:8000/WhoFix.html). In **Find Officials**, select **Try Gateway of India** to explore the ward lookup with a sample location.

## What you can do

| Section | What it does |
| --- | --- |
| **Find Officials** | Check a Mumbai PIN code, locate the issue by address, map, coordinates, or device location, and review the suggested office and published ward contacts. |
| **File Complaints** | Save a draft with a description and optional photos, audio, video, or a recorded voice note. Follow the official submission links to file it. |
| **Track Progress** | Record the official acknowledgement number and add follow-up updates to a local timeline. |
| **Ensure Accountability** | Filter saved complaints by ward and review outcomes based on your recorded updates. |
| **Build a Better City** | View recurring issues by ward and download a summary to share with your community. |

## Data and official submission

- Complaint drafts, attachments, and manually entered updates are stored in IndexedDB in the current browser. Clearing site data removes those records.
- Address searches send the entered location to Photon. Device location and voice recording require browser permission.
- Submit complaints through the responsible authority’s official channel. WhoFix links to official resources, including MyBMC and the BMC ward directory. Its dashboard reflects the records stored in your browser.

## Project structure

[WhoFix.html](WhoFix.html) contains the interface, styling, JavaScript, and embedded assets. The app runs in the browser without a backend.
