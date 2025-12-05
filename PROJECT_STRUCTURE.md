# Food4All Project Structure

## Directory Layout

```
food4all/
├── public/                 # Static assets
├── src/                    # Source code
│   ├── components/         # Reusable UI components
│   ├── screens/            # Page components
│   ├── App.css             # App-specific styles
│   ├── App.jsx             # Main application component
│   ├── index.css           # Global styles
│   └── main.jsx            # Entry point
├── index.html              # HTML template
├── package.json            # Project dependencies and scripts
├── README.md               # Project documentation
├── DEPLOYMENT.md           # Deployment instructions
├── PROJECT_STRUCTURE.md    # This file
├── server.js               # Simple Express server
└── vite.config.js          # Vite configuration
```

## Component Architecture

### App Component (`src/App.jsx`)
- Main application wrapper
- Manages global state (user role, reservations, listings)
- Handles routing with React Router
- Persists data to localStorage

### Components (`src/components/`)

1. **Header** (`Header.jsx`)
   - Displays app name and current user role
   - Responsive design for mobile/desktop

2. **BottomNavigation** (`BottomNavigation.jsx`)
   - Mobile-friendly navigation bar
   - Converts to top navigation on desktop
   - Links to all main sections

3. **FoodCard** (`FoodCard.jsx`)
   - Reusable component for displaying food listings
   - Shows title, price, tags, and pickup time

### Screens (`src/screens/`)

1. **HomeScreen** (`HomeScreen.jsx`)
   - Landing page for new visitors
   - Hero section with mission statement
   - Role selection cards
   - Impact statistics
   - Call-to-action buttons

2. **HowItWorksScreen** (`HowItWorksScreen.jsx`)
   - Educational content for all user roles
   - Step-by-step guides for each role
   - Visual flow diagrams

3. **FindFoodScreen** (`FindFoodScreen.jsx`)
   - Browse available food listings
   - Location selector
   - Filtering options (price, diet, timing)
   - Grid of FoodCard components

4. **FoodDetailScreen** (`FoodDetailScreen.jsx`)
   - Detailed view of a specific food item
   - Quantity selector
   - Reservation functionality
   - Pickup information

5. **ActivityScreen** (`ActivityScreen.jsx`)
   - Role-specific dashboard
   - Customer: Reservations list
   - Restaurant: Listings and reservations
   - Home: Meal needs and support received
   - Donor: Donation history

6. **RestaurantDashboard** (`RestaurantDashboard.jsx`)
   - Dashboard for restaurants
   - Summary statistics
   - Form for adding new listings
   - List of active listings

7. **HomeDashboard** (`HomeDashboard.jsx`)
   - Dashboard for homes (orphanages/care facilities)
   - Profile information
   - Meal needs management
   - History of support received

8. **DonorScreen** (`DonorScreen.jsx`)
   - Browse homes needing support
   - "I Want to Help" functionality
   - Dialog for future donation options

9. **ProfileScreen** (`ProfileScreen.jsx`)
   - User profile management
   - Role switching interface
   - App information and mission

## State Management

The application uses React's built-in state management:
- `useState` for component-level state
- `useEffect` for side effects and data persistence
- `localStorage` for data persistence between sessions
- Props drilling for passing data between components

## Routing

React Router is used for navigation:
- `/` - HomeScreen
- `/how-it-works` - HowItWorksScreen
- `/find-food` - FindFoodScreen
- `/food/:id` - FoodDetailScreen
- `/activity` - ActivityScreen
- `/restaurant-dashboard` - RestaurantDashboard
- `/home-dashboard` - HomeDashboard
- `/support-homes` - DonorScreen
- `/profile` - ProfileScreen

## Styling

CSS is used for styling with a mobile-first approach:
- Global styles in `src/index.css`
- Component-specific styles in separate CSS files
- Responsive design with media queries
- Consistent color scheme and typography
- Reusable utility classes

## Data Model

### User Roles
- visitor
- restaurant
- customer
- home
- donor

### Food Listings
```javascript
{
  id: Number,
  restaurantId: Number,
  title: String,
  description: String,
  tags: Array[String],
  price: Number,
  pickupTime: String,
  quantity: Number
}
```

### Reservations
```javascript
{
  id: Number,
  foodId: Number,
  restaurantId: Number,
  foodTitle: String,
  quantity: Number,
  pickupTime: String,
  status: String,
  timestamp: String
}
```

### Homes
```javascript
{
  id: Number,
  name: String,
  location: String,
  residents: Number,
  needs: String
}
```