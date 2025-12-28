# Artificial Intelligence Health Suggestion

This project consists of two main components:
1.  **Python Streamlit Application**: A health details form and AI-powered nutrition advisor.
2.  **React Frontend**: A landing page and user interface for the health platform.

## Project Structure

```
├── python/                 # Python Streamlit Application
│   ├── lit.py              # Main application file
│   └── requirements.txt    # Python dependencies
├── health/                 # React Frontend Application
│   ├── src/                # Source code
│   └── package.json        # Node.js dependencies
└── README.md               # This file
```

## Python Streamlit Application

The Python application is built using Streamlit and provides a multi-page interface for collecting user health data, visualizing analytics, and getting AI-powered suggestions.

### Prerequisites

-   Python 3.8+
-   Groq API Key (for AI features)

### Setup and Running

1.  Navigate to the `python` directory:
    ```bash
    cd python
    ```

2.  Install the required dependencies:
    ```bash
    pip install -r requirements.txt
    ```

3.  Set up environment variables:
    -   Create a `.env` file in the `python` directory.
    -   Add your Groq API key:
        ```
        GROQ_API_KEY=your_api_key_here
        ```

4.  Run the application:
    ```bash
    streamlit run lit.py
    ```

## React Frontend Application

The React application serves as the frontend for the health suggestion platform.

### Prerequisites

-   Node.js and npm

### Setup and Running

1.  Navigate to the `health` directory:
    ```bash
    cd health
    ```

2.  Install dependencies:
    ```bash
    npm install
    ```

3.  Start the development server:
    ```bash
    npm run dev
    ```

## Features

-   **User Data Collection**: specific forms for basic details, lifestyle, medical history, etc.
-   **Analytics**: Visualizations of BMI, weight status, and nutritional intake using Plotly.
-   **AI Assistance**: Personalized nutrition advice powered by Groq API.
-   **Responsive Design**: Mobile-friendly interface.
