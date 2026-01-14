# Lesson 15: Forms and Controlled Inputs

## Learning Objectives

By the end of this lesson, you will be able to:
- Understand the difference between controlled and uncontrolled components
- Create forms with controlled inputs in React
- Handle form submission and validation
- Manage multiple form fields efficiently
- Implement form reset functionality
- Handle different types of form inputs (text, textarea, select, checkbox, radio)

## Introduction

Forms are essential for user interaction in web applications. React provides a powerful way to manage form data through **controlled components**, where React state controls the form input values. This approach gives you complete control over form behavior and makes validation, submission, and state management straightforward.

## Theory: Controlled vs Uncontrolled Components

### Uncontrolled Components
In traditional HTML, form elements maintain their own state. When you type in an input field, the DOM manages the value.

```html
<!-- Traditional HTML approach -->
<input type="text" name="username" />
```

### Controlled Components
In React, we make form elements **controlled** by connecting their value to React state. React becomes the "single source of truth" for the form data.

```mermaid
graph LR
    A[User Types] --> B[onChange Event]
    B --> C[Update State]
    C --> D[Re-render Input]
    D --> E[Display New Value]
    style C fill:#61dafb
```

## Basic Controlled Input

Let's start with a simple controlled input:

```jsx
import { useState } from 'react';

function BasicForm() {
  // State to hold the input value
  const [name, setName] = useState('');

  // Handler function for input changes
  const handleChange = (e) => {
    setName(e.target.value);
  };

  return (
    <div>
      <h2>Basic Controlled Input</h2>
      <input
        type="text"
        value={name}           // Controlled by React state
        onChange={handleChange} // Update state on every keystroke
        placeholder="Enter your name"
      />
      <p>You typed: {name}</p>
    </div>
  );
}

export default BasicForm;
```

**Key Points:**
- The `value` prop connects the input to state
- The `onChange` handler updates state when the user types
- React re-renders the component with the new value

## Complete Form with Multiple Fields

Here's a more realistic example with multiple input types:

```jsx
import { useState } from 'react';

function RegistrationForm() {
  // Single state object for all form fields
  const [formData, setFormData] = useState({
    username: '',
    email: '',
    password: '',
    bio: '',
    country: '',
    newsletter: false,
    gender: ''
  });

  // Generic handler for all input types
  const handleChange = (e) => {
    const { name, value, type, checked } = e.target;

    setFormData(prevData => ({
      ...prevData,
      // For checkboxes, use 'checked'; for others, use 'value'
      [name]: type === 'checkbox' ? checked : value
    }));
  };

  // Form submission handler
  const handleSubmit = (e) => {
    e.preventDefault(); // Prevent page reload
    console.log('Form submitted:', formData);
    // Here you would typically send data to a server
  };

  // Reset form to initial state
  const handleReset = () => {
    setFormData({
      username: '',
      email: '',
      password: '',
      bio: '',
      country: '',
      newsletter: false,
      gender: ''
    });
  };

  return (
    <form onSubmit={handleSubmit} className="registration-form">
      <h2>User Registration</h2>

      {/* Text Input */}
      <div className="form-group">
        <label htmlFor="username">Username:</label>
        <input
          type="text"
          id="username"
          name="username"
          value={formData.username}
          onChange={handleChange}
          required
        />
      </div>

      {/* Email Input */}
      <div className="form-group">
        <label htmlFor="email">Email:</label>
        <input
          type="email"
          id="email"
          name="email"
          value={formData.email}
          onChange={handleChange}
          required
        />
      </div>

      {/* Password Input */}
      <div className="form-group">
        <label htmlFor="password">Password:</label>
        <input
          type="password"
          id="password"
          name="password"
          value={formData.password}
          onChange={handleChange}
          required
          minLength="6"
        />
      </div>

      {/* Textarea */}
      <div className="form-group">
        <label htmlFor="bio">Bio:</label>
        <textarea
          id="bio"
          name="bio"
          value={formData.bio}
          onChange={handleChange}
          rows="4"
          placeholder="Tell us about yourself..."
        />
      </div>

      {/* Select Dropdown */}
      <div className="form-group">
        <label htmlFor="country">Country:</label>
        <select
          id="country"
          name="country"
          value={formData.country}
          onChange={handleChange}
          required
        >
          <option value="">Select a country</option>
          <option value="us">United States</option>
          <option value="uk">United Kingdom</option>
          <option value="ca">Canada</option>
          <option value="au">Australia</option>
          <option value="other">Other</option>
        </select>
      </div>

      {/* Radio Buttons */}
      <div className="form-group">
        <label>Gender:</label>
        <div className="radio-group">
          <label>
            <input
              type="radio"
              name="gender"
              value="male"
              checked={formData.gender === 'male'}
              onChange={handleChange}
            />
            Male
          </label>
          <label>
            <input
              type="radio"
              name="gender"
              value="female"
              checked={formData.gender === 'female'}
              onChange={handleChange}
            />
            Female
          </label>
          <label>
            <input
              type="radio"
              name="gender"
              value="other"
              checked={formData.gender === 'other'}
              onChange={handleChange}
            />
            Other
          </label>
        </div>
      </div>

      {/* Checkbox */}
      <div className="form-group">
        <label>
          <input
            type="checkbox"
            name="newsletter"
            checked={formData.newsletter}
            onChange={handleChange}
          />
          Subscribe to newsletter
        </label>
      </div>

      {/* Form Actions */}
      <div className="form-actions">
        <button type="submit">Register</button>
        <button type="button" onClick={handleReset}>Reset</button>
      </div>

      {/* Display form data for debugging */}
      <div className="form-preview">
        <h3>Form Data:</h3>
        <pre>{JSON.stringify(formData, null, 2)}</pre>
      </div>
    </form>
  );
}

export default RegistrationForm;
```

## Form Validation

Add validation to provide user feedback:

```jsx
import { useState } from 'react';

function ValidatedForm() {
  const [formData, setFormData] = useState({
    email: '',
    password: '',
    confirmPassword: ''
  });

  const [errors, setErrors] = useState({});
  const [touched, setTouched] = useState({});

  // Validation rules
  const validate = (name, value) => {
    switch (name) {
      case 'email':
        if (!value) return 'Email is required';
        if (!/\S+@\S+\.\S+/.test(value)) return 'Email is invalid';
        return '';

      case 'password':
        if (!value) return 'Password is required';
        if (value.length < 8) return 'Password must be at least 8 characters';
        if (!/(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/.test(value)) {
          return 'Password must contain uppercase, lowercase, and number';
        }
        return '';

      case 'confirmPassword':
        if (!value) return 'Please confirm your password';
        if (value !== formData.password) return 'Passwords do not match';
        return '';

      default:
        return '';
    }
  };

  const handleChange = (e) => {
    const { name, value } = e.target;

    // Update form data
    setFormData(prev => ({
      ...prev,
      [name]: value
    }));

    // Validate field if it has been touched
    if (touched[name]) {
      const error = validate(name, value);
      setErrors(prev => ({
        ...prev,
        [name]: error
      }));
    }
  };

  const handleBlur = (e) => {
    const { name, value } = e.target;

    // Mark field as touched
    setTouched(prev => ({
      ...prev,
      [name]: true
    }));

    // Validate on blur
    const error = validate(name, value);
    setErrors(prev => ({
      ...prev,
      [name]: error
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();

    // Validate all fields
    const newErrors = {};
    Object.keys(formData).forEach(key => {
      const error = validate(key, formData[key]);
      if (error) newErrors[key] = error;
    });

    setErrors(newErrors);
    setTouched({
      email: true,
      password: true,
      confirmPassword: true
    });

    // If no errors, submit the form
    if (Object.keys(newErrors).length === 0) {
      console.log('Form is valid, submitting:', formData);
      alert('Form submitted successfully!');
    }
  };

  return (
    <form onSubmit={handleSubmit} className="validated-form">
      <h2>Sign Up</h2>

      <div className="form-group">
        <label htmlFor="email">Email:</label>
        <input
          type="email"
          id="email"
          name="email"
          value={formData.email}
          onChange={handleChange}
          onBlur={handleBlur}
          className={errors.email && touched.email ? 'error' : ''}
        />
        {errors.email && touched.email && (
          <span className="error-message">{errors.email}</span>
        )}
      </div>

      <div className="form-group">
        <label htmlFor="password">Password:</label>
        <input
          type="password"
          id="password"
          name="password"
          value={formData.password}
          onChange={handleChange}
          onBlur={handleBlur}
          className={errors.password && touched.password ? 'error' : ''}
        />
        {errors.password && touched.password && (
          <span className="error-message">{errors.password}</span>
        )}
      </div>

      <div className="form-group">
        <label htmlFor="confirmPassword">Confirm Password:</label>
        <input
          type="password"
          id="confirmPassword"
          name="confirmPassword"
          value={formData.confirmPassword}
          onChange={handleChange}
          onBlur={handleBlur}
          className={errors.confirmPassword && touched.confirmPassword ? 'error' : ''}
        />
        {errors.confirmPassword && touched.confirmPassword && (
          <span className="error-message">{errors.confirmPassword}</span>
        )}
      </div>

      <button type="submit">Sign Up</button>
    </form>
  );
}

export default ValidatedForm;
```

### CSS for Validation

```css
/* Form Styles */
.validated-form {
  max-width: 400px;
  margin: 0 auto;
  padding: 20px;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

.form-group input {
  width: 100%;
  padding: 8px;
  border: 2px solid #ddd;
  border-radius: 4px;
  font-size: 16px;
}

.form-group input.error {
  border-color: #f44336;
}

.error-message {
  display: block;
  color: #f44336;
  font-size: 14px;
  margin-top: 5px;
}

button[type="submit"] {
  width: 100%;
  padding: 10px;
  background-color: #61dafb;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
}

button[type="submit"]:hover {
  background-color: #4fa8c5;
}
```

## Dynamic Form Fields

Here's how to add/remove form fields dynamically:

```jsx
import { useState } from 'react';

function DynamicForm() {
  const [skills, setSkills] = useState(['']);

  const addSkill = () => {
    setSkills([...skills, '']);
  };

  const removeSkill = (index) => {
    const newSkills = skills.filter((_, i) => i !== index);
    setSkills(newSkills);
  };

  const updateSkill = (index, value) => {
    const newSkills = skills.map((skill, i) =>
      i === index ? value : skill
    );
    setSkills(newSkills);
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log('Skills:', skills.filter(skill => skill.trim() !== ''));
  };

  return (
    <form onSubmit={handleSubmit}>
      <h2>Add Your Skills</h2>

      {skills.map((skill, index) => (
        <div key={index} className="skill-input">
          <input
            type="text"
            value={skill}
            onChange={(e) => updateSkill(index, e.target.value)}
            placeholder={`Skill ${index + 1}`}
          />
          {skills.length > 1 && (
            <button
              type="button"
              onClick={() => removeSkill(index)}
            >
              Remove
            </button>
          )}
        </div>
      ))}

      <button type="button" onClick={addSkill}>
        Add Another Skill
      </button>

      <button type="submit">Submit</button>
    </form>
  );
}

export default DynamicForm;
```

## Practical Exercises

### Exercise 1: Contact Form
Create a contact form with the following fields:
- Name (required)
- Email (required, must be valid email)
- Subject (required)
- Message (required, min 10 characters)
- Add validation and display success message on submit

### Exercise 2: Search Filter Form
Create a product search form with:
- Search text input
- Category dropdown (Electronics, Clothing, Books, All)
- Price range (min and max inputs)
- "In Stock" checkbox
- Display filtered results based on form values

### Exercise 3: Multi-Step Form
Create a 3-step registration wizard:
- Step 1: Personal info (name, email)
- Step 2: Address (street, city, zip)
- Step 3: Preferences (newsletter, theme selection)
- Add "Next", "Previous", and "Submit" buttons
- Show progress indicator

### Exercise 4: File Upload Form
Create a form that handles:
- File input for image upload
- Preview the selected image
- Title and description fields
- Submit all data together

## Common Patterns and Best Practices

### 1. Single Handler for Multiple Fields
```jsx
// Use the 'name' attribute to update the correct field
const handleChange = (e) => {
  const { name, value } = e.target;
  setFormData(prev => ({ ...prev, [name]: value }));
};
```

### 2. Computed Values
```jsx
const [firstName, setFirstName] = useState('');
const [lastName, setLastName] = useState('');
// Computed value, no separate state needed
const fullName = `${firstName} ${lastName}`.trim();
```

### 3. Debouncing Input
For expensive operations (like API calls), debounce the input:

```jsx
import { useState, useEffect } from 'react';

function SearchForm() {
  const [searchTerm, setSearchTerm] = useState('');
  const [debouncedTerm, setDebouncedTerm] = useState('');

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedTerm(searchTerm);
    }, 500); // Wait 500ms after user stops typing

    return () => clearTimeout(timer);
  }, [searchTerm]);

  useEffect(() => {
    if (debouncedTerm) {
      // Perform search with debouncedTerm
      console.log('Searching for:', debouncedTerm);
    }
  }, [debouncedTerm]);

  return (
    <input
      type="text"
      value={searchTerm}
      onChange={(e) => setSearchTerm(e.target.value)}
      placeholder="Search..."
    />
  );
}
```

## Form Data Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant Input
    participant Handler
    participant State
    participant Component

    User->>Input: Types in field
    Input->>Handler: onChange event
    Handler->>State: Update state
    State->>Component: Trigger re-render
    Component->>Input: Update value prop
    Input->>User: Display new value
```

## Key Takeaways

1. **Controlled Components**: React state controls form input values through the `value` prop
2. **onChange Handler**: Required to update state when user types
3. **Single State Object**: Use one state object for multiple form fields
4. **name Attribute**: Essential for identifying which field to update
5. **preventDefault()**: Call on form submission to prevent page reload
6. **Validation**: Implement both real-time and on-submit validation
7. **touched State**: Track which fields have been interacted with
8. **Different Input Types**: Handle text, textarea, select, checkbox, and radio buttons
9. **Form Reset**: Provide ability to clear form back to initial state
10. **User Feedback**: Always show validation errors and success messages

## Common Pitfalls

1. **Forgetting onChange**: Without it, inputs become read-only
2. **Not using preventDefault()**: Form will reload the page on submit
3. **Wrong checkbox handling**: Use `checked` prop, not `value`
4. **Mutating state directly**: Always use setState functions
5. **Missing name attributes**: Can't identify which field triggered the change

## Additional Resources

- [React Forms Documentation](https://react.dev/reference/react-dom/components/input)
- [Controlled vs Uncontrolled Components](https://react.dev/learn/sharing-state-between-components#controlled-and-uncontrolled-components)
- [Form Validation Patterns](https://react.dev/learn/reacting-to-input-with-state)

## Next Steps

In the next lesson, we'll learn how to submit form data to a server using POST requests.

**Continue to:** [Lesson 16 - Making POST Requests](../16-post-requests/README.md)
