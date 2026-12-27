# Warehouse Intelligence System (Angular front end)

A web app for two warehouse tasks: predicting motor failures on conveyors and detecting damaged packages.

This repository contains the **Angular front end**. It calls an ASP.NET Core Web API that uses ML.NET for predictive maintenance and ONNX for image-based damage detection. The API code is not part of this repository.

## Features

- **Motor failure prediction:** enter temperature, vibration, motor speed and operating hours to get a prediction.
- **Package inspection:** upload an image to check the package for damage.
- **Login** with JWT; the token is added to API requests.

## Tech stack

Angular, TypeScript, RxJS, Reactive Forms

## Getting started

Requirements: Node.js, npm and a running instance of the Web API.

1. Install the packages: `npm install`
2. Set the API address (`apiUrl`) in `src/environments/environment.development.ts`
3. Start the app: `npm start`
4. Open `http://localhost:4200`
