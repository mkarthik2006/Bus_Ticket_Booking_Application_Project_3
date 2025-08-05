# Bus Ticket Booking System - Frontend Components Documentation

## Overview
This document provides comprehensive documentation for all React components in the Bus Ticket Booking System frontend. The frontend is built using React 19, React Router, Bootstrap, and Axios for API communication.

## Table of Contents
- [Core Components](#core-components)
- [Authentication Components](#authentication-components)
- [Dashboard Components](#dashboard-components)
- [Booking Components](#booking-components)
- [Admin Components](#admin-components)
- [Utility Components](#utility-components)
- [Common Props and Patterns](#common-props-and-patterns)
- [State Management](#state-management)
- [API Integration](#api-integration)

## Core Components

### App Component
The main application component that handles routing and global layout.

**File:** `src/App.js`

**Purpose:** 
- Defines application routes
- Manages global navigation structure
- Handles route protection

**Routes:**
```javascript
// Public Routes
/                    -> Home
/login              -> Login
/register           -> Register
/search             -> SearchResults
/booking            -> Booking
/payment            -> Payment
/seat-selection/:busId -> SeatSelection
/guest-dashboard    -> GuestDashboard

// User Routes (authenticated)
/user-dashboard     -> UserDashboard
/user-profile       -> UserProfile

// Admin Routes (ADMIN role required)
/admin/dashboard    -> AdminDashboard
/admin/buses        -> Buses
/admin/buses/new    -> NewBus
/admin/buses/edit/:id -> EditBus
/admin/cities       -> Cities
/admin/cities/new   -> NewCity
/admin/bookings     -> Bookings
/admin/payments     -> Payments
/admin/users        -> Users
```

**Usage Example:**
```jsx
import App from './App';
import { BrowserRouter } from 'react-router-dom';

function Index() {
  return (
    <BrowserRouter>
      <App />
    </BrowserRouter>
  );
}
```

### Navbar Component
Navigation bar component with authentication-aware menu items.

**File:** `src/components/Navbar.js`

**Props:** None (uses global state)

**Features:**
- Dynamic menu based on user role
- JWT token management
- Logout functionality
- Responsive design with Bootstrap

**State:**
```javascript
const [userDetails, setUserDetails] = useState(null);
```

**Usage Example:**
```jsx
import Navbar from './components/Navbar';

function App() {
  return (
    <>
      <Navbar />
      {/* Other components */}
    </>
  );
}
```

**Methods:**
- `handleLogout()`: Clears token and redirects to login

### Home Component
Landing page with bus search functionality.

**File:** `src/components/Home.js`

**Props:** None

**Features:**
- City selection dropdowns using react-select
- Date picker for travel date
- Bus search functionality
- Welcome message display

**State:**
```javascript
const [search, setSearch] = useState({ 
  from: null, 
  to: null, 
  date: '' 
});
const [welcomeMessage, setWelcomeMessage] = useState('Welcome to Bus Ticket Booking');
const [cities, setCities] = useState([]);
```

**Methods:**
- `handleFromChange(selectedOption)`: Updates departure city
- `handleToChange(selectedOption)`: Updates destination city
- `handleDateChange(e)`: Updates travel date
- `handleSearch()`: Initiates bus search

**Usage Example:**
```jsx
import Home from './components/Home';

function App() {
  return <Home />;
}
```

**API Calls:**
- `GET /api/view/` - Fetch welcome message
- `GET /api/cities` - Fetch available cities
- `GET /api/buses/search` - Search buses

## Authentication Components

### Login Component
User authentication form.

**File:** `src/components/Login.js`

**Props:** None

**Features:**
- Email/password form validation
- JWT token storage
- Role-based redirection
- Error handling

**State:**
```javascript
const [formData, setFormData] = useState({
  email: '',
  password: ''
});
const [error, setError] = useState('');
const [loading, setLoading] = useState(false);
```

**Methods:**
- `handleChange(e)`: Updates form fields
- `handleSubmit(e)`: Submits login form

**Usage Example:**
```jsx
import Login from './components/Login';

function AuthPage() {
  return <Login />;
}
```

**API Calls:**
- `POST /api/users/login` - Authenticate user

### Register Component
User registration form.

**File:** `src/components/Register.js`

**Props:** None

**Features:**
- Multi-field registration form
- Input validation
- Password confirmation
- Success/error messaging

**State:**
```javascript
const [formData, setFormData] = useState({
  name: '',
  email: '',
  password: '',
  confirmPassword: '',
  role: 'USER'
});
const [errors, setErrors] = useState({});
const [success, setSuccess] = useState('');
```

**Validation Rules:**
- Name: Required, minimum 2 characters
- Email: Required, valid email format
- Password: Required, minimum 8 characters
- Confirm Password: Must match password

**Methods:**
- `handleChange(e)`: Updates form fields
- `validateForm()`: Validates all form fields
- `handleSubmit(e)`: Submits registration form

**API Calls:**
- `POST /api/users/register` - Register new user

## Dashboard Components

### UserDashboard Component
Main dashboard for authenticated users.

**File:** `src/components/UserDashboard.js`

**Props:** None (uses authentication context)

**Features:**
- Recent bookings display
- Upcoming trips
- Quick actions
- User statistics

**State:**
```javascript
const [bookings, setBookings] = useState([]);
const [loading, setLoading] = useState(true);
const [user, setUser] = useState(null);
```

**Methods:**
- `fetchUserBookings()`: Loads user's bookings
- `handleCancelBooking(bookingId)`: Cancels a booking
- `downloadPDF(bookingId)`: Downloads booking receipt

**Usage Example:**
```jsx
import UserDashboard from './components/UserDashboard';

function UserArea() {
  return <UserDashboard />;
}
```

**API Calls:**
- `GET /api/bookings/user` - Fetch user bookings
- `GET /api/users/current` - Get current user info
- `DELETE /api/bookings/{id}` - Cancel booking

### AdminDashboard Component
Administrative dashboard with system overview.

**File:** `src/components/AdminDashboard.js`

**Props:** None

**Features:**
- System statistics
- Recent activity
- Quick management actions
- Data visualization

**State:**
```javascript
const [stats, setStats] = useState({
  totalBuses: 0,
  totalUsers: 0,
  totalBookings: 0
});
const [recentBookings, setRecentBookings] = useState([]);
const [buses, setBuses] = useState([]);
```

**Methods:**
- `fetchDashboardData()`: Loads dashboard statistics
- `handleQuickAction(action)`: Performs quick actions

**API Calls:**
- `GET /api/admin/dashboard` - Fetch dashboard data

### GuestDashboard Component
Dashboard for non-authenticated users.

**File:** `src/components/GuestDashboard.js`

**Props:** None

**Features:**
- Public bus information
- Popular routes
- Registration prompts
- Limited functionality preview

**State:**
```javascript
const [popularRoutes, setPopularRoutes] = useState([]);
const [featuredBuses, setFeaturedBuses] = useState([]);
```

## Booking Components

### Booking Component
Main booking form for creating reservations.

**File:** `src/components/Booking.js`

**Props:** 
- `busId` (optional): Pre-selected bus ID
- `searchParams` (optional): Search parameters from previous page

**Features:**
- Multi-step booking process
- Passenger information collection
- Seat selection integration
- Price calculation

**State:**
```javascript
const [selectedBus, setSelectedBus] = useState(null);
const [passengers, setPassengers] = useState([]);
const [boardingPoint, setBoardingPoint] = useState('');
const [droppingPoint, setDroppingPoint] = useState('');
const [totalPrice, setTotalPrice] = useState(0);
const [currentStep, setCurrentStep] = useState(1);
```

**Steps:**
1. Bus selection
2. Passenger details
3. Boarding/dropping points
4. Review and confirm

**Methods:**
- `addPassenger()`: Adds new passenger form
- `removePassenger(index)`: Removes passenger
- `handlePassengerChange(index, field, value)`: Updates passenger data
- `calculateTotal()`: Calculates total booking price
- `handleSubmit()`: Submits booking

**Usage Example:**
```jsx
import Booking from './components/Booking';

function BookingPage() {
  const { busId } = useParams();
  return <Booking busId={busId} />;
}
```

**API Calls:**
- `GET /api/buses/{id}` - Get bus details
- `POST /api/bookings` - Create booking

### SeatSelection Component
Interactive seat selection interface.

**File:** `src/components/SeatSelection.js`

**Props:**
- `busId` (required): Bus ID for seat layout
- `onSeatSelect` (optional): Callback for seat selection

**Features:**
- Visual seat map
- Available/booked seat indicators
- Multiple seat selection
- Real-time availability updates

**State:**
```javascript
const [seats, setSeats] = useState([]);
const [selectedSeats, setSelectedSeats] = useState([]);
const [busInfo, setBusInfo] = useState(null);
const [maxRows, setMaxRows] = useState(10);
```

**Methods:**
- `fetchSeatLayout()`: Loads seat configuration
- `handleSeatClick(seatId)`: Toggles seat selection
- `confirmSelection()`: Confirms selected seats

**Seat Status Types:**
- `AVAILABLE`: Green - Can be selected
- `BOOKED`: Red - Already reserved
- `SELECTED`: Blue - Currently selected by user
- `MAINTENANCE`: Gray - Out of service

**Usage Example:**
```jsx
import SeatSelection from './components/SeatSelection';

function SeatSelectionPage() {
  const { busId } = useParams();
  
  const handleSeatSelect = (seats) => {
    console.log('Selected seats:', seats);
  };
  
  return (
    <SeatSelection 
      busId={busId} 
      onSeatSelect={handleSeatSelect} 
    />
  );
}
```

**API Calls:**
- `GET /api/buses/{busId}/seats` - Get seat layout
- `POST /api/buses/{busId}/seats/book` - Book selected seats

### SearchResults Component
Display search results for bus queries.

**File:** `src/components/SearchResults.js`

**Props:**
- `searchParams` (optional): Search criteria from URL params

**Features:**
- Bus listing with details
- Sorting and filtering options
- Price comparison
- Direct booking links

**State:**
```javascript
const [buses, setBuses] = useState([]);
const [loading, setLoading] = useState(true);
const [sortBy, setSortBy] = useState('price');
const [filterBy, setFilterBy] = useState('all');
```

**Sorting Options:**
- Price (low to high)
- Departure time
- Duration
- Bus rating

**Methods:**
- `fetchSearchResults()`: Loads bus search results
- `handleSort(criteria)`: Sorts results
- `handleFilter(criteria)`: Filters results
- `handleBookNow(busId)`: Initiates booking

**Usage Example:**
```jsx
import SearchResults from './components/SearchResults';

function SearchPage() {
  const searchParams = useLocation().search;
  return <SearchResults searchParams={searchParams} />;
}
```

### Payment Component
Payment processing interface.

**File:** `src/components/Payment.js`

**Props:**
- `bookingId` (required): Booking ID for payment
- `amount` (required): Payment amount

**Features:**
- Multiple payment methods
- Secure payment processing
- Payment confirmation
- Receipt generation

**State:**
```javascript
const [paymentMethod, setPaymentMethod] = useState('stripe');
const [paymentDetails, setPaymentDetails] = useState({});
const [processing, setProcessing] = useState(false);
const [paymentStatus, setPaymentStatus] = useState('pending');
```

**Payment Methods:**
- Credit/Debit Card (Stripe)
- PayPal
- Bank Transfer
- Digital Wallets

**Methods:**
- `handlePaymentMethodChange(method)`: Updates payment method
- `processPayment()`: Initiates payment processing
- `handlePaymentSuccess()`: Handles successful payment
- `handlePaymentError(error)`: Handles payment errors

**API Calls:**
- `POST /api/payments` - Process payment
- `GET /api/bookings/{id}/pdf` - Download receipt

## Admin Components

### Buses Component
Bus management interface for administrators.

**File:** `src/components/Buses.js`

**Props:** None

**Features:**
- Bus listing with CRUD operations
- Search and filter functionality
- Bulk operations
- Export functionality

**State:**
```javascript
const [buses, setBuses] = useState([]);
const [loading, setLoading] = useState(true);
const [searchTerm, setSearchTerm] = useState('');
const [selectedBuses, setSelectedBuses] = useState([]);
```

**Methods:**
- `fetchBuses()`: Loads all buses
- `handleSearch(term)`: Searches buses
- `handleEdit(busId)`: Navigates to edit form
- `handleDelete(busId)`: Deletes bus
- `handleBulkDelete()`: Deletes multiple buses

**API Calls:**
- `GET /api/admin/buses` - Get all buses
- `DELETE /api/admin/buses/{id}` - Delete bus

### Cities Component
City management interface.

**File:** `src/components/Cities.js`

**Props:** None

**Features:**
- City CRUD operations
- Search functionality
- Validation

**State:**
```javascript
const [cities, setCities] = useState([]);
const [newCity, setNewCity] = useState({ name: '' });
const [editingCity, setEditingCity] = useState(null);
```

**Methods:**
- `fetchCities()`: Loads all cities
- `handleAdd()`: Adds new city
- `handleEdit(city)`: Edits existing city
- `handleDelete(cityId)`: Deletes city

### Users Component
User management interface for administrators.

**File:** `src/components/Users.js`

**Props:** None

**Features:**
- User listing and management
- Role assignment
- User activity tracking
- Account status management

**State:**
```javascript
const [users, setUsers] = useState([]);
const [selectedUser, setSelectedUser] = useState(null);
const [userStats, setUserStats] = useState({});
```

**Methods:**
- `fetchUsers()`: Loads all users
- `handleRoleChange(userId, role)`: Updates user role
- `handleStatusChange(userId, status)`: Updates account status
- `viewUserDetails(userId)`: Shows user details

### Bookings Component
Booking management interface for administrators.

**File:** `src/components/Bookings.js`

**Props:** None

**Features:**
- Booking overview and management
- Status updates
- Refund processing
- Export functionality

**State:**
```javascript
const [bookings, setBookings] = useState([]);
const [filterStatus, setFilterStatus] = useState('all');
const [dateRange, setDateRange] = useState({ start: '', end: '' });
```

**Booking Statuses:**
- `CONFIRMED`: Booking confirmed
- `CANCELLED`: Booking cancelled
- `COMPLETED`: Trip completed
- `REFUNDED`: Payment refunded

**Methods:**
- `fetchBookings()`: Loads all bookings
- `handleStatusUpdate(bookingId, status)`: Updates booking status
- `processRefund(bookingId)`: Processes refund
- `exportBookings()`: Exports booking data

## Utility Components

### PdfDownloadButton Component
Reusable component for PDF download functionality.

**File:** `src/components/PdfDownloadButton.js`

**Props:**
- `bookingId` (required): Booking ID for PDF generation
- `className` (optional): CSS classes
- `children` (optional): Button content

**Features:**
- PDF generation and download
- Loading states
- Error handling

**Usage Example:**
```jsx
import PdfDownloadButton from './components/PdfDownloadButton';

function BookingDetails({ booking }) {
  return (
    <div>
      <h3>Booking #{booking.id}</h3>
      <PdfDownloadButton 
        bookingId={booking.id}
        className="btn btn-primary"
      >
        Download Receipt
      </PdfDownloadButton>
    </div>
  );
}
```

### AddPassenger Component
Form component for adding passenger information.

**File:** `src/components/AddPassenger.js`

**Props:**
- `onAdd` (required): Callback function for adding passenger
- `onCancel` (optional): Callback for canceling operation

**Features:**
- Passenger form validation
- Age and gender selection
- Form reset functionality

**State:**
```javascript
const [passenger, setPassenger] = useState({
  name: '',
  age: '',
  gender: ''
});
const [errors, setErrors] = useState({});
```

**Validation Rules:**
- Name: Required, alphabetic characters only
- Age: Required, between 1-120
- Gender: Required, MALE/FEMALE/OTHER

**Usage Example:**
```jsx
import AddPassenger from './components/AddPassenger';

function BookingForm() {
  const handleAddPassenger = (passengerData) => {
    setPassengers(prev => [...prev, passengerData]);
  };
  
  return (
    <AddPassenger 
      onAdd={handleAddPassenger}
      onCancel={() => setShowAddForm(false)}
    />
  );
}
```

### UserProfile Component
User profile management component.

**File:** `src/components/UserProfile.js`

**Props:** None (uses authentication context)

**Features:**
- Profile information display
- Edit profile functionality
- Password change
- Account settings

**State:**
```javascript
const [user, setUser] = useState(null);
const [editing, setEditing] = useState(false);
const [formData, setFormData] = useState({});
```

**Methods:**
- `fetchUserProfile()`: Loads user profile
- `handleEdit()`: Enables edit mode
- `handleSave()`: Saves profile changes
- `handlePasswordChange()`: Updates password

## Common Props and Patterns

### Common Props
Most components follow these prop patterns:

```javascript
// Data Props
{
  data: Array|Object,        // Main data
  loading: Boolean,          // Loading state
  error: String|Object       // Error information
}

// Callback Props
{
  onSubmit: Function,        // Form submission
  onChange: Function,        // Data changes
  onError: Function,         // Error handling
  onSuccess: Function        // Success handling
}

// UI Props
{
  className: String,         // CSS classes
  style: Object,            // Inline styles
  disabled: Boolean,        // Disabled state
  variant: String           // Component variant
}
```

### State Management Patterns

#### Form State
```javascript
const [formData, setFormData] = useState({
  field1: '',
  field2: '',
  // ... other fields
});

const [errors, setErrors] = useState({});
const [loading, setLoading] = useState(false);

const handleChange = (e) => {
  const { name, value } = e.target;
  setFormData(prev => ({
    ...prev,
    [name]: value
  }));
  
  // Clear error when user starts typing
  if (errors[name]) {
    setErrors(prev => ({
      ...prev,
      [name]: ''
    }));
  }
};
```

#### API State
```javascript
const [data, setData] = useState([]);
const [loading, setLoading] = useState(true);
const [error, setError] = useState(null);

const fetchData = async () => {
  try {
    setLoading(true);
    setError(null);
    const response = await apiClient.get('/api/endpoint');
    setData(response.data);
  } catch (err) {
    setError(err.message);
  } finally {
    setLoading(false);
  }
};
```

### Error Handling Patterns

#### Component Level Error Handling
```javascript
const [error, setError] = useState(null);

const handleError = (error) => {
  console.error('Component error:', error);
  setError(error.message || 'An unexpected error occurred');
};

// In render
if (error) {
  return (
    <div className="alert alert-danger">
      <h4>Error</h4>
      <p>{error}</p>
      <button onClick={() => setError(null)}>
        Dismiss
      </button>
    </div>
  );
}
```

## API Integration

### API Client Configuration
The application uses a centralized API client (`src/api.js`) for all HTTP requests:

```javascript
import apiClient from '../api';

// GET request
const fetchData = async () => {
  try {
    const response = await apiClient.get('/api/endpoint');
    return response.data;
  } catch (error) {
    throw error;
  }
};

// POST request
const submitData = async (data) => {
  try {
    const response = await apiClient.post('/api/endpoint', data);
    return response.data;
  } catch (error) {
    throw error;
  }
};
```

### Authentication Integration
Components automatically include JWT tokens in API requests:

```javascript
// Token is automatically added by API client interceptor
const fetchProtectedData = async () => {
  const response = await apiClient.get('/api/protected-endpoint');
  return response.data;
};
```

### Error Response Handling
```javascript
const handleApiCall = async () => {
  try {
    const data = await apiCall();
    setData(data);
  } catch (error) {
    if (error.response?.status === 401) {
      // Handle unauthorized
      localStorage.removeItem('token');
      navigate('/login');
    } else if (error.response?.status === 403) {
      // Handle forbidden
      setError('You do not have permission to perform this action');
    } else {
      // Handle other errors
      setError(error.response?.data?.message || 'An error occurred');
    }
  }
};
```

## Best Practices

### Component Structure
1. **Import statements** at the top
2. **Component definition** with proper prop types
3. **State declarations** using useState
4. **Effect hooks** for side effects
5. **Event handlers** and utility functions
6. **Render logic** with conditional rendering
7. **Export statement** at the bottom

### Performance Optimization
- Use `React.memo()` for expensive components
- Implement proper dependency arrays in `useEffect`
- Avoid inline functions in render methods
- Use `useCallback` and `useMemo` when appropriate

### Accessibility
- Include proper ARIA labels
- Ensure keyboard navigation
- Use semantic HTML elements
- Provide alt text for images
- Maintain proper color contrast

### Testing Considerations
- Components are designed to be testable
- Props are clearly defined
- State changes are predictable
- API calls are abstracted for mocking