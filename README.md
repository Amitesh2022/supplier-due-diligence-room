# Supplier Due Diligence Room

## One-sentence benefit

Helps buying teams review supplier risks and follow every action to a clear decision.

## Live demo

[Watch the product demo](docs/demo.webm)

## Screenshots

![Supplier review workspace](docs/screenshot.png)

## Main features

- See supplier reviews and their owners.
- Search by supplier, team or stage.
- Add a new review.
- Mark work as reviewed and approved.
- See high-priority supplier risks quickly.

## Technology used

Angular runs the screens and Spring Boot runs the shared service. The project uses TypeScript and Java.

## Installation instructions

Install Java 21, Maven and Node.js. Run `cd backend && mvn spring-boot:run` in one terminal. Run `npm ci && npm start` in another.

## Commercial licensing/contact

For commercial use or collaboration, contact Amitesh2022 through the GitHub profile.

## Business problem and users

Buying teams need a simple way to follow human-rights, environmental and business risks in supply chains. This product is for procurement, sustainability and legal teams.

## Key workflows

Review suppliers, search for a case, add a new assessment, assign an owner, set a priority and follow the decision to approval.

## Angular highlights

Angular keeps the screens, shared information and updates organised. It supports fast page updates and includes automated checks for the main screen.

## Java backend highlights

The Java service lists, searches, creates and updates supplier reviews. It checks incoming information, returns clear errors and provides a health check.

## Architecture and state flow

The browser calls the Java service. The service checks and saves each supplier review, then returns the latest information to the screen.

## Accessibility and responsive behaviour

The product uses clear headings, labelled controls, keyboard-friendly actions and a layout that changes for smaller screens.

## Verification commands

`npm test -- --watch=false`, `npm run build`, and `cd backend && mvn test package`.

## Project structure

`src` contains the Angular product, `backend` contains the Java service, and `docs` contains the screenshot and demo.

## Tradeoffs

Example supplier information is stored only while the Java service is running. A production version would use secure records and evidence files.

## Roadmap

Add supplier invitations, evidence uploads, risk scoring, approvals and multilingual reports.
