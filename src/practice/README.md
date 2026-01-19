# React Practice Playground

This folder contains a `home.html` file designed for practicing React concepts using a simple HTML setup with Babel for JSX compilation.

## Getting Started

To use the `home.html` file for practicing React:

1.  **Check Script Paths**: The file references `node_modules`. Depending on where you run this file from or how your server is set up, you might need to adjust the paths to point to the correct location of `react`, `react-dom`, and `babel`.
    *   If opening directly from this folder, you might need to change `./node_modules` to `../../node_modules` (assuming `node_modules` is in the project root).
    *   Alternatively, you can use CDN links to avoid local path issues:
        ```html
        <script crossorigin src="https://unpkg.com/react@18/umd/react.development.js"></script>
        <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
        <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
        ```

2.  **Run the File**:
    *   You can open `home.html` directly in your browser (if using CDNs).
    *   Or serve it using a local server (e.g., Live Server extension in VS Code).

## Practice Exercises

Here are some tasks you can try to complete inside the `<script type="text/babel">` tag in `home.html`:

1.  **Render a Component**:
    *   Create a simple functional component (e.g., `function App() { return <h1>Hello from React!</h1>; }`).
    *   Render it using `root.render(<App />)`. Note: Verify if you need to assign the root first (e.g., `const root = ReactDOM.createRoot(...)`).

2.  **State Management**:
    *   Create a Counter component.
    *   Use `React.useState` to increment and decrement a number.

3.  **Handling Events**:
    *   Add a button that logs a message to the console when clicked.
    *   Create an input field that updates a text display in real-time.

4.  **Lists and Keys**:
    *   Create an array of items (e.g., `['Apple', 'Banana', 'Cherry']`).
    *   Map over the array to display them as an unordered list (`<ul>`).

## Troubleshooting

*   **ReactDOM vs ReactDom**: Ensure you use the correct capitalization for the libraries. It is standard to use `ReactDOM`.
*   **Console Errors**: Always check the browser developer console (F12) for any errors if your code doesn't render.
