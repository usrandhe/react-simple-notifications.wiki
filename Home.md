# React Simple Notifications Wiki

Welcome to the React Simple Notifications documentation! This wiki provides comprehensive guides and examples for using the toast notification component.

## Table of Contents

1. [Home](#home)
2. [Getting Started](#getting-started)
3. [API Reference](#api-reference)
4. [Examples](#examples)
5. [Customization](#customization)
6. [Troubleshooting](#troubleshooting)
7. [Contributing](#contributing)

---

## Home

React Simple Notifications is a lightweight, flexible, and customizable toast notification component library for React applications. It provides an easy-to-use API for displaying success, error, warning, and info messages with smooth animations and full customization support.

### Features

- 🎯 **Simple API** - Easy to integrate with any React app
- 🎨 **4 Toast Types** - Success, Error, Warning, Info
- 📍 **6 Positions** - Top/Bottom + Left/Right/Center
- ⏱️ **Duration Control** - Auto-dismiss or persistent toasts
- 🎭 **Smooth Animations** - CSS transitions with easing
- ♿ **Accessibility** - ARIA labels and keyboard support
- 📱 **Responsive** - Works on all screen sizes
- 🎛️ **Customizable** - Flexible styling and behavior
- 📦 **Lightweight** - Minimal dependencies
- 🔧 **TypeScript** - Full type definitions included

---

## Getting Started

### Installation

```bash
npm install react-simple-notifications
```
**Note:
For SSR frameworks (like Next.js) and all React projects, you must import the CSS file once in your app's entry point (e.g., src/main.jsx, src/index.js, or pages/_app.js for Next.js):**
```
import 'react-simple-notifications/dist/index.css';
```

### Basic Setup

1. **Wrap your app with ToastProvider:**

```jsx
import React from 'react';
import { ToastProvider } from 'react-simple-notifications';
import 'react-simple-notifications/dist/index.css';
import App from './App';

function Root() {
  return (
    <ToastProvider position="top-right" maxToasts={5}>
      <App />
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

## API Reference

### ToastProvider

The ToastProvider component manages toast state and rendering.

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `children` | `ReactNode` | - | **Required.** Your app components |
| `position` | `Position` | `'top-right'` | Where toasts appear |
| `maxToasts` | `number` | `5` | Maximum toasts to show |

#### Position Options

- `'top-right'` - Top right corner
- `'top-left'` - Top left corner  
- `'top-center'` - Top center
- `'bottom-right'` - Bottom right corner
- `'bottom-left'` - Bottom left corner
- `'bottom-center'` - Bottom center

### useToast Hook

Returns an object with methods to show and manage toasts.

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `success` | `(message: string, title?: string) => string` | Show success toast |
| `error` | `(message: string, title?: string) => string` | Show error toast |
| `warning` | `(message: string, title?: string) => string` | Show warning toast |
| `info` | `(message: string, title?: string) => string` | Show info toast |
| `addToast` | `(options: ToastOptions) => string` | Show custom toast |
| `removeToast` | `(id: string) => void` | Remove specific toast |
| `removeAllToasts` | `() => void` | Remove all toasts |

### ToastOptions

Configuration object for custom toasts.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `type` | `'success' \| 'error' \| 'warning' \| 'info'` | - | **Required.** Toast type |
| `message` | `string` | - | **Required.** Toast message |
| `title` | `string` | - | Optional title |
| `duration` | `number` | `5000` | Auto-dismiss time (ms). Set to `0` for persistent |
| `closable` | `boolean` | `true` | Show close button |

---

## Examples

### Basic Toast Types

```jsx
function BasicExample() {
  const toast = useToast();

  return (
    <div>
      <button onClick={() => toast.success('Success message!')}>
        Success
      </button>
      
      <button onClick={() => toast.error('Error message!')}>
        Error
      </button>
      
      <button onClick={() => toast.warning('Warning message!')}>
        Warning
      </button>
      
      <button onClick={() => toast.info('Info message!')}>
        Info
      </button>
    </div>
  );
}
```

### Toast with Title

```jsx
function TitledToasts() {
  const toast = useToast();

  const showSuccess = () => {
    toast.success(
      'Your profile has been updated successfully!',
      'Profile Updated'
    );
  };

  const showError = () => {
    toast.error(
      'Failed to save changes. Please try again.',
      'Save Failed'
    );
  };

  return (
    <div>
      <button onClick={showSuccess}>Update Profile</button>
      <button onClick={showError}>Simulate Error</button>
    </div>
  );
}
```

### Custom Duration

```jsx
function CustomDuration() {
  const toast = useToast();

  const showQuick = () => {
    toast.addToast({
      type: 'info',
      message: 'This disappears quickly!',
      duration: 2000 // 2 seconds
    });
  };

  const showSlow = () => {
    toast.addToast({
      type: 'warning',
      message: 'This stays longer...',
      duration: 10000 // 10 seconds
    });
  };

  const showPersistent = () => {
    toast.addToast({
      type: 'error',
      message: 'This stays until you close it',
      title: 'Persistent Toast',
      duration: 0 // No auto-dismiss
    });
  };

  return (
    <div>
      <button onClick={showQuick}>Quick (2s)</button>
      <button onClick={showSlow}>Slow (10s)</button>
      <button onClick={showPersistent}>Persistent</button>
    </div>
  );
}
```

### Form Validation Example

```jsx
function FormExample() {
  const toast = useToast();
  const [email, setEmail] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    
    if (!email) {
      toast.error('Please enter your email address', 'Validation Error');
      return;
    }
    
    if (!email.includes('@')) {
      toast.warning('Please enter a valid email address', 'Invalid Email');
      return;
    }

    // Simulate API call
    setTimeout(() => {
      toast.success('Welcome! Check your email for confirmation.', 'Account Created');
    }, 1000);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Enter your email"
      />
      <button type="submit">Sign Up</button>
    </form>
  );
}
```

### Different Positions

```jsx
function PositionExample() {
  return (
    <div>
      <ToastProvider position="top-left">
        <ComponentWithTopLeftToasts />
      </ToastProvider>
      
      <ToastProvider position="bottom-center">
        <ComponentWithBottomCenterToasts />
      </ToastProvider>
    </div>
  );
}
```

### Managing Toast State

```jsx
function ToastManager() {
  const toast = useToast();
  const [toastId, setToastId] = useState(null);

  const showPersistent = () => {
    const id = toast.addToast({
      type: 'info',
      message: 'This is a managed toast',
      duration: 0
    });
    setToastId(id);
  };

  const removeSpecific = () => {
    if (toastId) {
      toast.removeToast(toastId);
      setToastId(null);
    }
  };

  const clearAll = () => {
    toast.removeAllToasts();
    setToastId(null);
  };

  return (
    <div>
      <button onClick={showPersistent}>Show Persistent</button>
      <button onClick={removeSpecific} disabled={!toastId}>
        Remove Specific
      </button>
      <button onClick={clearAll}>Clear All</button>
    </div>
  );
}
```

---

## Customization

### CSS Customization

You can override the default styles by targeting the CSS classes:

```css
/* Custom toast background */
.toast {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

/* Custom success toast */
.toast--success {
  border-left-color: #00ff88;
}

.toast--success .toast__icon {
  background-color: #00ff88;
}

/* Custom animations */
.toast {
  transition: all 0.5s ease-in-out;
}

/* Dark theme */
.dark .toast {
  background: #374151;
  border-color: #4b5563;
  color: #f9fafb;
}

.dark .toast__title {
  color: #f9fafb;
}

.dark .toast__message {
  color: #d1d5db;
}
```

### Custom Toast Component

For advanced customization, you can create wrapper functions:

```jsx
function useCustomToast() {
  const toast = useToast();

  const successWithSound = (message, title) => {
    // Play sound
    new Audio('/success.mp3').play();
    return toast.success(message, title);
  };

  const errorWithLogging = (message, title, error) => {
    // Log error to service
    console.error('Toast Error:', error);
    return toast.error(message, title);
  };

  return {
    ...toast,
    successWithSound,
    errorWithLogging
  };
}
```

### Theming

```jsx
// Theme context
const ThemeContext = createContext();

function ThemedToastProvider({ children, theme }) {
  return (
    <ThemeContext.Provider value={theme}>
      <div className={`theme-${theme}`}>
        <ToastProvider position="top-right">
          {children}
        </ToastProvider>
      </div>
    </ThemeContext.Provider>
  );
}
```

---

## Troubleshooting

### Common Issues

#### Toasts not showing

1. **Missing ToastProvider**: Ensure your app is wrapped with `<ToastProvider>`
2. **Z-index issues**: The toast container uses `z-index: 9999`. If it's behind other elements, increase the z-index in CSS
3. **Position conflicts**: Check if other fixed/absolute positioned elements are covering the toasts

#### TypeScript errors

1. **Missing types**: Ensure you have `@types/react` installed
2. **Import errors**: Use named imports: `import { useToast } from 'react-simple-notifications'`

#### Styling issues

1. **CSS not loading**: Ensure CSS files are imported correctly by the bundler
2. **Style conflicts**: Check for CSS specificity issues with your existing styles

### Performance

#### Too many toasts

```jsx
// Limit maximum toasts
<ToastProvider maxToasts={3}>
  <App />
</ToastProvider>
```

#### Memory leaks

```jsx
function Component() {
  const toast = useToast();

  useEffect(() => {
    const id = toast.info('Component mounted');
    
    // Clean up on unmount
    return () => toast.removeToast(id);
  }, []);
}
```

### Browser Support

- ✅ Chrome 70+
- ✅ Firefox 65+
- ✅ Safari 12+
- ✅ Edge 79+
- ❌ Internet Explorer (not supported)

---

## Contributing

We welcome contributions! Here's how you can help:

### Development Setup

1. **Clone the repository:**
```bash
git clone https://github.com/yourusername/react-simple-notifications.git
cd react-simple-notifications
```

2. **Install dependencies:**
```bash
npm install
```

3. **Start development:**
```bash
npm run dev
```

4. **Build the package:**
```bash
npm run build
```

### Contribution Guidelines

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/amazing-feature`
3. **Make** your changes
4. **Add** tests if applicable
5. **Commit** your changes: `git commit -m 'Add amazing feature'`
6. **Push** to the branch: `git push origin feature/amazing-feature`
7. **Open** a Pull Request

### Code Style

- Use TypeScript for all new code
- Follow existing code formatting
- Add JSDoc comments for public APIs
- Write tests for new features
- Update documentation

### Reporting Issues

When reporting issues, please include:

- React version
- Browser and version
- Minimal reproduction code
- Expected vs actual behavior
- Screenshots if applicable

### Feature Requests

We're always open to new ideas! Please:

- Check existing issues first
- Provide detailed use cases
- Consider backwards compatibility
- Be willing to help implement

---

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Support

- 📖 **Documentation**: Check this wiki
- 🐛 **Issues**: [GitHub Issues](https://github.com/yourusername/react-simple-notifications/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/yourusername/react-simple-notifications/discussions)

---
