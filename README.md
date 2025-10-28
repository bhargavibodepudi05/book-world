# BookWorld 📖✨

BookWorld is a dynamic and immersive web application designed for book lovers. It serves as a magical portal to discover new books, search for specific titles, and explore a universe of stories. This project was built as a submission for a coding challenge, using React and the public Open Library API.

### [🚀 Live Application Link](https://book-world-eight.vercel.app/)

### [🤖 AI Collaboration (ChatGPT Link)](https://chatgpt.com/share/6900f677-08cc-800a-beee-1bd0577b3a14)

---

## Features

*   **Dynamic Homepage Feed:** A curated and shuffled "For You" feed of popular books from multiple genres greets the user on login.
*   **Multi-Faceted Discovery:**
    *   **Search by Title:** A clean and responsive search bar for finding specific books.
    *   **Visual Genre Grid:** A beautiful, app-like grid of genres with thematic images for visual discovery.
*   **Multi-Page Architecture:** The application provides a seamless user flow with dedicated pages for:
    *   **Login Page:** A simulated login system using local storage for session persistence.
    *   **Profile Page:** A mock profile page for the user "Alex".
    *   **Genre Results Page:** A dedicated view for books within a selected genre.
    *   **Book Details Page:** An in-depth view for each book, featuring a larger cover, full description, author details, and publish date.
*   **Professional UX/UI:**
    *   **Immersive Design:** An animated gradient background and "frosted glass" UI create a magical and modern feel.
    *   **Responsive Layout:** The design is fully responsive and works well on different screen sizes.
    *   **Loading States:** All data-fetching actions provide clear feedback to the user with loading messages and disabled buttons.

---

## Technology Stack

*   **Framework:** React
*   **Styling:** Plain CSS with a modern, component-based approach.
*   **Data Fetching:** Browser `fetch` API.
*   **API:** [Open Library API](https://openlibrary.org/developers/api) (public, no authentication required).
*   **State Management:** React Hooks (`useState`, `useEffect`).
*   **Deployment:** Vercel

---

## Setup and Local Installation

To run this project locally, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/bhargavibodepudi05/book-world.git
    ```

2.  **Navigate to the project directory:**
    ```bash
    cd book-world
    ```

3.  **Install dependencies:**
    ```bash
    npm install
    ```

4.  **Start the development server:**
    ```bash
    npm start
    ```
    The application will open in your browser at `http://localhost:3000`.

---

## User Persona & Login Details

This application was designed for **Alex**, a college student who loves to read. To log in and experience the app, use the following mock credentials:

*   **Username:** `Alex`
*   **Password:** `password123`
