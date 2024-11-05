# Frontend Architecture Model

![Frontend Architecture Model](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/frontend_structure.png)

This frontend architecture outlines the structure of a Next.js application, highlighting the key pages, components, and APIs that form the core of the system.

## Key Pages and Their Roles

- **admin-approve**: 
  - Handles the approval process for administrative tasks.
  
- **admin-dashboard**: 
  - Provides an overview and management interface for administrators.
  
- **admin-management**: 
  - Manages various administrative functions and settings.
  
- **google-auth**: 
  - Facilitates authentication through Google services.
  
- **investor-dashboard**: 
  - Displays investment opportunities and data for investors.
  
- **landing**: 
  - Serves as the main entry point and introduction to the application.
  
- **startup-dashboard**: 
  - Offers startups a platform to manage their profiles and deals.
  
- **startup-form**: 
  - Allows startups to input and update their information.
  
- **startup**: 
  - Represents the startup entity within the application.
  
- **schedule-meeting**: 
  - Enables scheduling and management of meetings.
  
- **edit-deal**: 
  - Provides functionality to edit existing deals.
  
- **detail-deal**: 
  - Displays detailed information about specific deals.

## Key Components

- **Accordion**: 
  - Used for collapsible content display.
  
- **AdminCardForManagement**: 
  - Displays administrative management options.
  
- **BarChart, LineChart, DonutChart**: 
  - Visualize data in various chart formats.
  
- **Card, DetailCard**: 
  - Present information in a card layout.
  
- **Dashboard**: 
  - Central component for displaying dashboard data.
  
- **DealTable**: 
  - Tabular representation of deals.
  
- **InvestorCard**: 
  - Displays investor-related information.
  
- **Filter**: 
  - Provides filtering options for data.
  
- **DatePicker**: 
  - Allows date selection.
  
- **FormInput**: 
  - Standard input component for forms.
  
- **Modal**: 
  - Displays overlay dialogs.
  
- **Navbar**: 
  - Navigation bar for the application.
  
- **SearchBar**: 
  - Enables search functionality.
  
- **ScheduleGrid**: 
  - Displays scheduled meetings in a grid format.
  
- **SplitBackground**: 
  - Component for background styling.
  
- **StartupCard, StartupForm**: 
  - Components for displaying and managing startup information.

## API Endpoints

- **fetchDeal**: 
  - Retrieves deal information.
  
- **fetchDashboard**: 
  - Fetches data for dashboard display.
  
- **handleRejectDeal, handleApproveDeal**: 
  - Manages deal approval and rejection processes.
  
- **handleRequestData**: 
  - Handles data requests from the frontend.
  
- **getStartupData**: 
  - Retrieves data specific to startups.
  
- **googleAuth**: 
  - Manages Google authentication processes.
  
- **updateRole**: 
  - Updates user roles within the system.
  
- **handleAcceptInvestment**: 
  - Processes investment acceptance.
  
- **createDeal**: 
  - Facilitates the creation of new deals.

## Platform Functions

This architecture supports the main functions of managing user roles, handling authentication, and facilitating interactions between startups and investors. It ensures a seamless and efficient user experience through a well-structured component and API system.