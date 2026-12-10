
# VenuePostie
VenuePostie is a collaborative software project designed to connect customers with restaurants and other food service businesses through a digital platform. It aims to simplify menu discovery and management by providing a shared environment for two main user groups: customers and venue owners.

# 📌 About the Project

VenuePostie is a collaborative software project developed to bring customers and food service businesses together through a digital platform.

The project focuses on two main user groups: customers who want to discover venues and explore their menus, and venue owners who want to manage their businesses and menu content digitally.

VenuePostie aims to provide customers with access to menus from different venues, allowing them to explore options that match their preferences. At the same time, it offers venue owners a platform where they can manage their menus and reach customers through digital channels.

During the development process, team members took responsibility for different areas of software development. My primary role in the project was **backend development**. In this role, I worked on building the backend infrastructure using Python and FastAPI, developing RESTful API services, integrating Firebase, managing database operations, and implementing user authentication mechanisms.

VenuePostie was developed with the goal of creating an extensible and scalable software solution that brings customer needs and business requirements together within a unified digital platform.

---

# ⚙️ How Does the Application Work?

The application follows a **client-server architecture**, where the client communicates with the backend through HTTP requests.

### 1. User Registration

Users can create an account by providing their email address and password.

- The backend communicates with Firebase Authentication to create new user accounts.
- Upon successful registration, the system returns the user's unique Firebase UID and email address.

<img width="350" height="500" alt="welcome page" src="https://github.com/user-attachments/assets/4e179991-46c2-41c3-9f4f-885df30533d0" />




### 2. User Login and Authentication

Users can log in using their registered account credentials.

- Firebase Authentication manages the authentication process and provides an authentication token.
- The backend uses token verification to identify authenticated users and control access to protected API endpoints.

<img width="350" height="500" alt="sign in" src="https://github.com/user-attachments/assets/f6876afe-f243-4037-9ed1-88be15c04b6a" />


### 3. Menu Management

The application supports CRUD (Create, Read, Update, Delete) operations for managing menu items.

- Menu data is stored in Cloud Firestore.
- Each menu item contains structured information such as name, description, price, and tags.
- These operations allow menu items to be created, retrieved, updated, and deleted through the backend services.

<img width="350" height="500" alt="U3- menu detail" src="https://github.com/user-attachments/assets/489c3087-62f1-458f-9afd-ebdc9520c787" />
<img width="350" height="500" alt="example menu" src="https://github.com/user-attachments/assets/33a1f833-3e55-47e3-86eb-d66bd195025f" />


### 4. API Communication

The client communicates with the backend through HTTP requests.

- FastAPI handles incoming requests.
- Pydantic models validate incoming data and ensure that it follows the expected structure.
- Relevant service functions are executed to process the requested operations.
- The results are returned to the client in JSON format.

### 5. Protected Endpoints

Certain API endpoints are accessible only to authenticated users.

- The `get_current_user` function is used to verify Firebase authentication tokens and identify the currently authenticated user.
- This mechanism helps control access to protected resources.
- It also provides the foundation for implementing user-specific operations and personalized application features.


## 🛠️ Technologies & Tools

The project was developed using the following technologies and tools:

| Technology | Purpose |
|---|---|
| **Python** | Main programming language for backend development |
| **FastAPI** | Building RESTful API endpoints and handling HTTP requests |
| **Firebase Authentication** | User registration and authentication |
| **Cloud Firestore** | Storing and managing menu data |
| **Firebase Admin SDK** | Backend integration with Firebase services |
| **Pydantic** | Data validation and model management |
| **Postman** | Testing API endpoints and HTTP requests |
| **Git & GitHub** | Version control and collaborative development |

---

## 🏗️ Backend Architecture

The backend follows a modular architecture to separate API endpoints, data models, business logic, and Firebase integration.

```text
backend/
│
├── app/
│   │
│   ├── main.py                 # Application entry point
│   │
│   ├── core/                   # Core configuration and Firebase setup
│   │   └── firebase.py
│   │
│   ├── models/                 # Pydantic data models
│   │   ├── menu_item.py
│   │   └── auth.py
│   │
│   ├── routers/                # API endpoint definitions
│   │   ├── menu_items.py
│   │   └── auth.py
│   │
│   ├── services/               # Business logic and database operations
│   │   ├── menu_items.py
│   │   └── auth.py
│   │
│   └── utils/                  # Utility functions
│
├── requirements.txt            # Project dependencies
└── .env                        # Environment configuration
```

### Architecture Components

- **Core:** Handles Firebase initialization and connection to backend services.
- **Models:** Defines the data structures and validation rules using Pydantic.
- **Routers:** Defines API endpoints and handles incoming HTTP requests.
- **Services:** Contains business logic, including Firestore CRUD operations and Firebase Authentication processes.
- **Main:** Initializes the FastAPI application and registers the API routers.

This modular structure improves code organization, maintainability, and scalability.
