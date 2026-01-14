# Lesson 16: Making POST Requests

## Learning Objectives

By the end of this lesson, you will be able to:
- Understand the difference between GET and POST requests
- Send POST requests using the Fetch API
- Submit form data to a REST API
- Handle loading states during POST requests
- Manage success and error responses
- Implement optimistic UI updates
- Work with different data formats (JSON, FormData)

## Introduction

In previous lessons, we learned how to fetch data (GET requests) and create forms. Now we'll combine these concepts to send data to a server using POST requests. This is essential for creating, updating, and deleting resources in your applications.

## HTTP Methods Overview

```mermaid
graph TD
    A[HTTP Methods] --> B[GET]
    A --> C[POST]
    A --> D[PUT/PATCH]
    A --> E[DELETE]

    B --> B1[Retrieve data]
    C --> C1[Create new resource]
    D --> D1[Update existing resource]
    E --> E1[Delete resource]

    style C fill:#61dafb
    style C1 fill:#61dafb
```

## Basic POST Request

Here's a simple example of sending data to a server:

```jsx
import { useState } from 'react';

function CreatePost() {
  const [title, setTitle] = useState('');
  const [body, setBody] = useState('');
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState(null);
  const [success, setSuccess] = useState(false);

  const handleSubmit = async (e) => {
    e.preventDefault();

    // Reset states
    setIsLoading(true);
    setError(null);
    setSuccess(false);

    try {
      // Make POST request
      const response = await fetch('https://jsonplaceholder.typicode.com/posts', {
        method: 'POST', // Specify the HTTP method
        headers: {
          'Content-Type': 'application/json', // Tell server we're sending JSON
        },
        body: JSON.stringify({
          title: title,
          body: body,
          userId: 1
        })
      });

      // Check if request was successful
      if (!response.ok) {
        throw new Error('Failed to create post');
      }

      // Parse response
      const data = await response.json();
      console.log('Created post:', data);

      // Show success message
      setSuccess(true);

      // Clear form
      setTitle('');
      setBody('');

    } catch (err) {
      setError(err.message);
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <div className="create-post">
      <h2>Create New Post</h2>

      {/* Success Message */}
      {success && (
        <div className="success-message">
          Post created successfully!
        </div>
      )}

      {/* Error Message */}
      {error && (
        <div className="error-message">
          Error: {error}
        </div>
      )}

      <form onSubmit={handleSubmit}>
        <div className="form-group">
          <label htmlFor="title">Title:</label>
          <input
            type="text"
            id="title"
            value={title}
            onChange={(e) => setTitle(e.target.value)}
            required
            disabled={isLoading}
          />
        </div>

        <div className="form-group">
          <label htmlFor="body">Body:</label>
          <textarea
            id="body"
            value={body}
            onChange={(e) => setBody(e.target.value)}
            required
            disabled={isLoading}
            rows="6"
          />
        </div>

        <button type="submit" disabled={isLoading}>
          {isLoading ? 'Creating...' : 'Create Post'}
        </button>
      </form>
    </div>
  );
}

export default CreatePost;
```

## POST Request Flow

```mermaid
sequenceDiagram
    participant User
    participant Form
    participant React
    participant Server
    participant State

    User->>Form: Fill form & submit
    Form->>React: handleSubmit()
    React->>State: setIsLoading(true)
    React->>Server: POST request with data

    alt Success
        Server->>React: 200 OK + response data
        React->>State: setSuccess(true)
        React->>Form: Clear form fields
    else Error
        Server->>React: Error response
        React->>State: setError(message)
    end

    React->>State: setIsLoading(false)
    State->>User: Show result
```

## Complete CRUD Example

Here's a full example with Create, Read, Update, and Delete operations:

```jsx
import { useState, useEffect } from 'react';

function BlogManager() {
  const [posts, setPosts] = useState([]);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState(null);

  // Form state
  const [formData, setFormData] = useState({
    id: null,
    title: '',
    body: ''
  });

  const [isEditing, setIsEditing] = useState(false);

  // Fetch all posts (GET)
  useEffect(() => {
    fetchPosts();
  }, []);

  const fetchPosts = async () => {
    setIsLoading(true);
    try {
      const response = await fetch('https://jsonplaceholder.typicode.com/posts?_limit=5');
      if (!response.ok) throw new Error('Failed to fetch posts');
      const data = await response.json();
      setPosts(data);
    } catch (err) {
      setError(err.message);
    } finally {
      setIsLoading(false);
    }
  };

  // Create new post (POST)
  const createPost = async (postData) => {
    try {
      const response = await fetch('https://jsonplaceholder.typicode.com/posts', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(postData)
      });

      if (!response.ok) throw new Error('Failed to create post');

      const newPost = await response.json();

      // Add new post to state (optimistic update)
      setPosts(prevPosts => [newPost, ...prevPosts]);

      return newPost;
    } catch (err) {
      throw new Error(err.message);
    }
  };

  // Update existing post (PUT)
  const updatePost = async (id, postData) => {
    try {
      const response = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`, {
        method: 'PUT',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(postData)
      });

      if (!response.ok) throw new Error('Failed to update post');

      const updatedPost = await response.json();

      // Update post in state
      setPosts(prevPosts =>
        prevPosts.map(post => post.id === id ? updatedPost : post)
      );

      return updatedPost;
    } catch (err) {
      throw new Error(err.message);
    }
  };

  // Delete post (DELETE)
  const deletePost = async (id) => {
    // Confirm before deleting
    if (!window.confirm('Are you sure you want to delete this post?')) {
      return;
    }

    try {
      const response = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`, {
        method: 'DELETE'
      });

      if (!response.ok) throw new Error('Failed to delete post');

      // Remove post from state
      setPosts(prevPosts => prevPosts.filter(post => post.id !== id));

    } catch (err) {
      setError(err.message);
    }
  };

  // Handle form submission
  const handleSubmit = async (e) => {
    e.preventDefault();
    setIsLoading(true);
    setError(null);

    try {
      if (isEditing) {
        // Update existing post
        await updatePost(formData.id, {
          title: formData.title,
          body: formData.body,
          userId: 1
        });
      } else {
        // Create new post
        await createPost({
          title: formData.title,
          body: formData.body,
          userId: 1
        });
      }

      // Reset form
      setFormData({ id: null, title: '', body: '' });
      setIsEditing(false);

    } catch (err) {
      setError(err.message);
    } finally {
      setIsLoading(false);
    }
  };

  // Load post data into form for editing
  const handleEdit = (post) => {
    setFormData({
      id: post.id,
      title: post.title,
      body: post.body
    });
    setIsEditing(true);
    // Scroll to form
    window.scrollTo({ top: 0, behavior: 'smooth' });
  };

  // Cancel editing
  const handleCancel = () => {
    setFormData({ id: null, title: '', body: '' });
    setIsEditing(false);
  };

  return (
    <div className="blog-manager">
      <h1>Blog Post Manager</h1>

      {/* Error Display */}
      {error && (
        <div className="error-message">
          {error}
          <button onClick={() => setError(null)}>×</button>
        </div>
      )}

      {/* Form Section */}
      <div className="form-section">
        <h2>{isEditing ? 'Edit Post' : 'Create New Post'}</h2>
        <form onSubmit={handleSubmit}>
          <div className="form-group">
            <label htmlFor="title">Title:</label>
            <input
              type="text"
              id="title"
              value={formData.title}
              onChange={(e) => setFormData({ ...formData, title: e.target.value })}
              required
              disabled={isLoading}
            />
          </div>

          <div className="form-group">
            <label htmlFor="body">Body:</label>
            <textarea
              id="body"
              value={formData.body}
              onChange={(e) => setFormData({ ...formData, body: e.target.value })}
              required
              disabled={isLoading}
              rows="5"
            />
          </div>

          <div className="form-actions">
            <button type="submit" disabled={isLoading}>
              {isLoading ? 'Saving...' : (isEditing ? 'Update Post' : 'Create Post')}
            </button>
            {isEditing && (
              <button type="button" onClick={handleCancel} disabled={isLoading}>
                Cancel
              </button>
            )}
          </div>
        </form>
      </div>

      {/* Posts List */}
      <div className="posts-section">
        <h2>All Posts</h2>
        {isLoading && <p>Loading...</p>}

        <div className="posts-list">
          {posts.map(post => (
            <div key={post.id} className="post-card">
              <h3>{post.title}</h3>
              <p>{post.body}</p>
              <div className="post-actions">
                <button onClick={() => handleEdit(post)}>Edit</button>
                <button onClick={() => deletePost(post.id)}>Delete</button>
              </div>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}

export default BlogManager;
```

## Handling Different Response Types

### JSON Response
```jsx
const response = await fetch(url, options);
const data = await response.json(); // Parse JSON
```

### Text Response
```jsx
const response = await fetch(url, options);
const text = await response.text(); // Get plain text
```

### Blob Response (for files)
```jsx
const response = await fetch(url, options);
const blob = await response.blob(); // Get binary data
```

## Sending Different Data Formats

### 1. JSON Data (Most Common)
```jsx
fetch(url, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({ name: 'John', age: 30 })
});
```

### 2. Form Data (for file uploads)
```jsx
const formData = new FormData();
formData.append('username', 'john_doe');
formData.append('avatar', fileInput.files[0]);

fetch(url, {
  method: 'POST',
  // No Content-Type header needed, browser sets it automatically
  body: formData
});
```

### 3. URL Encoded Data
```jsx
const params = new URLSearchParams();
params.append('username', 'john_doe');
params.append('password', 'secret');

fetch(url, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: params
});
```

## File Upload Example

```jsx
import { useState } from 'react';

function FileUpload() {
  const [file, setFile] = useState(null);
  const [preview, setPreview] = useState(null);
  const [uploading, setUploading] = useState(false);
  const [uploadStatus, setUploadStatus] = useState('');

  const handleFileSelect = (e) => {
    const selectedFile = e.target.files[0];

    if (selectedFile) {
      setFile(selectedFile);

      // Create preview for images
      if (selectedFile.type.startsWith('image/')) {
        const reader = new FileReader();
        reader.onloadend = () => {
          setPreview(reader.result);
        };
        reader.readAsDataURL(selectedFile);
      }
    }
  };

  const handleUpload = async (e) => {
    e.preventDefault();

    if (!file) {
      alert('Please select a file');
      return;
    }

    // Create FormData object
    const formData = new FormData();
    formData.append('file', file);
    formData.append('description', 'Uploaded from React');

    setUploading(true);
    setUploadStatus('');

    try {
      const response = await fetch('https://api.example.com/upload', {
        method: 'POST',
        body: formData
        // Note: Don't set Content-Type header for FormData
        // Browser will set it automatically with the correct boundary
      });

      if (!response.ok) {
        throw new Error('Upload failed');
      }

      const data = await response.json();
      setUploadStatus('File uploaded successfully!');
      console.log('Upload response:', data);

      // Reset form
      setFile(null);
      setPreview(null);

    } catch (error) {
      setUploadStatus(`Error: ${error.message}`);
    } finally {
      setUploading(false);
    }
  };

  return (
    <div className="file-upload">
      <h2>Upload File</h2>

      <form onSubmit={handleUpload}>
        <input
          type="file"
          onChange={handleFileSelect}
          accept="image/*"
          disabled={uploading}
        />

        {preview && (
          <div className="preview">
            <img src={preview} alt="Preview" style={{ maxWidth: '300px' }} />
          </div>
        )}

        {file && (
          <div className="file-info">
            <p>File: {file.name}</p>
            <p>Size: {(file.size / 1024).toFixed(2)} KB</p>
            <p>Type: {file.type}</p>
          </div>
        )}

        <button type="submit" disabled={!file || uploading}>
          {uploading ? 'Uploading...' : 'Upload'}
        </button>
      </form>

      {uploadStatus && (
        <div className={uploadStatus.includes('Error') ? 'error' : 'success'}>
          {uploadStatus}
        </div>
      )}
    </div>
  );
}

export default FileUpload;
```

## Custom Hook for POST Requests

Create a reusable hook for API requests:

```jsx
import { useState } from 'react';

function usePostRequest() {
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState(null);
  const [data, setData] = useState(null);

  const postData = async (url, body, options = {}) => {
    setIsLoading(true);
    setError(null);
    setData(null);

    try {
      const response = await fetch(url, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          ...options.headers
        },
        body: JSON.stringify(body),
        ...options
      });

      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }

      const responseData = await response.json();
      setData(responseData);
      return responseData;

    } catch (err) {
      setError(err.message);
      throw err;
    } finally {
      setIsLoading(false);
    }
  };

  return { postData, isLoading, error, data };
}

// Usage
function CreateUser() {
  const { postData, isLoading, error } = usePostRequest();

  const handleSubmit = async (e) => {
    e.preventDefault();

    try {
      const result = await postData('https://api.example.com/users', {
        name: 'John Doe',
        email: 'john@example.com'
      });
      console.log('User created:', result);
    } catch (err) {
      console.error('Failed to create user');
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      {/* form fields */}
      {error && <div className="error">{error}</div>}
      <button disabled={isLoading}>
        {isLoading ? 'Creating...' : 'Create User'}
      </button>
    </form>
  );
}
```

## Error Handling Best Practices

```jsx
const handleSubmit = async (e) => {
  e.preventDefault();

  try {
    const response = await fetch(url, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(formData)
    });

    // Check HTTP status
    if (!response.ok) {
      // Try to get error message from response
      const errorData = await response.json().catch(() => null);
      throw new Error(errorData?.message || `HTTP error! status: ${response.status}`);
    }

    const data = await response.json();
    // Handle success

  } catch (err) {
    // Network error or other issues
    if (err.name === 'TypeError' && err.message === 'Failed to fetch') {
      setError('Network error. Please check your connection.');
    } else {
      setError(err.message);
    }
  }
};
```

## Practical Exercises

### Exercise 1: Todo App with POST
Create a todo application that:
- Adds new todos via POST request
- Displays all todos
- Marks todos as complete (PUT request)
- Deletes todos (DELETE request)
- Uses JSONPlaceholder API for testing

### Exercise 2: Comment System
Build a comment system with:
- Form to add new comments
- Display list of comments
- Edit existing comments
- Delete comments with confirmation
- Show loading state while posting

### Exercise 3: User Registration
Create a registration form that:
- Collects: username, email, password, confirm password
- Validates all fields before submission
- Sends POST request to API
- Shows success message with registered user data
- Handles validation errors from server

### Exercise 4: Image Upload Gallery
Build an image upload feature:
- File input with image preview
- Upload to server (use a test API or mock)
- Display uploaded images in a gallery
- Show upload progress (bonus)
- Allow deletion of uploaded images

## Key Takeaways

1. **POST Method**: Use `method: 'POST'` in fetch options
2. **Headers**: Set `Content-Type: application/json` for JSON data
3. **Body**: Use `JSON.stringify()` to convert objects to JSON
4. **Async/Await**: Use try-catch for error handling
5. **Loading States**: Track loading state to disable form during submission
6. **Error Handling**: Check `response.ok` and handle network errors
7. **Success Feedback**: Show success messages to users
8. **Form Reset**: Clear form after successful submission
9. **Optimistic Updates**: Update UI before server confirms (optional)
10. **HTTP Methods**: POST (create), PUT (replace), PATCH (update), DELETE (remove)

## Common Pitfalls

1. **Forgetting JSON.stringify()**: Body must be a string, not object
2. **Missing Content-Type**: Server won't know how to parse data
3. **Not checking response.ok**: 404/500 errors won't throw automatically
4. **Mutating state**: Always use setState functions
5. **No error handling**: Always wrap fetch in try-catch
6. **Not preventing default**: Form will reload page without preventDefault()
7. **Setting Content-Type for FormData**: Browser does this automatically

## HTTP Status Codes Reference

- **200 OK**: Request succeeded
- **201 Created**: Resource created successfully
- **400 Bad Request**: Invalid data sent
- **401 Unauthorized**: Authentication required
- **403 Forbidden**: Not allowed to access
- **404 Not Found**: Resource doesn't exist
- **500 Internal Server Error**: Server error

## Additional Resources

- [Fetch API Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [HTTP Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
- [FormData API](https://developer.mozilla.org/en-US/docs/Web/API/FormData)
- [JSONPlaceholder - Free API for Testing](https://jsonplaceholder.typicode.com/)

## Next Steps

Now that you can send data to servers, the next lesson covers how to redirect users after successful form submissions.

**Continue to:** [Lesson 17 - Programmatic Redirects](../17-redirects/README.md)
