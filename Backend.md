This page will detail how the backend of our app was created.

## Basic Intro
Our backend was created using Flask and python to ensure a simple, scalable, and efficient backend that can serve the frontends needs while connecting to the database. We used Flask blueprints and connected to the database to create various routes that can be called. After these routes were created, this backend was deployed to Render, a deployment platform so that the frontend can call it for its various functionalities. Overall, the backend can be divided into three sections: core functionality (ordering), analytics (manager interface commands), and authentication. These three sections encompass the core functionality that the backend provides.

## Backend Organization and Overview
```
project-3-team-3c/  
│  
├── backend/  
│   ├── __init__.py          # Initialize the backend package and create the app  
│   ├── connection.py        # Database connection logic  
│   ├── views/               # API endpoints (CRUD operations)  
│   │   ├── __init__.py  
│   │   ├── employees.py     # Employee-related endpoints  
│   │   ├── ingredients.py    # Ingredient-related endpoints  
│   │   └── ...  
│   ├── services/            # Business logic and complex operations (yet to implement)  
│   │   ├── __init__.py  
│   │   └── ...  
│   └── config/              # Configuration settings (creating environment variable, etc.)  
│       └── settings.py  
├── .env                     # Environment variables  
└── app.py                # Entry point to run the app  
```
