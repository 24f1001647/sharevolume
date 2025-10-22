# Company Shares Outstanding Viewer

This project provides a single-page, responsive web application built with Tailwind CSS to display common stock shares outstanding data for public companies, sourced from the SEC EDGAR API. It dynamically fetches and presents the highest and lowest reported shares outstanding for a given company within a specified fiscal year range.

## Features

*   **Dynamic Data Fetching**: Retrieves company shares outstanding data using a CIK (Central Index Key).
*   **Responsive Design**: Utilizes Tailwind CSS for a modern, mobile-first, and responsive user interface.
*   **Live Updates**: Updates company information and shares data without requiring a page reload when a CIK is provided via the URL.
*   **Min/Max Share Tracking**: Clearly highlights the highest and lowest reported shares outstanding along with their respective fiscal years (for fiscal years greater than 2020).
*   **Initial View**: Defaults to displaying data for Adobe Inc. if no CIK is specified.

## Usage

1.  **Open `index.html`**: Simply open the `index.html` file in your web browser. By default, it will display the shares outstanding data for Adobe Inc. (CIK 0000796343).

2.  **View Data for Other Companies**: To view data for a different company, append a `?CIK=` parameter to the URL with the 10-digit CIK of the desired company.

    **Example**:
    *   For Microsoft Corp (CIK 0001018724):
        `index.html?CIK=0001018724`

    The application will fetch the data for the specified CIK and update the display accordingly.

## Data Source

The application retrieves financial data from the U.S. Securities and Exchange Commission (SEC) EDGAR API. A proxy service (AIPipe) is used for fetching data dynamically in the browser environment.

*   **SEC EDGAR API**: [https://data.sec.gov/](https://data.sec.gov/)
*   **AIPipe Proxy**: [https://api.aipipe.io/](https://api.aipipe.io/)

## Attachments

The following file is provided alongside the HTML application:

*   `uid.txt`: A text file containing unique identifier information.

## License

This project is open-sourced under the MIT License. See the `LICENSE` file for more details.
