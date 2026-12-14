# QuizNest - Online Quiz Application

A full-stack FSD lab project built with React.js, Node.js, Express.js, and local JSON file storage. No MySQL or MongoDB installation is required.

## Features
- Students can enter their name, choose an available multiple-choice quiz, answer questions, and submit responses.
- Results and percentages are calculated automatically and displayed immediately.
- Administrators can create quizzes, set a duration, add questions, enter four options, and select the correct answer.
- A countdown timer automatically submits a quiz when time expires.
- Administrators can view student attempts, scores, percentages, and submission times.
- Quiz definitions and result records are saved in `server/data/store.json`.

## Requirements
- Node.js LTS (includes npm)
- Visual Studio Code (recommended)
- Internet connection for the first package installation

## Run on Windows
Open the extracted `OnlineQuizApplication` folder in Visual Studio Code. Open two terminals. If PowerShell blocks `npm`, use `npm.cmd`.

### Terminal 1 - Backend
```powershell
cd server
npm.cmd install
npm.cmd run dev
```
Backend: http://localhost:5000

### Terminal 2 - Frontend
```powershell
cd client
npm.cmd install
npm.cmd run dev
```
Website: http://localhost:5173

## Demonstration
1. Open the website and select **Administrator**.
2. Enter a quiz title and duration.
3. Add at least one question, four answer options, and select the correct answer.
4. Click **Create quiz**.
5. Select **Student Portal**, enter a student name, and start the quiz.
6. Answer the questions and submit. The score appears immediately.
7. Return to **Administrator** to view the saved attempt.

## JSON storage
Data is stored in `server/data/store.json`. Back up this file to preserve quizzes and results. This is a local educational prototype without user authentication or high-stakes quiz security.
