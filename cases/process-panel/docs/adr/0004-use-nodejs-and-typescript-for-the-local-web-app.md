# Use Node.js and TypeScript for the local web app

A single Node.js server written in TypeScript serves the HTML/CSS page and handles requests from a small, framework-free TypeScript client. Node.js is already part of the development workflows the panel targets, and TypeScript lets the server and browser share types for Projects and Runs. A polling list and a stop action need little client-side state, so a small client served by the same server keeps the panel launchable from one terminal command.
