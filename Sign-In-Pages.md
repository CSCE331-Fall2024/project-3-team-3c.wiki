client/app/CashierSignIn or client/app/ManagerSignIn

---

## `SignInPage` Component for CashierSignIn and ManagerSignIn

The `SignInPage` component provides a user interface for users to sign in using their Google account, fetch their permission level, and proceed to the dashboard. It uses React, Chakra UI for styling, and the Google OAuth library for authentication.

### State Management

The component uses the following local state variables:
- **signInError**: A string to store any error messages during sign-in.
- **permissionLevel**: A string to store the user's permission level (e.g., Employee, Master, Manager).
- **loading**: A boolean indicating if the sign-in process is ongoing.

### Functions

- **fetchScopeData**: Asynchronously fetches the user's permission level from the backend using the Google token.
- **handleSignIn**: Handles the Google sign-in response and invokes `fetchScopeData` with the obtained token.
- **useRouter**: Utilized for navigation between pages.

### Example Usage

This component is typically used as the sign-in page for the application.

### Functionality

- **Google Sign-In**: Utilizes the Google OAuth library to allow users to sign in with their Google account.
- **Fetch Permission Level**: Fetches the user's permission level from the backend using the token obtained from Google.
- **Display Errors**: Shows an error message if the sign-in process fails.
- **Display Loading State**: Shows a spinner while the permission level is being fetched.
- **Redirect**: Provides a button to proceed to the dashboard if the permission level is successfully fetched.

### Styling

- The component uses Chakra UI for styling, including `Box`, `Button`, `Heading`, `VStack`, `Text`, `Alert`, `AlertIcon`, and `Spinner`.
- Applies a gradient background and centers the sign-in box on the screen.

### Components

- **GoogleLogin**: A button provided by the Google OAuth library for handling the sign-in process.
- **Alert**: Displays error messages.
- **Spinner**: Indicates a loading state.
- **Button**: Redirects the user to the dashboard upon successful sign-in.

---

This documentation provides an overview of the `SignInPage` component's purpose, state management, functions, example usage, functionality, styling, and components. If you need any further details or adjustments, feel free to ask!