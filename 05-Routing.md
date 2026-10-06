# 1. React Router: routes, nested routes, parameters, navigation, protected routes



---

.\
.\
.\
.\
.

---

# 1. React Router: routes, nested routes, parameters, navigation, protected routes

Routing in React enables single-page applications (SPAs) to update the view dynamically without reloading the entire page. **React Router** is the industry-standard library for managing client-side navigation, URL parameters, nested layouts, and access control.

---

## 1. Setup & Key Components

React Router tracks browser location and renders UI components based on the current URL.

### Fundamental Building Blocks

* **`BrowserRouter` / `createBrowserRouter**`: Connects your application to the browser's address bar.
* **`Routes` & `Route**`: Map specific URL paths to React components.
* **`Link` / `NavLink**`: Used for client-side navigation instead of standard HTML `<a>` tags (which trigger a full page reload).

```jsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';

function Home() { return <h2>Home Page</h2>; }
function About() { return <h2>About Page</h2>; }

export default function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link> | <Link to="/about">About</Link>
      </nav>

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </BrowserRouter>
  );
}

```

---

## 2. Nested Routes & `<Outlet/>`

Nested routing allows sub-components to render inside parent components while maintaining a persistent layout (e.g., sticky sidebars or tabbed dashboards).

* **`Outlet`**: Acts as a placeholder in a parent route component where matching child routes render.

```jsx
import { Routes, Route, Outlet, Link } from 'react-router-dom';

// Parent Layout Component
function Dashboard() {
  return (
    <div className="dashboard-layout">
      <aside>
        <Link to="profile">Profile</Link>
        <Link to="settings">Settings</Link>
      </aside>
      <main>
        {/* Child routes render right here */}
        <Outlet />
      </main>
    </div>
  );
}

function Profile() { return <h3>User Profile</h3>; }
function Settings() { return <h3>User Settings</h3>; }

// Route Definition
<Routes>
  <Route path="/dashboard" element={<Dashboard />}>
    {/* Resolves to /dashboard/profile */}
    <Route path="profile" element={<Profile />} />
    {/* Resolves to /dashboard/settings */}
    <Route path="settings" element={<Settings />} />
  </Route>
</Routes>

```

---

## 3. Route Parameters & Query Strings

Dynamic routes pass variables directly inside the URL path or search query.

### Dynamic URL Parameters (`useParams`)

Use a colon `:` syntax in the `path` definition to capture dynamic values:

```jsx
import { Route, useParams } from 'react-router-dom';

function UserProfile() {
  // Extract route parameters defined as :userId
  const { userId } = useParams();
  return <h2>Displaying Profile for User ID: {userId}</h2>;
}

// Route Setup
<Route path="/users/:userId" element={<UserProfile />} />

```

### Search Query Parameters (`useSearchParams`)

For reading and writing query strings (e.g., `/products?category=shoes&sort=asc`):

```jsx
import { useSearchParams } from 'react-router-dom';

function ProductList() {
  const [searchParams, setSearchParams] = useSearchParams();
  const category = searchParams.get('category');

  return (
    <div>
      <h3>Category: {category}</h3>
      <button onClick={() => setSearchParams({ category: 'shoes' })}>
        Filter Shoes
      </button>
    </div>
  );
}

```

---

## 4. Programmatic Navigation

To navigate programmatically (e.g., after a form submission or API response), use the `useNavigate` hook.

```jsx
import { useNavigate } from 'react-router-dom';

function LoginForm() {
  const navigate = useNavigate();

  const handleLogin = async (e) => {
    e.preventDefault();
    // Simulate successful authentication logic
    await apiLogin();
    
    // Redirect to dashboard (use { replace: true } to overwrite history entry)
    navigate('/dashboard', { replace: true });
  };

  return <form onSubmit={handleLogin}><button type="submit">Log In</button></form>;
}

```

---

## 5. Protected / Private Routes

Protected routes restrict access to authenticated users by checking auth state before rendering the component or redirecting to a login page.

### Pattern Implementation using `<Navigate/>`

```jsx
import { Navigate, Outlet } from 'react-router-dom';

// Wrapper component to guard protected paths
function ProtectedRoute({ isAuthenticated }) {
  if (!isAuthenticated) {
    // Redirect to /login if user is not authenticated
    return <Navigate to="/login" replace />;
  }

  // Render child routes via Outlet if authenticated
  return <Outlet />;
}

// Route Configuration
<Routes>
  {/* Public Routes */}
  <Route path="/login" element={<Login />} />

  {/* Protected Group */}
  <Route element={<ProtectedRoute isAuthenticated={userLoggedIn} />}>
    <Route path="/dashboard" element={<Dashboard />} />
    <Route path="/account" element={<Account />} />
  </Route>
</Routes>

```

