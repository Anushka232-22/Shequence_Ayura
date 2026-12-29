# AYURA

**Ancient Wisdom. Personalized Wellness. A Healthier You.**

AYURA is a personalized Ayurvedic wellness platform designed to bridge traditional Ayurvedic principles with modern technology. It helps users understand their unique Ayurvedic constitution (Prakriti), discover their dominant Dosha, and receive personalized wellness recommendations based on their individual profiles and health goals.

AYURA is more than an Ayurvedic information website — it is a personalized wellness companion that brings patients and Ayurvedic practitioners together through role-based experiences, constitution assessment, tailored recommendations, and a unified wellness dashboard.

The platform follows a structured user journey, taking users from registration and Prakriti assessment to personalized health insights and wellness management.

---

## Project Overview

AYURA is built around two primary user roles:

- **Patients:** Users who want to understand their Ayurvedic constitution, explore personalized wellness recommendations, and manage their wellness journey.
- **Ayurvedic Doctors:** Practitioners who can register through a dedicated doctor onboarding flow and access a separate doctor-facing experience.

The platform uses a questionnaire-based Dosha calculation system to identify the user's dominant constitution across the three Ayurvedic Doshas:

- **Vata** – Associated with movement and activity.
- **Pitta** – Associated with metabolism and transformation.
- **Kapha** – Associated with structure and stability.

The assessment generates a constitution breakdown with percentage contributions and corresponding recommendations.

---

## Core User Journey

1. **User Registration:** Users visit the platform and select their role — Patient or Doctor.
2. **Authentication:** Users create an account and securely log in.
3. **Prakriti Assessment:** Patients complete a 10-question questionnaire about their physical characteristics, lifestyle, digestion, sleep, and other constitution-related traits.
4. **Dosha Analysis:** The Dosha calculation algorithm processes the answers and determines the user's Vata, Pitta, and Kapha percentages.
5. **Personalized Results:** Users receive their dominant Dosha, constitution breakdown, and corresponding wellness recommendations.
6. **Profile Creation:** Patients provide additional information, including age, gender, location, health goals, dietary restrictions, and current health concerns.
7. **Personalized Dashboard:** Users access their wellness dashboard, which displays their Dosha profile, wellness indicators, and recommended meals.
8. **Doctor Experience:** Doctors follow a separate registration and dashboard flow designed for Ayurvedic practitioners.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 14, React.js |
| Styling | Tailwind CSS |
| Animations | Framer Motion |
| Backend | Next.js API Routes |
| Database | MongoDB |
| Authentication | JWT, bcryptjs |
| Session Management | js-cookie |
| Data Visualization | Recharts |
| Language | JavaScript |

---

## Project Structure

```text
Shequence_Ayura/
│
├── app/                       # Next.js App Router
│   ├── api/                   # Backend API routes
│   │   ├── auth/              # Signup and login
│   │   ├── quiz/              # Prakriti quiz submission
│   │   └── profile/           # User profile management
│   │
│   ├── signup/                # Role selection and registration
│   ├── login/                 # User authentication
│   │
│   └── app/                   # Patient application
│       ├── quiz/              # 10-question Prakriti assessment
│       ├── results/           # Dosha analysis and recommendations
│       ├── profile/           # Profile creation and management
│       └── dashboard/         # Personalized wellness dashboard
│
├── components/                # Reusable UI components
│
├── lib/                       # Core application logic
│   ├── doshaCalculator.js     # Dosha calculation logic
│   └── db.js                  # Database connection and mock fallback
│
├── pages/                     # Additional pages and API structure
│
├── public/                    # Static assets
│
├── .env.example               # Environment configuration template
├── COMPLETE_BUILD_GUIDE.md    # Detailed implementation guide
├── QUICKSTART.md              # Quick setup and testing guide
├── QUICK_START.md             # Additional setup documentation
│
├── package.json               # Dependencies and scripts
└── README.md
```

---

## Key Features Implemented

### 1. Role-Based Registration and Authentication

- Separate signup journeys for Patients and Ayurvedic Doctors.
- Secure password hashing using bcryptjs.
- JWT-based authentication.
- Login and logout functionality.
- Session handling through cookies.
- Role-based navigation and dashboard redirection.

### 2. Prakriti Assessment System

- Interactive 10-question Ayurvedic constitution questionnaire.
- Questions covering physical characteristics, digestion, sleep, activity, and temperament.
- Dynamic question navigation with back and next functionality.
- Real-time progress indicator.
- Answer submission and Dosha calculation.

### 3. Dosha Analysis and Results

- Calculates the user's Vata, Pitta, and Kapha constitution percentages.
- Identifies the dominant Dosha.
- Displays individual Dosha characteristics and descriptions.
- Provides constitution-based wellness recommendations.
- Supports retaking the assessment.

### 4. Personalized Patient Profile

Patients can create profiles containing:

- Age and gender.
- Location and city.
- Personal health goals.
- Dietary restrictions.
- Current health concerns.

This information establishes the foundation for personalized wellness experiences.

### 5. Patient Wellness Dashboard

- Personalized Dosha profile card.
- Wellness score display.
- Daily wellness indicators, including sleep, stress, digestion, and energy.
- Recommended meals with descriptions.
- Navigation for different wellness sections.

### 6. Doctor Registration and Dashboard

- Dedicated doctor registration flow.
- Collection of professional details, including specialization, experience, and license information.
- Separate doctor-facing dashboard.
- Doctor-oriented statistics and appointment sections.

### 7. Responsive User Interface

- Modern, clean, wellness-oriented interface.
- Custom Tailwind CSS styling.
- Responsive layouts for desktop and mobile devices.
- Interactive UI elements and animations using Framer Motion.
- Reusable React components.

---

## Application Flow

```text
                  AYURA
                    |
              Landing Page
                    |
                 Sign Up
                    |
             Select User Role
                    |
          +---------+---------+
          |                   |
        Patient              Doctor
          |                   |
      Registration        Registration
          |                   |
        Login             Doctor Dashboard
          |
     Prakriti Quiz
     (10 Questions)
          |
     Dosha Calculator
          |
      Results Page
          |
   Personalized Dosha
      Recommendations
          |
    Profile Creation
          |
   Patient Dashboard
          |
    Wellness Journey
```

---

## Running the Application

### Prerequisites

- Node.js (v18 or later recommended)
- npm
- MongoDB (optional for the mock-data development setup)

### Step 1: Clone the Repository

```bash
git clone https://github.com/Anushka232-22/Shequence_Ayura.git

cd Shequence_Ayura
```

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Configure Environment Variables

Create a `.env.local` file in the project root.

Use `.env.example` as the reference for the required configuration.

For MongoDB-backed operation, configure your database connection URI and authentication-related secrets as required by the application.

The development setup also supports a mock database fallback, so MongoDB is not required for the basic demo flow.

### Step 4: Start the Development Server

```bash
npm run dev
```

### Step 5: Open the Application

Visit:

```text
http://localhost:3000
```

### Production Build

To create a production build:

```bash
npm run build
```

To start the production server:

```bash
npm run start
```

---

## Demo and Testing

AYURA supports testing through two separate user journeys.

**Patient Journey:**

- Register as a patient.
- Complete the 10-question Prakriti quiz.
- Explore the Dosha percentage breakdown.
- View personalized recommendations.
- Complete profile setup.
- Access the patient dashboard.

**Doctor Journey:**

- Select the Doctor registration option.
- Enter professional details.
- Register and access the doctor-facing dashboard.

The repository's `QUICKSTART.md` provides additional step-by-step testing instructions.

---

## Current Implementation Scope

The current foundation includes:

- Next.js application infrastructure.
- Patient and doctor role-based registration.
- JWT authentication and password hashing.
- Prakriti questionnaire and Dosha calculation.
- Dosha results and personalized recommendations.
- Patient profile creation.
- Patient and doctor dashboard foundations.
- Responsive frontend and reusable components.
- MongoDB integration architecture with mock-data fallback.

**Important implementation note:** Some dashboard indicators and meal recommendations currently use sample/mock data. The platform's wellness score and other tracking features should not be interpreted as fully operational clinical measurements.

---

## What's Next (Future Enhancements)

- AI-powered Ayurvedic wellness assistant for conversational guidance.
- Daily wellness tracking with interactive graphs and historical trends.
- Personalized meal and recipe recommendations based on Dosha, health goals, and dietary restrictions.
- Ayurvedic learning module with curated educational content.
- Doctor-patient consultation and appointment booking.
- Enhanced doctor verification and patient management.
- Persistent database integration for complete user and wellness records.
- Advanced personalization using user activity and wellness history.
- Improved analytics and progress monitoring.

---

## Vision

AYURA aims to make personalized Ayurvedic wellness more accessible by combining traditional knowledge with modern web technologies.

By connecting constitution assessment, personalized recommendations, patient profiles, and practitioner-oriented experiences in one platform, AYURA creates a foundation for a more accessible and structured approach to everyday wellness.

**Discover your Prakriti. Understand your Dosha. Begin your wellness journey with AYURA.** 🌿
