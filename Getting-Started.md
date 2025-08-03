
## Getting Started

### Installation

```bash
npm install react-simple-notifications
```

### Basic Setup

1. **Wrap your app with ToastProvider:**

```jsx
import React from 'react';
import { ToastProvider } from 'react-simple-notifications';
import 'react-simple-notifications/dist/index.css';
import MyComponent from './App';

function Root() {
  return (
    <ToastProvider position="top-right" maxToasts={5}>
      <MyComponent/>
    </ToastProvider>
  );
}

export default Root;
```

2. **Use the useToast hook:**

```jsx
import React from 'react';
import { useToast } from 'react-simple-notifications';

function MyComponent() {
  const toast = useToast();

  const handleSuccess = () => {
    toast.success('Operation completed!', 'Success');
  };

  return (
    <button onClick={handleSuccess}>
      Show Success Toast
    </button>
  );
}

export default MyComponent;
```

### First Toast

```jsx
function App() {
  const toast = useToast();

  useEffect(() => {
    // Show welcome message when app loads
    toast.info('Welcome to our app!', 'Hello');
  }, []);

  return <div>Your app content</div>;
}
```

---