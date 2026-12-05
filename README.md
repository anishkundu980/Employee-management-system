# Employee-Management-System

A simple and interactive Employee Management System built using **React.js** that allows users to manage employee records through a user-friendly interface. The application uses **Browser Local Storage** to keep employee data in the browser.

## 🚀 Features

- **Add Employees:** Add new employee records with the required details.
- **View Employees:** Display employee information in an organized interface.
- **Update Records:** Edit existing employee details.
- **Delete Employees:** Remove employee records when they are no longer needed.
- **Local Storage:** Automatically preserve data in the browser, even after refreshing the page.
- **Responsive UI:** Simple and intuitive user interface for easy navigation.

## 🛠️ Tech Stack

- **React.js** – Building the user interface and reusable components.
- **JavaScript (ES6+)** – Application logic and functionality.
- **HTML5** – Structuring the application.
- **CSS3 / Tailwind CSS** – Styling and layout *(mention only what you used)*.
- **Browser Local Storage** – Storing employee data locally.

## ⚙️ Run the Project on Your Computer

### Requirements

Install these before starting:

- **Node.js (LTS):** Download and install it from [nodejs.org](https://nodejs.org/). npm is included with Node.js.
- **Git:** Install it from [git-scm.com](https://git-scm.com/) if you want to clone the repository using the commands below. Alternatively, download the repository as a ZIP from GitHub.

After installing Node.js, open a terminal (Command Prompt or PowerShell on Windows; Terminal on macOS or Linux) and check that Node.js and npm are available:

```bash
node --version
npm --version
```

### 1. Download the project

Open a terminal and clone the repository:

```bash
git clone https://github.com/anishkundu980/Employee-management-system.git
```

This creates an `Employee-management-system` folder. If you downloaded the ZIP instead, extract it and open a terminal in the extracted folder.

### 2. Open the project folder

```bash
cd Employee-management-system
```

If you downloaded and extracted the ZIP, change into the extracted project directory (the folder containing `package.json`).

### 3. Install the project dependencies

Run this from the project directory:

```bash
npm install
```

Wait for the installation to finish. You only need to do this the first time, or again if the project's dependencies change.

### 4. Start the development server

```bash
npm run dev
```

The terminal will display a local address, usually `http://localhost:5173/`. Open that address in your web browser to use the application. Keep the terminal open while using the app; press `Ctrl+C` in the terminal to stop the server.

### Troubleshooting

- If `node` or `npm` is not recognized, install or reinstall Node.js, then close and reopen your terminal.
- If `npm install` reports an error, check your internet connection and confirm you are in the project folder containing `package.json`.
- If the displayed local address is different from `http://localhost:5173/`, use the address shown in the terminal.

## 💾 Data Storage

This project uses the browser's **Local Storage API** to save employee information.

- Data remains available after refreshing the page.
- No backend server or external database is required.
- Data is stored locally in the browser and is not shared across different browsers or devices.
- Clearing the browser's site data may permanently remove the saved records.

## 📂 Project Purpose

This project was developed to gain practical experience with React.js, component-based development, state management, event handling, CRUD operations, and browser-based data persistence.

## 🔮 Future Improvements

- Integrate a backend using Node.js and Express.js.
- Connect a database such as MongoDB.
- Implement user authentication and authorization.
- Add employee search, filtering, and sorting.
- Deploy the application online.

## 👨‍💻 Author

Anish Kundu

- GitHub: [anishkundu980](https://github.com/anishkundu980)

---

⭐ If you find this project useful, consider giving the repository a star!
