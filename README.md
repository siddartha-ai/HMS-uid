# Hospital Management System (HMS)

A desktop interface for a hospital and patient-services app, built with Electron, HTML, CSS and JavaScript as a user interface design (UID) project.

## Screens

| Area | Pages |
|---|---|
| Finding care | Find doctors, doctor details, find hospitals, more hospitals |
| Appointments | Book an appointment, with form validation |
| Pharmacy and labs | Buy medicines, with a shopping cart; lab tests |
| Specialities | Heart, kidney, bone and thyroid, loaded from JSON |
| Accounts | Register and sign in (demo only) |

## Getting started

Requires [Node.js](https://nodejs.org) 18 or later.

```bash
git clone https://github.com/siddartha-ai/HMS-uid.git
cd HMS-uid
npm install
npm start
```

The download is large (over 100 MB) because the repository includes full-size images and video.

## Project structure

```
main.js, preload.js   Electron entry points
src/main/             Window creation and app lifecycle
src/preload/          Preload script
src/pages/            One HTML file per screen
src/renderer/         JavaScript for each screen
assets/               Styles, images, icons, videos and libraries
data/                 JSON data for products and specialities
```

The window runs with `contextIsolation` and `sandbox` on and `nodeIntegration` off.

## Limitations

This is a front-end prototype with no backend or database. Registration and sign-in are for demonstration only and are not secure, so do not enter a real password or medical details.
