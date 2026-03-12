# React Currency Converter 💱

A modern, fast, and responsive Currency Converter application built with **React**, **Vite**, and **Tailwind CSS**. This app allows users to check real-time exchange rates between different global currencies with a beautiful and user-friendly interface.

## ✨ Features

- **Real-Time Data**: Fetches the latest currency exchange rates via a reliable external API.
- **Bi-directional Conversion**: Convert from any supported currency to another.
- **Easy Swap**: One-click button to swap the "From" and "To" currencies instantly.
- **Dynamic Dropdowns**: Automatically generates available currency options fetched from the API.
- **Glassmorphism UI**: A sleek, modern user interface featuring a blurred backdrop and Tailwind styling.
- **Custom React Hooks**: Uses an intuitive custom hook (`useCurrencyInfo`) for clean separation of concerns and logic.

## 🚀 Technologies Used

- **React (v19)** - For building the user interface.
- **Vite** - For ultra-fast development server and optimized build process.
- **Tailwind CSS (v4)** - For rapid, utility-first styling and a responsive UI.
- **Currency API** - Provides up-to-date conversion rates (`@fawazahmed0/currency-api`).

## 📁 Project Structure

```text
src/
├── components/
│   └── InputComponent.jsx   # Reusable component for currency input and selection
├── hooks/
│   └── currencyHooks.js     # Custom hook to fetch external API data
├── App.jsx                  # Main application layout and state management logic
├── index.css                # Global styles and Tailwind configuration
└── main.jsx                 # Entry point
```

## 🛠️ Installation & Setup

If you want to run this project locally, follow these steps:

### 1. Clone the repository
```bash
git clone https://github.com/RANA-ABDUL-REHMAN-RAUF/currencyConverter.git
```

### 2. Navigate to the project directory
```bash
cd currencyConverter
```

### 3. Install the dependencies
```bash
npm install
```

### 4. Start the development server
```bash
npm run dev
```

Your app will start running on a local port (typically `http://localhost:5173/`).

## 🧠 How it Works

1. **`useCurrencyInfo` Hook**: As soon as a currency is selected in the "From" input, the custom hook makes a fetch request to the API to pull all available conversion rates against that base currency.
2. **State Management (`App.jsx`)**: React's `useState` manages the `amount`, `from` currency, `to` currency, and the `convertedAmount`.
3. **Calculation**: Clicking on "Convert" multiplies the input amount with the specific exchange rate selected in the dropdown.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page if you want to contribute.

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).
