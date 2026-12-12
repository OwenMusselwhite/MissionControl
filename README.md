# MissionControl

MissionControl is a space expedition tracking application I built for my .NET assignment. It keeps track of planetary missions and the crew members assigned to them.

## What the application does

- Shows a home page with links to the mission log and crew roster.
- Lists missions with their destination, launch date, status, and crew members.
- Lists crew members with their role, experience, and assigned mission.
- Lets authenticated users create, edit, and delete missions and crew members.
- Allows anyone to view the mission and crew member details.
- Uses a space-themed layout with responsive navigation and custom styling.

## Authentication

The application uses ASP.NET Core Identity for local authentication. The required account is created automatically when the application starts:

- Email: `prof@gc.ca`
- Password: `Test123$`

The SQLite database is called `app.db`. Database migrations run when the application starts.
