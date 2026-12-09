# Split App

**An open-source, India-first expense-sharing application.**

Split App is a mobile-first expense management application designed to make splitting bills, tracking shared expenses, and settling balances between friends, roommates, families, and groups simple and transparent.

The project aims to provide a straightforward alternative to existing expense-sharing platforms, with a focus on the Indian market.

> 🚧 **Status: Under Active Development**
>
> This project is currently in its initial setup and development phase. Features and documentation will evolve as development progresses.

## 🎯 Project Goals

- Make sharing expenses between people effortless.
- Simplify group expense tracking.
- Calculate individual balances accurately.
- Make settling debts easier.
- Build an India-first experience with INR as the default currency.
- Keep the project open source and community-friendly.

## ✨ Planned Features

### Core Features
- Passwordless authentication.
- Google Sign-In.
- Phone number authentication using OTP.
- Email-based authentication.
- Create and manage expense groups.
- Invite and manage group members.
- Add, edit, and delete expenses.
- Equal and unequal expense splitting.
- Automatic balance calculations.
- Track who owes whom.
- Record settlements between members.
- View group expense history.

### India-First Features
- Indian Rupee (INR) as the default currency.
- Indian phone number validation.
- UPI payment integration and payment links.
- QR-based payment support.
- Indian number and currency formatting.

*Some features are planned for future releases and are not yet implemented.*

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Mobile Application | React Native |
| Mobile Framework | Expo |
| Language | TypeScript |
| Backend | Node.js |
| Backend Framework | NestJS |
| Database | PostgreSQL |
| ORM | Prisma |
| Authentication | Google Sign-In, Phone OTP, Email OTP/Magic Link |
| Package Manager | npm |
| Version Control | Git & GitHub |

## 📁 Project Structure

```text
split-app/
│
├── mobile/                 # React Native + Expo application
│   ├── src/
│   ├── assets/
│   ├── app.json
│   └── package.json
│
├── backend/                # NestJS backend application
│   ├── prisma/
│   │   └── schema.prisma
│   ├── src/
│   ├── prisma7.config.ts
│   └── package.json
│
├── .gitignore
└── README.md
```

The architecture is intended to keep the mobile application, backend services, and business logic maintainable and independently extensible.

## 🚀 Getting Started

### Prerequisites

Install the following before starting:

- Node.js
- npm
- Git
- PostgreSQL
- Android Studio or Expo Go for mobile development

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/split-app.git
```

Navigate to the project:

```bash
cd split-app
```

### 2. Start the Mobile Application

```bash
cd mobile
npm install
npx expo start
```

Follow the Expo instructions to run the application on an emulator or physical device.

### 3. Start the Backend

Open another terminal:

```bash
cd backend
npm install
npm run start:dev
```

The NestJS development server runs at:

```text
http://localhost:3000
```

### 4. Configure PostgreSQL

Create a PostgreSQL database named:

```text
split_app
```

Configure your backend `.env` file:

```env
DATABASE_URL="postgresql://postgres:YOUR_PASSWORD@localhost:5432/split_app?schema=public"
```

Replace `YOUR_PASSWORD` with your local PostgreSQL password.

**Important:** Never commit `.env` files or database credentials to GitHub.

### 5. Prisma Setup

Prisma is used to manage database models, migrations, and database access.

Database schema and migration instructions will be added as the backend implementation progresses.

## 🗺️ Development Roadmap

- [x] Initialize Git repository.
- [x] Set up React Native with Expo.
- [x] Set up NestJS backend.
- [x] Install and configure PostgreSQL.
- [x] Install Prisma dependencies.
- [ ] Complete Prisma and PostgreSQL integration.
- [ ] Design authentication screens.
- [ ] Implement passwordless authentication.
- [ ] Implement user profiles.
- [ ] Implement group creation and invitations.
- [ ] Implement expense management.
- [ ] Implement equal and unequal splitting.
- [ ] Implement balance calculations.
- [ ] Implement settlements.
- [ ] Testing and initial MVP release.

## 🤝 Contributing

Contributions, suggestions, bug reports, and feature requests are welcome.

If you would like to contribute:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Submit a pull request.

Please keep contributions focused, well-documented, and easy to review.

## 📄 License

This project is intended to be open source.

The license will be finalized before the first public release.

---

**Built with the goal of making shared expenses simpler.**