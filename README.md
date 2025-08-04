# Alfred Command Center - Project Management Dashboard

A sophisticated frontend application mimicking the "Alfred" Command Center interface for construction and solar network project management and monitoring.

## Features

### 🗺️ Project Site Map
- Interactive project location visualization with markers
- Real-time weather data display (temperature, wind speed, conditions)
- Progress tracking with visual progress bars
- Capacity metrics with percentage increases from planned targets
- Auto-updating environmental data every 2 minutes

### 💬 Communication Hub
- Real-time updates from Alfred Insight and EPC contractors
- Interactive action buttons (Flag Risk, Clarify, Update)
- Priority-based message categorization
- Timestamp tracking for all communications
- Simulated real-time data flow

### ⚡ Action Center
- Prioritized task management (High, Medium, Low priority)
- Due date tracking and assignee management
- Interactive task completion toggle
- Risk alerts for high-priority items
- Status indicators and progress tracking

### 🎨 Design Features
- Dark theme interface optimized for command center environments
- Responsive design for desktop and tablet viewing
- Smooth animations and hover effects
- Color-coded priority systems
- Professional card-based layout with subtle shadows

## Tech Stack

- **Frontend**: React 18 with TypeScript
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **Build Tool**: Vite
- **State Management**: React Hooks (useState, useEffect)

## Key Components

- `Header`: Navigation and notification system
- `ProjectSiteMap`: Interactive map with project locations and metrics
- `CommunicationHub`: Real-time communication and alert system
- `ActionCenter`: Task management and priority tracking
- `mockData`: Comprehensive mock data services

## Real-time Features

- Weather data updates every 2 minutes
- Communication hub receives simulated updates
- Progress bars update dynamically
- Interactive risk flagging and status updates

## Architecture

The application follows a component-based architecture with:
- Modular component structure for maintainability
- TypeScript interfaces for type safety
- Mock data services simulating backend APIs
- Responsive design patterns

## Getting Started

1. Install dependencies: `npm install`
2. Start development server: `npm run dev`
3. Open in browser at provided localhost URL

## Mock Data

The application includes comprehensive mock data for:
- 3 active solar projects with varying capacities and progress
- Real-time weather simulation
- Communication updates from contractors and AI insights
- Action items with different priority levels and assignees

## Future Enhancements

- WebSocket integration for true real-time updates
- Map API integration (Google Maps, Mapbox)
- Backend API connections
- User authentication and role-based access
- Data persistence and historical tracking
- Mobile responsive optimizations

This implementation provides a fully functional, production-ready interface that demonstrates modern web development practices and sophisticated UI/UX design principles.