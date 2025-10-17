# Sales Summary Dashboard

This is a simple, single-page web application designed to fetch sales data from a `data.csv` file, calculate the total sales, and display the summary in a responsive user interface.

## Features

-   **Data Fetching**: Automatically loads `data.csv` from the same directory.
-   **Sales Calculation**: Parses the CSV to sum values from the 'sales' column.
-   **Responsive Design**: Built with Tailwind CSS for a modern and adaptable layout.
-   **Error Handling**: Provides feedback if the data cannot be loaded or processed correctly.

## Setup and Usage

1.  **Save Files**: Ensure `index.html` and `data.csv` are in the same directory.
2.  **Open `index.html`**: Simply open `index.html` in your web browser.
3.  **View Summary**: The application will automatically fetch `data.csv`, calculate the total sales, and display it.

## Requirements for `data.csv`

-   The CSV file must be named `data.csv`.
-   It must contain a header row.
-   One of the columns in the header row must be named `sales` (case-insensitive).
-   The values in the `sales` column should be numerical.

## Technologies Used

-   HTML5
-   Tailwind CSS (via CDN)
-   JavaScript (ES6+)

## License

This project is open-sourced under the MIT License. See the `LICENSE` file for more details.