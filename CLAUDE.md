# Migraine Tracker Mobile Application

## Project Overview
A mobile application designed to help users track and manage their migraines by logging triggers, episodes, and treatments. The app provides intelligent feedback based on risk levels and historical data patterns to help users identify patterns and manage their condition more effectively.

## Technical Stack

### Frontend
- **Framework**: React Native (cross-platform iOS/Android)
- **Language**: TypeScript
- **State Management**: React Context API or Redux Toolkit
- **Navigation**: React Navigation
- **UI Components**: React Native Paper or NativeBase
- **Forms**: React Hook Form
- **Date/Time**: date-fns or Day.js

### Backend
- **Database & Auth**: Supabase
  - PostgreSQL database
  - Row Level Security (RLS) policies
  - Real-time subscriptions
  - Authentication (email/password, magic link)
  - Storage for any future file uploads

### MCP Servers
- **Supabase MCP Server**: Database operations, authentication, real-time updates
- **Playwright MCP Server**: End-to-end testing automation

### Additional Tools
- **Testing**: Jest, React Native Testing Library, Playwright
- **Linting**: ESLint, Prettier
- **Version Control**: Git

## Core Features & User Stories

### 1. Quick Logging Widget
**User Story**: User can use a widget to log either a trigger, episode, or treatment

**Requirements**:
- Three-button widget interface (Trigger, Episode, Treatment)
- Quick access from home screen or notification tray
- Minimal fields required for rapid entry
- Timestamp automatically captured
- Optional additional details can be added later

**Data Fields**:
- **Trigger**: Type (food, weather, stress, sleep, etc.), severity, notes, timestamp
- **Episode**: Pain level (1-10), location, duration, symptoms, timestamp
- **Treatment**: Type (medication, rest, etc.), dosage, effectiveness, timestamp

### 2. Historical Data Viewing
**User Story**: User can view a list of historical triggers, episodes, or treatments

**Requirements**:
- Separate list views for triggers, episodes, and treatments
- Chronological ordering (newest first by default)
- Filtering options (date range, type, severity)
- Search functionality
- Pagination or infinite scroll for performance
- Visual indicators (icons, colors) for quick scanning

### 3. Data Management
**User Story**: User can edit or delete saved triggers, episodes, and treatments

**Requirements**:
- Edit button on each entry leading to edit form
- Delete with confirmation dialog
- Undo option for accidental deletions (optional)
- Optimistic UI updates with rollback on error
- Sync status indicators for offline-first approach

### 4. Authentication & Account Management
**User Story**: User can create account using email and password, or phone number with magic login

**Requirements**:
- Sign up flow with email/password validation
- Phone number authentication with OTP (magic link)
- Email verification for email signups
- Password reset functionality
- Secure token storage
- Biometric authentication option (Face ID, Touch ID)

**User Story**: User can log in, view and edit user settings including location (city), and logout

**Requirements**:
- Login screen with email/password or phone options
- "Remember me" functionality
- Settings screen with:
  - Profile information
  - Location (city) for weather trigger correlation
  - Notification preferences
  - Data export options
  - Privacy settings
  - Account deletion
- Logout with session cleanup

### 5. Dashboard & Analytics
**User Story**: User can view a dashboard of basic historical data on their past month or week

**Requirements**:
- Selectable time range (week/month)
- Key metrics displayed:
  - Total episodes count
  - Average pain level
  - Most common triggers
  - Treatment effectiveness
  - Episode frequency trend
- Visual charts (line graphs, bar charts, pie charts)
- Risk level indicator based on recent patterns
- Insights and suggestions based on data

### 6. Risk Level Feedback
**Feature**: Shows feedback based on user's current risk level for migraine

**Requirements**:
- Algorithm to calculate risk based on:
  - Recent trigger exposure
  - Time since last episode
  - Historical patterns
  - Weather data (if location enabled)
  - Sleep patterns (if integrated)
- Visual risk indicator (low/medium/high)
- Preventive suggestions when risk is elevated
- Notification system for high-risk periods

## Database Schema

### Tables

#### users
```sql
- id (uuid, primary key)
- email (text, unique)
- phone (text, unique, nullable)
- created_at (timestamp)
- updated_at (timestamp)
- city (text, nullable)
```

#### profiles
```sql
- id (uuid, primary key, foreign key to users)
- first_name (text, nullable)
- last_name (text, nullable)
- date_of_birth (date, nullable)
- avatar_url (text, nullable)
- notification_enabled (boolean, default true)
- created_at (timestamp)
- updated_at (timestamp)
```

#### triggers
```sql
- id (uuid, primary key)
- user_id (uuid, foreign key to users)
- trigger_type (text) -- food, weather, stress, sleep, hormonal, sensory, other
- severity (integer, 1-10, nullable)
- notes (text, nullable)
- timestamp (timestamp with time zone)
- created_at (timestamp)
- updated_at (timestamp)
```

#### episodes
```sql
- id (uuid, primary key)
- user_id (uuid, foreign key to users)
- pain_level (integer, 1-10)
- pain_location (text) -- unilateral, bilateral, temples, back of head, etc.
- duration_minutes (integer, nullable)
- symptoms (text[]) -- nausea, sensitivity to light, aura, etc.
- notes (text, nullable)
- timestamp (timestamp with time zone)
- created_at (timestamp)
- updated_at (timestamp)
```

#### treatments
```sql
- id (uuid, primary key)
- user_id (uuid, foreign key to users)
- episode_id (uuid, foreign key to episodes, nullable)
- treatment_type (text) -- medication, rest, ice, dark room, etc.
- medication_name (text, nullable)
- dosage (text, nullable)
- effectiveness (integer, 1-10, nullable)
- notes (text, nullable)
- timestamp (timestamp with time zone)
- created_at (timestamp)
- updated_at (timestamp)
```

## Row Level Security (RLS) Policies

All tables should have RLS enabled with policies ensuring:
- Users can only read their own data
- Users can only insert/update/delete their own data
- Authenticated users can insert new records
- Service role bypasses RLS for admin operations

Example for triggers table:
```sql
-- Enable RLS
ALTER TABLE triggers ENABLE ROW LEVEL SECURITY;

-- Policy for SELECT
CREATE POLICY "Users can view own triggers"
  ON triggers FOR SELECT
  USING (auth.uid() = user_id);

-- Policy for INSERT
CREATE POLICY "Users can insert own triggers"
  ON triggers FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- Policy for UPDATE
CREATE POLICY "Users can update own triggers"
  ON triggers FOR UPDATE
  USING (auth.uid() = user_id);

-- Policy for DELETE
CREATE POLICY "Users can delete own triggers"
  ON triggers FOR DELETE
  USING (auth.uid() = user_id);
```

## App Architecture

### Folder Structure
```
/src
  /components
    /common (Button, Input, Card, etc.)
    /widgets (LoggingWidget, RiskIndicator, etc.)
    /charts (LineChart, BarChart, etc.)
  /screens
    /auth (Login, Signup, ForgotPassword)
    /home (Dashboard)
    /history (TriggersList, EpisodesList, TreatmentsList)
    /settings (Settings, Profile, Preferences)
    /logging (QuickLog, DetailedLog)
  /navigation
    AppNavigator.tsx
    AuthNavigator.tsx
  /services
    supabaseClient.ts
    authService.ts
    dataService.ts
  /hooks
    useAuth.ts
    useSupabase.ts
    useRiskCalculation.ts
  /utils
    dateHelpers.ts
    validations.ts
    riskAlgorithm.ts
  /types
    index.ts (TypeScript interfaces)
  /contexts
    AuthContext.tsx
    DataContext.tsx
  /constants
    colors.ts
    triggerTypes.ts
    symptomsTypes.ts
```

## Key Functionality Details

### Risk Level Algorithm
The risk level should be calculated based on:
1. **Trigger Frequency**: Count of triggers in past 24-48 hours
2. **Pattern Recognition**: Recurring trigger combinations
3. **Time-Based**: Days since last episode (higher risk if pattern suggests timing)
4. **Seasonal/Weather**: If location enabled, correlate with weather data
5. **Treatment Effectiveness**: Lower risk if recent treatments were effective

Risk Levels:
- **Low (Green)**: < 20% probability based on historical patterns
- **Medium (Yellow)**: 20-60% probability
- **High (Red)**: > 60% probability

### Offline-First Approach
- Use local storage (AsyncStorage or SQLite) for offline caching
- Queue mutations when offline
- Sync with Supabase when connection restored
- Optimistic UI updates
- Conflict resolution strategy (last-write-wins or manual review)

### Notifications
- Daily reminder to log any events
- High risk level alerts
- Medication reminders (future enhancement)
- Weekly/monthly summary reports

## Testing Strategy

### Unit Tests (Jest)
- Utility functions (risk algorithm, date helpers, validations)
- Custom hooks
- Redux reducers/actions (if used)
- Service functions

### Component Tests (React Native Testing Library)
- Individual components render correctly
- User interactions work as expected
- Forms validate properly
- Navigation flows

### Integration Tests (Playwright)
- End-to-end user flows
- Authentication flows
- Data CRUD operations
- Dashboard data display
- Offline/online sync

### Test Scenarios
1. User signup and login
2. Logging a trigger, episode, and treatment
3. Viewing historical data
4. Editing and deleting entries
5. Viewing dashboard with different time ranges
6. Risk level calculation accuracy
7. Offline mode and sync
8. Settings updates

## Security Considerations

- **Authentication**: Secure token storage, token refresh, session management
- **Data Privacy**: All PHI (Protected Health Information) encrypted at rest
- **HIPAA Compliance** (if applicable): Consider compliance requirements
- **API Security**: Rate limiting, input validation
- **Local Storage**: Encrypt sensitive data stored locally
- **Network**: Use HTTPS only, certificate pinning

## Performance Optimization

- **Lazy Loading**: Load components and data as needed
- **Pagination**: Limit data fetched at once
- **Caching**: Cache frequently accessed data
- **Image Optimization**: Compress and resize images
- **Bundle Size**: Code splitting and tree shaking
- **Database Indexes**: Proper indexing on frequently queried fields
- **Real-time**: Use Supabase real-time subscriptions judiciously

## Accessibility

- **Screen Reader Support**: Proper labels and hints
- **Color Contrast**: WCAG AA compliance
- **Touch Targets**: Minimum 44x44 points
- **Text Scaling**: Support dynamic type
- **Keyboard Navigation**: For users with motor impairments

## Future Enhancements

- Integration with wearables (heart rate, sleep data)
- Weather API integration for automatic trigger detection
- AI-powered pattern recognition and predictions
- Social features (share insights with doctor)
- Medication reminder system
- Export data to PDF for medical appointments
- Multi-language support
- Dark mode

## Development Workflow

1. **Setup**: Initialize React Native project, configure Supabase, set up MCP servers
2. **Database**: Create tables, set up RLS policies
3. **Authentication**: Implement auth flows
4. **Core Features**: Build logging, history, and dashboard screens
5. **Risk Algorithm**: Implement and test risk calculation
6. **Testing**: Write and run tests using Playwright and Jest
7. **Refinement**: UI/UX polish, performance optimization
8. **Deployment**: Build and deploy to app stores

## Success Metrics

- **User Engagement**: Daily/weekly active users, logging frequency
- **Data Quality**: Completeness of logged entries
- **Retention**: 30-day and 90-day retention rates
- **Performance**: App load time, crash-free rate
- **User Satisfaction**: App store ratings, user feedback

## Resources & References

- [Supabase Documentation](https://supabase.com/docs)
- [React Native Documentation](https://reactnative.dev/)
- [Playwright Documentation](https://playwright.dev/)
- [React Navigation](https://reactnavigation.org/)
- [TypeScript Documentation](https://www.typescriptlang.org/)

---

## Notes for Claude

When working on this project:
- Prioritize user experience for users who may be experiencing pain
- Keep forms simple and quick to complete
- Use clear, empathetic language throughout the app
- Ensure data privacy and security at every step
- Test thoroughly, especially authentication and data sync
- Consider edge cases (poor network, rapid logging, data conflicts)
- Use TypeScript strictly for better code quality
- Follow React Native best practices
- Implement proper error handling and user feedback
- Keep accessibility in mind for all features
