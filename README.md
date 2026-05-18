# AyaAI Background Services

A unified Node.js backend service providing push notifications, scheduled tasks, and API endpoints for two mobile applications: **AyaAI Safety** and **Bible Reading Tracker**.

## Overview

This server handles real-time notifications, scheduled reminders, and data management for:
- **AyaAI Safety App**: Safety alerts, crime notifications, location warnings, and time-based safety tips
- **Bible Reading Tracker App**: Daily scripture reminders, reading progress tracking, and streak management

## Features

### AyaAI Safety Features
- **Safety Alerts**: Real-time push notifications for safety-critical events
- **Crime Alerts**: Location-based crime notifications with severity levels
- **Location Warnings**: Dynamic location-based warnings with priority management
- **Time-Based Tips**: Scheduled safety tips delivered at optimal times (00:00, 06:00, 12:00, 18:00 UTC)
- **Automated Cleanup**: Removes expired alerts and old resolved cases (30-day retention)

### Bible Reading Tracker Features
- **Daily Scripture Reminders**: Smart reminders sent 4 times daily (6:00, 10:00, 14:00, 18:00 UTC)
- **Reading Progress Tracking**: Track daily scripture completion by date and user
- **Streak Calculation**: Automatic calculation of consecutive reading days
- **Customizable Settings**: User-controlled reminder preferences (enable/disable, time, timezone)
- **Intelligent Notifications**: Only sends reminders to users who haven't read today's scripture

## Technology Stack

- **Runtime**: Node.js v22+
- **Framework**: Express.js
- **Database**: Supabase (PostgreSQL)
- **Push Notifications**: Expo Push Notification Service
- **Scheduling**: node-cron
- **Security**: Helmet.js, CORS, Express Rate Limiter

## Installation

### Prerequisites
- Node.js 22.x or higher
- npm or yarn
- Supabase account with project setup
- Expo account (for push notifications)

### Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd AyaBackGroundServices
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   # Supabase Configuration
   SUPABASE_URL=https://your-project.supabase.co
   SUPABASE_SERVICE_KEY=your-service-role-key
   
   # Server Configuration
   PORT=3001
   ```

4. **Database Setup**
   
   Ensure the following tables exist in your Supabase database:
   
   **AyaAI Safety Tables:**
   - `safety_alerts`
   - `crime_alerts`
   - `location_warnings`
   - `time_tips`
   - `push_tokens`
   
   **Bible Reading Tracker Tables:**
   - `bible_reading_progress`
   - `bible_push_tokens`
   - `bible_reminder_settings`

5. **Start the server**
   ```bash
   node server.js
   ```

## API Documentation

### Health Check
```http
GET /health
```
Returns server status and timestamp.

---

### AyaAI Safety Endpoints

#### Push Token Management
```http
POST /save-push-token
Content-Type: application/json

{
  "token": "ExponentPushToken[xxxxxx]",
  "platform": "ios",
  "userId": "user123"
}
```

#### Safety Alerts
```http
GET /safety-alerts
POST /safety-alerts
```

#### Crime Alerts
```http
GET /crime-alerts
POST /crime-alerts
```

#### Location Warnings
```http
GET /location-warnings
POST /location-warnings
```

#### Time Tips
```http
GET /time-tips
POST /time-tips
POST /trigger-time-tip
```

---

### Bible Reading Tracker Endpoints

#### Reading Progress
```http
POST /bible/progress
Content-Type: application/json

{
  "userId": "user123",
  "date": "2026-05-18",
  "scriptureReference": "John 3:16"
}
```

```http
GET /bible/progress/:userId?startDate=2026-05-01&endDate=2026-05-31
GET /bible/check-today/:userId
GET /bible/streak/:userId
```

#### Push Notifications
```http
POST /bible/save-push-token
Content-Type: application/json

{
  "userId": "user123",
  "token": "ExponentPushToken[xxxxxx]",
  "platform": "android"
}
```

#### Reminder Settings
```http
POST /bible/reminder-settings
Content-Type: application/json

{
  "userId": "user123",
  "reminderEnabled": true,
  "reminderTime": "08:00:00",
  "timezone": "Africa/Johannesburg"
}
```

```http
GET /bible/reminder-settings/:userId
```

#### Manual Trigger (Testing)
```http
POST /bible/trigger-reminders
```

## Scheduled Tasks

The server runs automated background jobs:

| Task | Schedule | Description |
|------|----------|-------------|
| Check Alerts | Every 5 minutes | Deactivates expired safety and location alerts |
| Cleanup Old Data | Every hour | Removes inactive alerts older than 30 days |
| Time Tips | 00:00, 06:00, 12:00, 18:00 UTC | Sends scheduled safety tips |
| Scripture Reminders | 06:00, 10:00, 14:00, 18:00 UTC | Sends daily scripture reminders to users who haven't read |

## Security Features

- **Helmet.js**: Sets secure HTTP headers
- **CORS**: Configurable cross-origin resource sharing
- **Rate Limiting**: 100 requests per 15 minutes per IP
- **Service Key Authentication**: Uses Supabase service role for secure database access

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `SUPABASE_URL` | Yes | Your Supabase project URL |
| `SUPABASE_SERVICE_KEY` | Yes | Supabase service role key (not anon key) |
| `PORT` | No | Server port (default: 3001) |

## Deployment

### Production Recommendations

1. **Use a process manager**
   ```bash
   npm install -g pm2
   pm2 start server.js --name "aya-services"
   pm2 save
   pm2 startup
   ```




### Deployment Platforms

This service can be deployed on:

- **Railway**: Automatic deployment from Git
- **Render**: Web Service with Node.js environment


## Development

### Running in Development Mode
```bash
npm install -g nodemon
nodemon server.js
```

### Testing Endpoints
```bash
# Test health endpoint
curl http://localhost:3001/health

# Test manual trigger
curl -X POST http://localhost:3001/bible/trigger-reminders
```

## Troubleshooting

### Common Issues

**"Error: supabaseUrl is required"**
- Ensure `.env` file exists with valid `SUPABASE_URL` and `SUPABASE_SERVICE_KEY`

**Push notifications not sending**
- Verify Expo push tokens are valid
- Check that users have granted notification permissions
- Review Expo dashboard for delivery status

**Scheduled tasks not running**
- Verify server is running continuously
- Check server logs for cron execution
- Ensure timezone settings are correct

**Database connection issues**
- Verify Supabase project is active
- Check service role key permissions
- Ensure database tables exist with correct schema

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request


