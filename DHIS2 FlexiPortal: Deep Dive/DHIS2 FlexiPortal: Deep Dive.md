# DHIS2 FlexiPortal: A Deep Dive

## Table of Contents

### 1. Introduction
- 1.1 What is DHIS2 FlexiPortal?
- 1.2 Purpose and Benefits
- 1.3 Target Audience
- 1.4 Key Features Overview

### 2. System Architecture
- 2.1 High-Level Architecture
- 2.2 Monorepo Structure
- 2.3 Component Interaction
- 2.4 Security Architecture
    - 2.4.1 Personal Access Token (PAT) Authentication
    - 2.4.2 Server-Side Security Features
    - 2.4.3 Data Access Control

### 3. Portal Application
- 3.1 Overview and Purpose
- 3.2 Technical Stack
    - 3.2.1 Next.js Framework
    - 3.2.2 Server Components
    - 3.2.3 API Routes
- 3.3 Key Components
    - 3.3.1 Routing Structure
    - 3.3.2 Data Visualization Components
    - 3.3.3 Content Modules
- 3.4 Data Flow
    - 3.4.1 Fetching Data from DHIS2
    - 3.4.2 Rendering Visualizations
- 3.5 User Experience
    - 3.5.1 Navigation
    - 3.5.2 Responsive Design
    - 3.5.3 Accessibility Features

### 4. Manager Application
- 4.1 Overview and Purpose
- 4.2 Technical Stack
    - 4.2.1 DHIS2 Application Platform
    - 4.2.2 React and TypeScript
    - 4.2.3 Tailwind CSS
- 4.3 Key Components
    - 4.3.1 Module Management
    - 4.3.2 Visualization Configuration
    - 4.3.3 Content Editing
- 4.4 Data Flow
    - 4.4.1 Saving Configuration to DHIS2
    - 4.4.2 Preview Functionality
- 4.5 User Experience
    - 4.5.1 Admin Interface
    - 4.5.2 Configuration Workflow

### 5. Shared Components and Utilities
- 5.1 Shared Package
    - 5.1.1 Constants
    - 5.1.2 Hooks
    - 5.1.3 Schemas
    - 5.1.4 Utilities
- 5.2 UI Package
    - 5.2.1 Visualization Components
    - 5.2.2 Reusable UI Elements

### 6. Development Workflow
- 6.1 Setup and Prerequisites
- 6.2 Development Environment
- 6.3 Testing Strategy
    - 6.3.1 End-to-End Testing with Cypress
    - 6.3.2 Unit Testing
- 6.4 Build and Deployment Process
    - 6.4.1 Building for Production
    - 6.4.2 Deployment Options
        - 6.4.2.1 PM2
        - 6.4.2.2 Docker
        - 6.4.2.3 Vercel
    - 6.4.3 Environment Configuration

### 7. Customization and Extension
- 7.1 Customizing the Portal
- 7.2 Adding New Visualization Types
- 7.3 Internationalization
- 7.4 Theming and Branding

### 8. Use Cases and Examples
- 8.1 Public Health Data Portal
- 8.2 Program Performance Dashboard
- 8.3 Resource Center
- 8.4 Integration with Existing Websites


### 9. Future Roadmap
    - 9.1 Planned Features
    - 9.2 Community Contributions
    - 9.3 Integration Possibilities

### 12. Conclusion
    - 10.1 Summary of Benefits
    - 10.2 Getting Started
    - 10.3 Additional Resources
