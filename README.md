# Imaginary Product

## Task Overview

The current application has several issues that need to be addressed. Your task is to review the existing codebase, understand how it works, and improve it where necessary.

### Requirements



#### Feature implementation

- Shopping Cart: Users should be able to browse products, view detailed information, and have selected items added to the shopping cart.
- E Book: Inside `src/pages/e-book/components/blockData.js` line 203, Enable each button to execute a user-defined callback, e.g., opening a modal, navigating externally, or other custom actions.

#### Read and improve the code

- Identify and fix any bugs or issues you come across.
- Refactor or improve the code where appropriate.
- Maintain **clean, incremental commits** to clearly track your progress.
- Ensure the website loads **fast** and follows performance best practices.
- Demonstrate strong **React** and/or **TypeScript** knowledge.
- Deploy the application to a public platform such as **Netlify** or **Vercel**.

### Bonus

- Set up a **CI (Continuous Integration)** pipeline.
- Set up a **CD (Continuous Deployment)** pipeline.
- Make `my-lib` as an npm package.

## React

A React-based project utilizing the frontend technologies and tools for building responsive web applications.

### 🚀 Features

- **React 18** - React version with improved rendering and concurrent features
- **Vite** - Lightning-fast build tool and development server
- **Redux Toolkit** - State management with simplified Redux setup
- **TailwindCSS** - Utility-first CSS framework with extensive customization
- **React Router v6** - Declarative routing for React applications
- **Data Visualization** - Integrated D3.js and Recharts for powerful data visualization
- **Form Management** - React Hook Form for efficient form handling
- **Animation** - Framer Motion for smooth UI animations
- **Testing** - Jest and React Testing Library setup

### 📋 Prerequisites

- Node.js (v14.x or higher, we recommend 20.19.6)
- npm or yarn

### 🛠️ Installation

1. Install dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```
   
2. Start the development server:
   ```bash
   npm start
   # or
   yarn start
   ```

### 📁 Project Structure

```
react_app/
├── public/             # Static assets
├── src/
│   ├── components/     # Reusable UI components
│   ├── pages/          # Page components
│   ├── styles/         # Global styles and Tailwind configuration
│   ├── App.jsx         # Main application component
│   ├── Routes.jsx      # Application routes
│   └── index.jsx       # Application entry point
├── .env                # Environment variables
├── index.html          # HTML template
├── package.json        # Project dependencies and scripts
├── tailwind.config.js  # Tailwind CSS configuration
└── vite.config.js      # Vite configuration
```

### 🧩 Adding Routes

To add new routes to the application, update the `Routes.jsx` file:

```jsx
import { useRoutes } from "react-router-dom";
import HomePage from "pages/HomePage";
import AboutPage from "pages/AboutPage";

const ProjectRoutes = () => {
  let element = useRoutes([
    { path: "/", element: <HomePage /> },
    { path: "/about", element: <AboutPage /> },
    // Add more routes as needed
  ]);

  return element;
};
```

### 🎨 Styling

This project uses Tailwind CSS for styling. The configuration includes:

- Forms plugin for form styling
- Typography plugin for text styling
- Aspect ratio plugin for responsive elements
- Container queries for component-specific responsive design
- Fluid typography for responsive text
- Animation utilities

### 📱 Responsive Design

The app is built with responsive design using Tailwind CSS breakpoints.


### 📦 Deployment

Build the application for production:

```bash
npm run build
```
