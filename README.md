# Netflix Clone

A responsive Netflix clone built with React (Vite) and Firebase. Browse movies, view details, and enjoy a modern UI inspired by Netflix.

## Features

- User authentication (Firebase)
- Browse and view movie cards
- Responsive design
- Custom banners and icons
- Multiple pages: Home, Login, Player
- Styled components and assets

## Folder Structure

```
Netflix-clone/
├── public/                # Static assets (images, favicon, banners)
├── src/
│   ├── assets/            # Icons, images, card data
│   ├── components/        # Reusable UI components (Navbar, Footer, TitleCards)
│   ├── pages/             # Page components (Home, Login, Player)
│   ├── App.jsx            # Main app component
│   ├── firebase.js        # Firebase configuration
│   ├── index.css
│   └── main.jsx
├── .env                   # Environment variables
├── package.json           # Project dependencies and scripts
├── index.html             # HTML template
├── vite.config.js         # Vite configuration
└── README.md              # Project documentation
```

## Getting Started

### Prerequisites

- Node.js (v16+ recommended)
- npm or yarn
- Firebase project (for authentication)

### Installation

1. Clone the repository:
    ```sh
    git clone https://github.com/your-username/netflix-clone.git
    cd Netflix-clone
    ```

2. Install dependencies:
    ```sh
    npm install
    # or
    yarn install
    ```

3. Set up environment variables:
    - Create a `.env` file with your Firebase config.

### Running the App

```sh
npm run dev
# or
yarn dev
```

- The app will be available at [http://localhost:5173](http://localhost:5173).

## Technologies Used

- React (Vite)
- Firebase (authentication)
- CSS Modules
- Responsive design

## License

This project is licensed under the MIT License.

---

Feel free to contribute or open issues for
