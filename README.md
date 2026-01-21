# ⚡ My First Vue Project

A modern frontend application built with **Vue 3** and **Vite**. This template provides a minimal setup to get working in Vue 3 with Hot Module Replacement (HMR) and valid ESLint rules.

![Vue.js](https://img.shields.io/badge/vuejs-%2335495e.svg?style=for-the-badge&logo=vuedotjs&logoColor=%234FC08D)
![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)

## 🚀 Getting Started

Follow these steps to get the project up and running on your local machine.

### Prerequisites
* Node.js (v16.0.0 or higher)
* npm or yarn

### Installation

1.  **Install dependencies:**
    ```sh
    npm install
    ```

2.  **Start the development server:**
    ```sh
    npm run dev
    ```

3.  **Build for production:**
    ```sh
    npm run build
    ```

---

## 🛠 Recommended Development Setup

To ensure the best developer experience (DX), we recommend the following tools.

### IDE Support
* [**VS Code**](https://code.visualstudio.com/)
* **Extension:** [Vue - Official (Volar)](https://marketplace.visualstudio.com/items?itemName=Vue.volar)
    * *Note: If you have the older 'Vetur' extension installed, please disable it to avoid conflicts.*

### Browser Tools
For debugging Vue components and state, install the **Vue.js devtools**:
* **Chrome/Edge:** [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
* **Firefox:** [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)

> **Pro Tip:** Turn on "Custom Object Formatter" in your browser settings for cleaner console logs.
> * [Chrome Instructions](http://bit.ly/object-formatters)
> * [Firefox Instructions](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

---

## 📂 Project Structure

A quick look at the top-level files and directories you'll see in a Vue project.

```text
.
├── public/           # Static assets (favicon, etc.)
├── src/
│   ├── assets/       # Images, fonts, and global styles
│   ├── components/   # Reusable Vue components
│   ├── App.vue       # Root component
│   └── main.js       # Entry point (mounts the app)
├── index.html        # Entry HTML file
├── vite.config.js    # Vite configuration
└── package.json      # Project dependencies and scripts