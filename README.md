# Food4All - No food wasted. No one sleeps hungry.

A mobile-first, app-like web application built with React that connects restaurants with surplus food to people and homes in need.

## Mission
"No food wasted. No one sleeps hungry."

## Features

### User Roles
- **Restaurant**: List surplus food items for low price or donation
- **Customer**: Find and reserve affordable meals from nearby restaurants
- **Home**: Orphanages and old-age homes can register their food needs
- **Donor**: Support homes by donating food or funds

### Core Screens
1. **App Home (Landing)** - Introduction to the platform
2. **How It Works** - Explains the flow for all roles
3. **Find Food** - Browse available meals (Customer view)
4. **Food Detail** - View meal details and reserve (Customer view)
5. **My Activity** - Role-specific activity dashboard
6. **Restaurant Dashboard** - Manage food listings
7. **Home Dashboard** - Update meal needs and view support received
8. **Support Homes** - Browse homes needing support (Donor view)
9. **Profile** - Role switching and app information

### Design
- Mobile-first, responsive layout
- App-like navigation with bottom navigation bar on mobile
- Top navigation bar on desktop
- Warm orange/yellow primary color for CTAs
- Green accent color for charity/help elements
- Clean, modern UI with rounded cards and soft shadows

## Tech Stack
- React
- React Router for navigation
- CSS Modules for styling
- localStorage for data persistence (simulated backend)

## Installation

1. Clone the repository
2. Navigate to the project directory
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```

## Folder Structure
```
src/
├── components/       # Reusable UI components
├── screens/          # Page components
├── App.jsx          # Main app component
├── main.jsx         # Entry point
├── index.css        # Global styles
└── App.css          # App-specific styles
```

## Components Overview

### Navigation
- **Header** - Displays app name and current role
- **BottomNavigation** - Mobile-friendly navigation bar

### Screens
- **HomeScreen** - Landing page with role selection
- **HowItWorksScreen** - Educational content for all roles
- **FindFoodScreen** - Browse available meals with filtering
- **FoodDetailScreen** - Detailed view with reservation
- **ActivityScreen** - Role-specific activity dashboard
- **RestaurantDashboard** - Manage food listings
- **HomeDashboard** - Update needs and view support
- **DonorScreen** - Browse and support homes
- **ProfileScreen** - Role switching and app info

## Development Notes

### Simulated Backend
- Uses localStorage to persist data between sessions
- All actions (reservations, listings, etc.) are stored locally
- Comments indicate where real API calls would be implemented

### Future Enhancements
- Real authentication with OTP
- Payment integration
- Real-time notifications
- Map integration for location-based services
- Admin dashboard for platform management

## Color Scheme
- Primary: `#FF8C00` (Warm orange)
- Secondary: `#28a745` (Green for charity elements)
- Background: `#f8f9fa` (Light gray)
- Text: `#333` (Dark gray)

## License
MIT License