## Hi there 👋

<!--

**Here are some ideas to get you started:**

🙋‍♀️ A short introduction - what is your organization all about?
🌈 Contribution guidelines - how can the community get involved?
👩‍💻 Useful resources - where can the community find your docs? Is there anything else the community should know?
🍿 Fun facts - what does your team eat for breakfast?
🧙 Remember, you can do mighty things with the power of [Markdown](https://docs.github.com/github/writing-on-# Vertev Project Overview

Vertev is an electric vehicle (EV) rental platform similar to Zypp, providing on-demand access to electric scooters and bikes for urban mobility. The platform consists of three main repositories that work together to deliver a complete EV rental ecosystem - from fleet management to customer rentals and driver operations. The project is built with modern technologies and follows a microservices architecture pattern.

## 🏗️ Architecture Overview

The Vertev project is structured as a multi-repository system with the following components:

- **Backend** - RESTful API server handling bookings, payments, fleet management, and business logic
- **Dashboard** - Admin web interface for fleet management, user management, analytics, and monitoring
- **Driver App** - Mobile application for fleet operators and maintenance staff

## 📁 Repository Structure

### 1. Backend Repository

The backend serves as the core API server built with **Node.js** and **TypeScript**.

```
backend/
├── src/
│   ├── api-docs/           # API documentation
│   ├── config/             # Configuration files
│   │   └── db.config.ts    # Database configuration
│   ├── constant/           # Application constants
│   │   └── httpStatus.constant.ts
│   ├── controller/         # Route controllers
│   │   ├── auth/          # Authentication controllers
│   │   └── vehicles/      # Vehicle management controllers
│   ├── middleware/         # Express middleware
│   ├── models/            # Database models
│   ├── routes/            # API route definitions
│   │   ├── auth.routes.ts
│   │   └── main.routes.ts
│   ├── services/          # Business logic services
│   │   ├── auth.service/
│   │   └── email.service/
│   ├── socket/            # WebSocket implementations
│   ├── types/             # TypeScript type definitions
│   ├── utils/             # Utility functions
│   └── index.ts           # Application entry point
├── dist/                  # Compiled JavaScript output
├── docs/                  # Documentation
├── node_modules/          # Dependencies
├── scripts/               # Build and deployment scripts
├── .env                   # Environment variables
├── .env.sample           # Environment variables template
├── .gitignore
├── package.json
├── package-lock.json
├── README.md
└── tsconfig.json         # TypeScript configuration
```

**Key Features:**
- RESTful API with Express.js
- User authentication and authorization
- EV fleet management system
- Booking and rental management
- Payment processing and billing
- Real-time vehicle tracking with WebSockets
- Battery monitoring and charging status
- Database integration
- Email and notification services
- Comprehensive API documentation

### 2. Dashboard Repository

The dashboard is a **Next.js** application providing an administrative interface for system management.

```
dashboard/
├── .next/                 # Next.js build output
├── node_modules/          # Dependencies
├── public/                # Static assets
├── src/
│   └── app/
│       ├── dashboard/     # Dashboard pages
│       ├── forgotPassword/ # Password recovery
│       ├── login/         # Authentication pages
│       ├── favicon.ico    # Site favicon
│       ├── globals.css    # Global styles
│       ├── layout.tsx     # Root layout component
│       ├── page.tsx       # Home page
│       └── StoreProvider.tsx # State management
├── assets/                # Additional assets
│   ├── fonts/            # Custom fonts
│   └── images/           # Image resources
├── components/            # Reusable UI components
├── config/               # Configuration files
│   └── apiConfig.tsx     # API configuration
├── lib/                  # Utility libraries
├── redux/                # State management
│   ├── slices/
│   │   └── auth/         # Authentication state
│   ├── hooks.ts          # Custom Redux hooks
│   └── store.ts          # Redux store configuration
├── services/             # API service layer
│   └── auth.tsx          # Authentication services
├── .env                  # Environment variables
├── .gitignore
├── components.json       # Component configuration
├── next-env.d.ts         # Next.js types
├── next.config.ts        # Next.js configuration
├── package.json
├── package-lock.json
├── postcss.config.mjs    # PostCSS configuration
├── README.md
├── tsconfig.json         # TypeScript configuration
└── types.d.ts            # Type definitions
```

**Key Features:**
- Modern React-based admin interface
- Redux for state management
- Fleet management and monitoring
- User management and customer support
- Real-time dashboard with rental analytics
- Revenue and usage analytics
- Vehicle location tracking
- Maintenance scheduling
- Responsive design
- API integration layer
- Component-based architecture

### 3. Driver App Repository

The driver app is a **React Native** application for drivers to interact with the system.

```
vertev/
├── __tests__/            # Test files
├── .bundle/              # Bundle configuration
├── .vscode/              # VS Code settings
├── android/              # Android platform files
├── ios/                  # iOS platform files
├── node_modules/         # Dependencies
├── src/
│   ├── assets/           # App assets
│   ├── components/       # Reusable components
│   ├── config/           # App configuration
│   ├── layout/           # Layout components
│   ├── redux/            # State management
│   └── screens/          # App screens
│       ├── auth/         # Authentication screens
│       ├── home/         # Home screen
│       ├── payment/      # Payment screens
│       ├── setting/      # Settings screens
│       └── vehicles/     # Vehicle-related screens
├── services/             # API services
├── types/                # TypeScript definitions
├── utils/                # Utility functions
├── .eslintrc.js          # ESLint configuration
├── .gitignore
├── .prettierrc.js        # Prettier configuration
├── .watchmanconfig       # Watchman configuration
├── app.json              # App configuration
├── App.tsx               # Main app component
├── babel.config.js       # Babel configuration
├── EnvironmentVariables.js # Environment setup
├── Gemfile               # Ruby dependencies (iOS)
├── global.css            # Global styles
├── index.js              # App entry point
├── jest.config.js        # Jest testing configuration
├── metro.config.js       # Metro bundler configuration
├── package.json
├── react-native.config.js # React Native configuration
├── README.md
└── tsconfig.json         # TypeScript configuration
```

**Key Features:**
- Cross-platform mobile application (iOS & Android)
- Fleet operator authentication and profile management
- Vehicle deployment and retrieval
- Battery swapping and charging management
- Maintenance task management
- Real-time fleet tracking
- Payment and earnings tracking
- Settings and preferences
- Offline capability for remote operations
- Push notifications for task assignments

## 🛠️ Technology Stack

### Backend
- **Runtime:** Node.js
- **Language:** TypeScript
- **Framework:** Express.js
- **Database:** (Based on db.config.ts)
- **Real-time:** WebSockets
- **Authentication:** Custom auth service
- **Email:** Email service integration

### Dashboard
- **Framework:** Next.js 14+
- **Language:** TypeScript
- **UI:** React components
- **Styling:** CSS/PostCSS
- **State Management:** Redux Toolkit
- **Build Tool:** Next.js built-in

### Driver App
- **Framework:** React Native
- **Language:** TypeScript
- **State Management:** Redux
- **Navigation:** React Navigation (implied)
- **Build Tools:** Metro bundler
- **Testing:** Jest
- **Code Quality:** ESLint + Prettier

## 🚀 Getting Started

Each repository contains its own README.md with specific setup instructions. Generally:

1. **Backend:**
   ```bash
   npm install
   cp .env.sample .env
   npm run dev
   ```

2. **Dashboard:**
   ```bash
   npm install
   npm run dev
   ```

3. **Driver App:**
   ```bash
   npm install
   # For iOS
   cd ios && pod install && cd ..
   npx react-native run-ios
   # For Android
   npx react-native run-android
   ```

## 🔗 Integration

The three repositories work together to provide a complete EV rental ecosystem:

- **Backend** provides API endpoints for rental bookings, fleet management, payments, and real-time tracking
- **Dashboard** allows administrators to manage EV fleet, monitor usage analytics, handle customer support, and optimize operations
- **Driver App** enables fleet operators to deploy/retrieve vehicles, manage charging/battery swapping, and handle maintenance tasks

## 📝 Development Guidelines

- Follow TypeScript best practices across all repositories
- Use consistent coding standards (ESLint/Prettier configured)
- Maintain comprehensive API documentation
- Implement proper error handling and logging
- Follow Git workflow with proper commit messages
- Write unit tests for critical functionality

## 🔒 Security Considerations

- Environment variables for sensitive configuration
- Authentication and authorization layers
- API security best practices
- Mobile app security measures
- Data encryption and secure communication

## 📋 Project Status

This is an active development project for the EV rental platform with ongoing feature development including:
- Enhanced fleet optimization algorithms
- Advanced battery management systems
- Improved user experience for rentals
- Real-time analytics and reporting
- Integration with charging infrastructure
- Maintenance scheduling automation

## 🌱 Sustainability Focus

Vertev promotes sustainable urban mobility by:
- Providing access to clean electric vehicles
- Reducing individual vehicle ownership
- Supporting last-mile connectivity
- Contributing to reduced urban emissions
- Encouraging eco-friendly transportation choicesgithub/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
-->
