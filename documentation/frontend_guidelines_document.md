# Frontend Guideline Document

## 1. Frontend Architecture

### 1.1 Overview
The frontend for the “pegawai” Employee Management System is built as a single-page application (SPA) using React with TypeScript. Key libraries and tools include:
- **React & TypeScript**: Component-based UI with static type checking for reliability.
- **Redux Toolkit**: Centralized state management for predictable data flow.
- **React Router v6**: Declarative client-side routing.
- **Axios**: Promise-based HTTP client for talking to the backend REST API.
- **Styled-Components**: CSS-in-JS library for scoped, themeable styles.
- **Material UI**: Prebuilt component library that follows Material Design guidelines.
- **Vite**: Fast development server and build tool.

This setup supports:
- **Scalability**: Clear separation between UI components, state logic, and side-effects makes it easy to grow the codebase.
- **Maintainability**: TypeScript types, folder conventions, and reusable components reduce duplication and aid onboarding.
- **Performance**: Modern build tool (Vite), code splitting, and lazy loading deliver quick load times.

## 2. Design Principles

### 2.1 Usability
- **Clarity**: Simple forms, clear labels, and consistent feedback (success, error, loading states).
- **Intuitiveness**: Common patterns (tables, modals, tabs) reduce the learning curve for HR staff.

### 2.2 Accessibility (a11y)
- **Keyboard Navigation**: All interactive elements (buttons, links, form fields) are reachable via Tab.
- **ARIA Attributes**: Proper roles and labels for screen readers.
- **Contrast & Text Size**: Meet WCAG AA guidelines (minimum 4.5:1 contrast).

### 2.3 Responsiveness
- **Mobile-First Layout**: Flexible grids and fluid typography adjust to screen sizes from 320px to 1920px.
- **Touch Targets**: Buttons and interactive areas sized for finger taps (minimum 44×44px).

## 3. Styling and Theming

### 3.1 Styling Approach
- **CSS-in-JS (Styled-Components)**: Each component carries its own styles, avoiding global CSS collisions.
- **BEM Naming Inside Styled Components**: When extracting shared styles, we use BEM conventions for clarity (`.employee-card__header`).

### 3.2 Theming
- **Material UI Theme Overrides**: A single theme object defines colors, typography, and component variants. You can switch to a dark mode by flipping the theme’s palette mode.

### 3.3 Visual Style
- **Style Language**: Modern flat design with subtle shadows and clean lines—no heavy glassmorphism.
- **Color Palette**:
  - Primary: #1976D2 (Blue)
  - Secondary: #FFC107 (Amber)
  - Background: #F5F5F5 (Light Gray)
  - Surface/Cards: #FFFFFF (White)
  - Error: #D32F2F (Red)
  - Success: #388E3C (Green)
  - Text Primary: #212121 (Dark Gray)
  - Text Secondary: #757575 (Medium Gray)

### 3.4 Typography
- **Font Family**: Roboto (Material Design standard)
- **Headings**: 500–700 weight for clear sectioning
- **Body Text**: 400 weight, 16px base size

## 4. Component Structure

### 4.1 Folder Organization
```
src/
 ├── api/                  # Axios instances and RTK Query slices
 ├── components/           # Reusable UI pieces (buttons, inputs, cards)
 ├── features/             # Domain modules (employee, attendance, payroll)
 │    ├── employee/
 │    │    ├── EmployeeList.tsx
 │    │    ├── employeeSlice.ts
 │    │    └── employeeAPI.ts
 │    └── ...
 ├── hooks/                # Custom React hooks
 ├── routes/               # Route definitions and layouts
 ├── store/                # Redux store setup
 ├── styles/               # Global style resets and theme
 └── utils/                # Helpers and constants
```

### 4.2 Reusability
- **Atomic Components**: Small building blocks (Button, Input, Modal) live in `components/`.
- **Feature Components**: Higher-level UIs composed of atomic pieces and connected to state in `features/`.

## 5. State Management

### 5.1 Redux Toolkit
- **Slices**: Each feature (employees, attendance, payroll) has its own slice with actions and reducers.
- **RTK Query**: Simplifies data fetching, caching, and invalidation for REST endpoints.

### 5.2 Data Flow
1. UI dispatches an action (e.g., `fetchEmployees()`).
2. RTK Query middleware makes the API call.
3. Data populates the Redux store.
4. Components subscribe via `useSelector` or RTK Query hooks.
5. UI updates automatically when data changes.

## 6. Routing and Navigation

### 6.1 React Router v6
- **Nested Routes**: Layout routes (`/employees`, `/employees/:id`) share common headers and sidebars.
- **Protected Routes**: Route wrappers check authentication and user roles before rendering secured pages.

### 6.2 Navigation Structure
- **Sidebar**: Links to core areas: Dashboard, Employees, Attendance, Payroll, Reports, Settings.
- **Top Bar**: Global search, notifications, user profile menu.

## 7. Performance Optimization

- **Code Splitting**: Dynamic imports of feature modules using `React.lazy` and `Suspense`.
- **Tree Shaking**: Rely on Vite’s build process to drop unused code.
- **Image/Asset Optimization**: Compress SVGs, lazy-load large images.
- **Memoization**: `React.memo` and `useMemo` for heavy computations or large lists.

## 8. Testing and Quality Assurance

### 8.1 Unit Testing
- **Jest**: Test runner and assertion library.
- **React Testing Library**: Render components and assert on the DOM.

### 8.2 Integration Testing
- Combine multiple components and Redux store slices to test flows (e.g., submitting a form updates the list).

### 8.3 End-to-End (E2E) Testing
- **Cypress**: Automate critical user journeys (login, create employee, run payroll).

### 8.4 Linting & Formatting
- **ESLint** (with TypeScript plugin) for code quality rules.
- **Prettier** for consistent code formatting on save.

## 9. Conclusion and Overall Frontend Summary

This guideline defines a clear, scalable frontend architecture for the “pegawai” Employee Management System. By leveraging React with TypeScript, Redux Toolkit, and Material UI, we ensure a maintainable codebase that delivers a responsive, accessible, and high-performance user interface. Our design principles—usability, accessibility, and modern flat styling—align with HR and administrative workflows. Robust testing, theming support, and well-structured components set the project up for long-term success and easy extension.