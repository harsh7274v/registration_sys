# Registration Form Web Application

A fully functional registration form web application built with React, featuring comprehensive client-side validation, cascading dropdowns, and automated E2E testing with Cypress.

## 🚀 Features

### Form Fields
- **First Name** (Required)
- **Last Name** (Required)
- **Email** (Required with validation)
- **Phone Number** (Required with country code validation)
- **Age** (Optional)
- **Gender** (Required - Radio buttons: Male, Female, Other)
- **Address** (Optional)
- **Country** (Dropdown with USA, India, UK)
- **State** (Cascading dropdown based on Country)
- **City** (Cascading dropdown based on State)
- **Password** (Required with strength meter)
- **Confirm Password** (Required with match validation)
- **Terms & Conditions** (Required checkbox)

### Validation Features
✅ **Client-Side Validation**
- All required fields validated before submission
- Invalid fields highlighted in **red** with inline error messages
- Submit button disabled until all required fields are valid

✅ **Email Validation**
- Rejects disposable email domains (tempmail.com, mailinator.com)
- Standard email format validation

✅ **Phone Validation**
- Requires country code (starts with `+`) when country is selected
- Format validation

✅ **Password Features**
- Real-time password strength meter (Weak / Medium / Strong)
- Password match validation
- Visual strength indicators with color coding

✅ **Cascading Dropdowns**
- Country selection enables State dropdown
- State selection enables City dropdown
- Dynamic data loading based on selection

✅ **User Feedback**
- ✅ Success alert on successful registration
- ❌ Error alert at top of form when validation fails
- Inline error messages for each invalid field
- Clear success message: "Registration Successful! Your profile has been submitted successfully."

## 🛠️ Tech Stack

- **Frontend Framework:** React 19.2.4
- **Styling:** CSS3 (Custom responsive styles)
- **Testing:** Cypress (E2E Testing)
- **Build Tool:** React Scripts
- **Package Manager:** npm

## 📁 Project Structure

```
registration_sys/
├── public/
│   ├── index.html
│   ├── manifest.json
│   └── robots.txt
├── src/
│   ├── components/
│   │   ├── InputField.jsx          # Reusable input component
│   │   ├── PasswordStrength.jsx    # Password strength indicator
│   │   └── RegistrationForm.jsx    # Main registration form
│   ├── styles/
│   │   └── form.css                # Form styling
│   ├── utils/
│   │   └── validators.js           # Validation functions
│   ├── App.js                      # Main app component
│   ├── App.css
│   ├── index.js
│   └── index.css
├── cypress/
│   ├── e2e/
│   │   └── registration.cy.js      # 15 automated test cases
│   └── support/
│       ├── commands.js              # Custom Cypress commands
│       └── e2e.js
├── cypress.config.js
├── package.json
└── README.md
```

## 🚦 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd registration_sys
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open in browser**
   
   The app will automatically open at [http://localhost:3000](http://localhost:3000)

## 🧪 Running Tests

### Cypress E2E Tests (15 Test Cases)

#### Option 1: Interactive Mode (GUI)

```bash
# Make sure the app is running first
npm start

# In a new terminal, navigate to parent directory
cd ..
npx cypress open
```

Select "E2E Testing" → Choose Browser → Click on `registration.cy.js`

#### Option 2: Headless Mode

```bash
# From parent directory
cd ..
npx cypress run
```

### Test Coverage

The test suite includes **15 comprehensive test cases**:

1. ✅ Form loads with all required fields
2. ✅ Submit button disabled initially
3. ✅ Successful registration with valid data
4. ✅ Email validation (rejects disposable domains)
5. ✅ Phone validation (requires country code)
6. ✅ Password strength meter (Weak/Medium/Strong)
7. ✅ Password mismatch validation
8. ✅ Cascading Country → State → City dropdowns
9. ✅ Required field validation
10. ✅ Terms & conditions requirement
11. ✅ Gender radio button selection
12. ✅ Field highlighting in red on error
13. ✅ Error alert at top of form
14. ✅ Multiple country selections
15. ✅ Complete end-to-end registration workflow

## 📋 Available Scripts

### `npm start`
Runs the app in development mode at [http://localhost:3000](http://localhost:3000)

### `npm run build`
Builds the app for production to the `build` folder

### `npm test`
Launches the test runner in interactive watch mode

### `npx cypress open`
Opens Cypress Test Runner (GUI mode)

### `npx cypress run`
Runs Cypress tests in headless mode

## 🎨 Features Showcase

### Form Validation
- Real-time validation on field changes
- Dynamic error messages
- Visual feedback with red borders and error text

### Password Strength Meter
- **Weak** (Red): Less than 6 characters
- **Medium** (Orange): 6+ characters
- **Strong** (Green): Uppercase + numbers

### Cascading Location Selection
- Select Country → Available States load
- Select State → Available Cities load
- Dynamic enable/disable of dropdowns

### User Experience
- Clean, modern UI with responsive design
- Clear error and success messages
- Disabled submit button prevents invalid submissions
- Smooth form interactions

## 🔧 Customization

### Adding More Countries/States/Cities

Edit the `countryData` object in `src/components/RegistrationForm.jsx`:

```javascript
const countryData = {
  USA: {
    states: {
      California: ["Los Angeles", "San Francisco", "San Diego"],
      // Add more states
    }
  },
  // Add more countries
};
```

### Adding More Disposable Email Domains

Edit `src/utils/validators.js`:

```javascript
const disposableDomains = ["tempmail.com", "mailinator.com", "yourdomain.com"];
```

## 📝 Requirements Fulfilled

This project fulfills all requirements for the Frugal Testing Assignment:

### Part 1: Web Page Development ✅
- Complete registration form with all required fields
- Clean, user-friendly interface
- Responsive design

### Part 2: Client-Side Validation ✅
- All validation rules implemented
- Real-time field validation
- Password strength meter
- Email domain validation
- Phone number country code validation
- Success/Error alerts

### Part 3: Automated Testing ✅
- 15 comprehensive Cypress E2E tests
- All form features tested
- Validation scenarios covered
- Complete user workflows automated

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 📄 License

This project is for educational purposes.

## 👨‍💻 Author

Harsh

---

**Made with ❤️ using React and Cypress**

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
