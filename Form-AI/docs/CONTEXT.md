# AI Fitness Coach App - Complete Specification

## 1. App Overview

A comprehensive fitness and nutrition application that combines AI-powered personalization, body transformation visualization, and workout guidance to help users achieve their health goals through a 4-month personalized program.

### Core Value Proposition

- 🎯 Personalized 4-month workout plans based on user data
- 🪞 AI-powered body transformation predictions (Mirror AI)
- 💪 Professional workout demonstrations with timers
- 🥗 Nutrition tracking with AI assistance
- 📊 Progress monitoring and analytics

---

## Tech Stack
- Frontend: React Native with TypeScript, Expo, and Expo Router
- Backend/Database: Supabase
- UI Framework: React Native Paper
- AI Processing: DeepSeek



## 2. User Flow & Feature Breakdown

### 2.1 Welcome Screen

**Purpose:** First impression and entry point

**Design Elements:**
- Clean, minimalist interface
- App logo and tagline
- Clear call-to-action buttons

**Actions:**
- Sign Up with Email
- Log In (for returning users)

---


### 2.2 Email Registration

**Fields Required:**
- Email address
- Password (with strength indicator)
- Password confirmation
- Terms & Privacy Policy acceptance

**Validation:**
- Email format verification
- Password requirements (min 8 characters, etc.)
- Email uniqueness check

---

### 2.3 Onboarding Questionnaire (8-10 Questions)

**Purpose:** Collect essential data for AI personalization

#### Question Set

1. **Gender**
   - Male / Female / Other
   - *Affects calorie calculations and exercise recommendations*

2. **Age**
   - Number input
   - *Used for metabolic rate calculations*

3. **Current Weight**
   - Number input with unit selection (kg/lbs)
   - *Baseline for progress tracking*

4. **Height**
   - Number input with unit selection (cm/feet+inches)
   - *Used for BMI and calorie calculations*

5. **Goal Weight** *(Optional)*
   - Target weight for transformation
   - *Helps set realistic timelines*

6. **Activity Level**
   - Sedentary (little to no exercise)
   - Lightly Active (1-3 days/week)
   - Moderately Active (3-5 days/week)
   - Very Active (6-7 days/week)
   - Extremely Active (athlete level)

7. **Fitness Goal**
   - Lose Weight
   - Build Muscle
   - Get Toned
   - Improve Endurance
   - General Fitness
   - Flexibility

8. **Target Body Areas** *(Multi-select)*
   - Abs/Core
   - Arms
   - Chest
   - Back
   - Legs
   - Glutes
   - Full Body

9. **Workout Frequency Preference**
   - Every day
   - Every other day (3-4x/week)
   - 2-3 times per week
   - Flexible schedule

10. **Primary Motivation**
    - Health improvement
    - Weight loss
    - Muscle gain
    - Better appearance
    - Increased energy
    - Sport performance
    - Other (text input)

#### UI/UX Notes

- Progress indicator showing question X of 10
- Back button to edit previous answers
- Skip option where appropriate
- Save progress in case user exits

---

### 2.4 Mirror AI - Body Transformation Visualization

**Purpose:** Show predicted body transformation after 4 months of consistent training

#### Process Flow

**1. Photo Capture Setup**
- Instructions: *"Take a front-facing photo in well-lit area"*
- Guidelines overlay (body positioning markers)
- Privacy notice: *"Photo stays on device, used only for AI processing"*

**2. Photo Requirements**
- Front-facing pose
- Full body visible
- Minimal clothing (for accurate body shape analysis)
- Neutral background preferred

**3. AI Processing**
- Upload photo to AI model
- Analyze current body composition
- Generate predicted transformation based on:
  - Selected fitness goal
  - Target areas
  - Workout frequency
  - 4-month timeline

**4. Results Display**
- **Side-by-side comparison:**
  - **Left:** Current body (uploaded photo)
  - **Right:** Predicted body after 4 months
- **Motivational message:** *"If you follow your personalized plan consistently, you could look like this in 4 months!"*
- **Disclaimer:** *"Results may vary based on diet, consistency, and individual factors"*

#### Technical Notes

- Image processing API integration
- Body segmentation and pose estimation
- Transformation model based on statistical data
- Secure image storage and handling

---

### 2.5 Personalized Program Generation

**Purpose:** AI Coach creates custom 4-month workout plan

#### AI Coach Processing

**Inputs Used:**
- All onboarding answers
- Body composition from Mirror AI
- Target areas and goals
- Workout frequency preference

**Outputs Generated:**
- 4-month progressive workout plan
- Exercise selection tailored to goals
- Weekly schedule structure
- Rest day recommendations
- Progression milestones

#### Program Preview Screen

**Display Elements:**

**Header:** *"Your Personalized 4-Month Program"*

**Summary Card:**
- Program duration: 16 weeks
- Workouts per week: X
- Average workout time: X minutes
- Primary focus: [Target areas]

**Month-by-Month Breakdown:**

| Month | Focus | Weeks | Intensity |
|-------|-------|-------|-----------|
| **Month 1** | Foundation & Form | 1-4 | Beginner to Moderate |
| **Month 2** | Strength Building | 5-8 | Moderate |
| **Month 3** | Progressive Overload | 9-12 | Moderate to Advanced |
| **Month 4** | Peak Performance | 13-16 | Advanced |

**Expected Results:**
- Predicted weight change
- Muscle gain estimate
- Strength improvements
- Endurance gains

**CTA:** Mirror AI Transformation Photo + "Start Your Journey" button

---

### 2.6 Home Screen (Main Dashboard)

**Purpose:** Central hub for daily workouts and quick access to features

#### Layout Sections

**Top Section: Daily Workout Card**

*Content:*
- **Today\'s Workout Title** *(e.g., "Upper Body Strength - Week 3, Day 2")*
- **Duration:** Estimated time (e.g., "35 minutes")
- **Exercises:** Number of exercises (e.g., "8 exercises")
- **Status:** Not Started / In Progress / Completed
- **CTA:** Large "Start Workout" button

*Visual Elements:*
- Progress ring showing completion percentage
- Thumbnail preview of first exercise
- Difficulty indicator

**Middle Section: Quick Stats**
- Current Week: Week X of 16
- Workouts Completed: X/Y this week
- Current Streak: X days
- Calories Burned Today: XXX kcal (if available)

**Bottom Section: Feature Cards**

| Feature | Description | Access |
|---------|-------------|--------|
| 🤖 **AI Coach** | Chat with your personal AI coach | 🔒 PRO |
| 🪞 **Mirror AI** | Update your body transformation prediction | 🔒 PRO |
| 🍽️ **CalAI** | AI-powered meal and calorie tracking | 🔒 PRO |
| 📈 **Progress** | View your fitness journey stats | ✅ Free |

**Bottom Navigation Bar:**
- Home (active)
- Workouts
- Progress
- Profile

---

### 2.7 Workout Execution Screen

**Purpose:** Guide users through exercises with professional instruction

**Inspiration Reference:** *"Trenirovka dlya doma" app quality standards*

#### Screen Layout

**Header:**
- Workout title
- Current exercise number (e.g., "Exercise 3 of 8")
- Exit button (with save progress option)

**Main Content Area:**

**Exercise Video/Animation**
- High-quality demonstration video
- Looping animation
- Multiple camera angles (swipe to change view)
- Option to pause/play

**Exercise Information Panel**
- **Exercise Name:** e.g., "Push-ups"
- **Target Muscles:** e.g., "Chest, Triceps, Shoulders"
- **Sets x Reps:** e.g., "3 sets × 12 reps"
- **Rest Time:** e.g., "60 seconds between sets"
- **Equipment:** e.g., "None" or "Dumbbells"

**Instructions Section**
- Step-by-step text instructions:
  1. Starting position description
  2. Movement execution
  3. Breathing cues
  4. Common mistakes to avoid
- **Tips:** Form cues and modifications

#### Interactive Timer System

**For Reps-Based Exercises:**
- Checkbox for each set completed
- Manual rep counter
- Rest timer auto-starts after set completion

**For Time-Based Exercises:**
- Large countdown timer
- Pause/Resume controls
- Visual progress bar
- Audio cues (beeps for last 5 seconds)

**For Rest Periods:**
- Countdown timer
- "Skip Rest" button
- "Add 15 seconds" button
- Notification when rest is complete

#### Action Buttons

- **Done** - Mark set as complete
- **Can\'t Do This** - Suggest alternative exercise
- **Next Exercise** - Skip to next (after completing sets)

**Bottom Controls:**
- Previous Exercise button
- Next Exercise button
- Progress bar showing workout completion

#### Additional Features

**Workout Session Management:**
- Auto-save progress every action
- Resume incomplete workouts
- Workout history log
- Calorie estimation during workout

**Audio Coaching:**
- Voice instructions (optional)
- Exercise name announcement
- Rest period countdown
- Motivational cues

**Modifications System:**
- Difficulty adjustment (easier/harder variations)
- Equipment alternatives
- Injury-friendly modifications

---

### 2.8 Premium Features (PRO)

#### 2.8.1 AI Coach Chat

**Purpose:** Personalized fitness and nutrition guidance

**Capabilities:**
- Answer fitness questions
- Provide form corrections
- Suggest workout modifications
- Give nutrition advice
- Adjust program based on feedback
- Motivation and accountability

**Interface:**
- Chat-style messaging
- Quick action buttons (e.g., "Modify today\'s workout", "Meal suggestions")
- Voice input option
- Context-aware (knows user\'s program and progress)

**Conversation Examples:**
- *"I\'m feeling sore, should I rest?"*
- *"What should I eat before workout?"*
- *"Can you make today\'s workout easier?"*
- *"I want to focus more on abs"*

---

#### 2.8.2 Mirror AI Extended

**Purpose:** Track visual transformation progress

**Features:**

**Monthly Updates:**
- Retake body photos each month
- Compare against original and predicted
- AI analyzes actual progress vs. expected

**Progress Visualization:**
- Timeline slider showing transformation
- Before/After comparisons
- Side-by-side monthly progress
- Body measurements tracking overlay

**Prediction Adjustment:**
- AI updates future predictions based on actual progress
- Provides insights: *"You\'re ahead of schedule!"* or *"Let\'s increase intensity"*

**Privacy:**
- All photos stored locally with encryption
- Optional cloud backup with consent
- Easy deletion of all photos

---

#### 2.8.3 CalAI - AI Calorie Tracking

**Purpose:** Simplify nutrition tracking with AI

**Core Functionality:**

**Meal Logging Methods:**

1. **Photo Upload:**
   - Take photo of meal
   - AI identifies foods
   - Estimates portions and calories
   - User confirms or adjusts

2. **Voice Input:**
   - *"I ate chicken breast with rice and broccoli"*
   - AI parses and logs

3. **Text Input:**
   - Type meal description
   - AI autocompletes and suggests items

4. **Manual Database Search:**
   - Traditional barcode scan and database

**Nutritional Analysis:**
- Daily calorie goal (calculated from profile)
- Macros breakdown (Protein, Carbs, Fats)
- Micronutrients tracking
- Hydration reminder

**Smart Features:**

*Meal Suggestions:*
- Based on remaining daily calories
- Aligned with fitness goals
- Considers user preferences

*Recipe Analysis:*
- Scan recipe or paste URL
- Get complete nutritional breakdown

*Restaurant Menu Helper:*
- Identify healthier options
- Calorie estimates for menu items

**Integration:**
- Syncs with workout calorie burn
- Adjusts daily goals based on activity
- Shows net calories (consumed - burned)

**Dashboard Displays:**
- Calories consumed today
- Remaining calories
- Macro chart (ring or bar graph)
- Meal history timeline
- Weekly nutrition trends

---

### 2.9 Progress Tracking (Free Feature)

**Purpose:** Visualize fitness journey and achievements

#### Progress Tabs

**1. Overview Tab**

*Current Stats:*
- Current weight vs. starting weight
- Weight change graph (4-month view)
- Total workouts completed
- Total active days
- Current streak

*Weekly Summary:*
- Workouts this week: X/Y
- Avg workout duration
- Calories burned this week
- Weight change this week

**2. Workout History Tab**

- Calendar view showing completed workouts
- List view with dates and workout titles
- Filter by week/month
- Tap to view workout details

**3. Body Metrics Tab**

*Weight Tracking:*
- Line graph over time
- Weekly weigh-in reminders
- Manual entry with date

*Measurements (Optional):*
- Chest, waist, hips, arms, thighs
- Input with body diagram
- Comparison charts

*Body Photos (Basic):*
- Monthly progress photos
- Before/After comparison
- *(PRO: Mirror AI integration)*

**4. Achievements Tab**

*Badges/Milestones:*
- First workout completed
- 7-day streak
- 1 month complete
- 50 workouts
- Weight milestones
- Personal records

*Statistics:*
- Total workouts: XXX
- Total time exercised: XX hours
- Total calories burned: XXXX
- Strongest streak: XX days

**5. Performance Tab**

*Strength Progression:*
- Track weights lifted over time
- Reps improved
- Exercise PRs (personal records)

*Endurance Metrics:*
- Workout duration trends
- Rest time reductions
- Cardio improvements

---

### 2.10 Profile & Settings

#### Profile Tab

- User avatar/photo
- Name and basic info
- Current program summary
- Subscription status

#### Settings

**Account:**
- Edit profile information
- Change email/password
- Subscription management

**Notifications:**
- Workout reminders
- Rest day reminders
- Motivational messages
- Achievement notifications

**Preferences:**
- Units (metric/imperial)
- Language
- Theme (light/dark mode)
- Audio coach on/off

**App Settings:**
- Clear cache
- Download workouts for offline
- Privacy settings
- Data backup

**Support:**
- Help center
- Contact support
- Report issue
- FAQs

**Legal:**
- Terms of service
- Privacy policy
- Licenses

---

## 3. Technical Requirements

### 3.1 Backend & Database

**User Data Storage:**
- User profiles and authentication
- Onboarding questionnaire responses
- Workout programs (personalized per user)
- Workout completion history
- Progress metrics (weight, measurements)
- Body photos (encrypted)
- Meal logs and nutrition data

**API Integrations:**
- AI/ML models for:
  - Body transformation prediction
  - Meal recognition and calorie estimation
  - Chatbot (AI Coach)
- Authentication service
- Payment processing (subscriptions)
- Cloud storage (optional photo backup)

---

### 3.2 Frontend

**Platforms:**
- iOS (Swift/SwiftUI)
- Android (Kotlin/Jetpack Compose)
- *Or cross-platform (React Native/Flutter)*

**Key Features:**
- Video player for exercise demonstrations
- Timer system with notifications
- Camera integration
- Offline mode for downloaded workouts
- Push notifications
- In-app purchases (PRO subscription)

---

### 3.3 Content Management

**Exercise Library:**
- 200+ exercises
- Multiple difficulty levels
- Video demonstrations (HD quality)
- Text instructions
- Modification alternatives
- Proper tagging (muscle groups, equipment, difficulty)

**Workout Programs:**
- Algorithm for generating personalized plans
- Progressive overload logic
- Deload weeks
- Variety to prevent boredom
- Adaptation based on user feedback

---

### 3.4 AI/ML Components

**Mirror AI (Body Transformation):**
- Image segmentation model
- Body composition analysis
- Transformation generation model
- Before/after comparison algorithm

**CalAI (Food Recognition):**
- Computer vision for meal photos
- NLP for voice/text meal logging
- Food database integration
- Portion size estimation

**AI Coach (Chatbot):**
- NLP for understanding user queries
- Context awareness (user profile, progress)
- Fitness knowledge base
- Response generation with personality

---

### 3.5 Analytics & Metrics

**Track User Behavior:**
- Workout completion rates
- Feature usage (free vs. PRO)
- Retention metrics
- Drop-off points
- Session duration

**Performance Metrics:**
- App load time
- Video streaming quality
- API response times
- Error rates

---

## 4. Monetization Strategy

### Free Tier

- ✅ Core workout program
- ✅ Basic progress tracking
- ✅ Exercise demonstrations
- ✅ Limited workout history

### PRO Tier (Subscription)

**Pricing:** Monthly: $X.99 | Annual: $XX.99

**Includes:**
- 🤖 AI Coach chat (unlimited)
- 🪞 Mirror AI extended (monthly updates)
- 🍽️ CalAI calorie tracking
- 📊 Advanced analytics
- 📥 Offline workout downloads
- 🚫 Ad-free experience
- 🎯 Priority support
- ⚡ Early access to new features

**Trial:**
- 7-day free trial for PRO features
- No credit card required for trial

---

## 5. Development Phases

### Phase 1: MVP (Minimum Viable Product)

- [ ] User authentication
- [ ] Onboarding questionnaire
- [ ] Basic Mirror AI (single prediction)
- [ ] Personalized program generation
- [ ] Workout execution screen with timer
- [ ] Basic progress tracking
- [ ] Free tier functionality

### Phase 2: PRO Features

- [ ] AI Coach chatbot
- [ ] Mirror AI extended features
- [ ] CalAI integration
- [ ] Subscription system
- [ ] Advanced progress analytics

### Phase 3: Enhancement

- [ ] Social features (optional sharing)
- [ ] Community challenges
- [ ] Wearable device integration
- [ ] Advanced personalization algorithms
- [ ] Recipe database
- [ ] Meal planning

### Phase 4: Scale

- [ ] Additional workout programs (yoga, HIIT, etc.)
- [ ] Multiple language support
- [ ] Corporate wellness partnerships
- [ ] Physical therapist mode
- [ ] Personal trainer dashboard

---

## 6. User Experience Principles

| Principle | Implementation |
|-----------|----------------|
| **Simplicity** | Clean interface, minimal cognitive load |
| **Motivation** | Positive reinforcement, achievements, streaks |
| **Guidance** | Clear instructions, helpful tooltips |
| **Flexibility** | Allow program adjustments, skip/swap exercises |
| **Privacy** | Transparent data usage, secure storage |
| **Accessibility** | Support for different fitness levels |
| **Consistency** | Regular reminders without being annoying |
| **Visual Appeal** | High-quality media, modern design |

---

## 7. Success Metrics (KPIs)

- **User Acquisition:** Downloads, sign-ups
- **Activation:** Completed onboarding, first workout done
- **Engagement:** Daily active users, workouts per week
- **Retention:** 7-day, 30-day, 90-day retention rates
- **Conversion:** Free to PRO upgrade rate
- **Revenue:** MRR, ARR, LTV/CAC ratio
- **Satisfaction:** App store ratings, NPS score
- **Program Completion:** % users finishing 4-month program

---

## 8. Competitive Advantages

1. **AI-Powered Personalization** - Truly customized programs
2. **Visual Motivation** - Mirror AI transformation predictions
3. **All-in-One Solution** - Workout + Nutrition combined
4. **Professional Quality** - "Trenirovka dlya doma" standard workouts
5. **Intelligent Tracking** - CalAI simplifies nutrition logging
6. **Human-Like Coach** - AI Coach provides guidance without judgment
7. **Long-Term Program** - 4-month structured approach vs. random workouts

---

## 9. Risk Mitigation

### Potential Issues & Solutions

**AI Prediction Accuracy:**
- ✅ Disclaimer about realistic expectations
- ✅ Conservative estimates
- ✅ Focus on effort-based messaging

**User Retention:**
- ✅ Engagement features (streaks, achievements)
- ✅ Regular program updates
- ✅ Community building

**Exercise Safety:**
- ✅ Clear form instructions
- ✅ Modification options
- ✅ Disclaimer and consultation recommendation

**Privacy Concerns:**
- ✅ Transparent data policy
- ✅ Local-first storage where possible
- ✅ Easy data deletion

**Subscription Fatigue:**
- ✅ Competitive pricing
- ✅ Clear value proposition
- ✅ Generous free tier

---

## 10. Next Steps for Developer

### 1. Technical Stack Decision
- [ ] Choose platform (native vs. cross-platform)
- [ ] Select backend infrastructure
- [ ] Identify AI/ML services

### 2. Design Phase
- [ ] Create wireframes
- [ ] Design UI mockups
- [ ] Develop brand identity

### 3. Content Creation
- [ ] Film exercise videos
- [ ] Write instructions
- [ ] Build exercise database

### 4. AI Model Training
- [ ] Gather training data
- [ ] Train/fine-tune models
- [ ] Test accuracy

### 5. Development Sprint Planning
- [ ] Break down into epics and user stories
- [ ] Estimate timeline
- [ ] Set milestones

### 6. Testing Strategy
- [ ] Beta testing plan
- [ ] User feedback collection
- [ ] Iterative improvements

---

## 11. Database Schema (Supabase/PostgreSQL)

### Core Tables

#### 11.1 Authentication & User Management

**Table: `users`** (Managed by Supabase Auth)
```sql
-- Extended via user_profiles table
-- Supabase handles: id, email, encrypted_password, email_confirmed_at, etc.
```

**Table: `user_profiles`**
```sql
CREATE TABLE user_profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  
  -- Basic Info
  full_name VARCHAR(255),
  avatar_url TEXT,
  date_of_birth DATE,
  
  -- Onboarding Data
  gender VARCHAR(20), -- 'male', 'female', 'other'
  age INTEGER,
  height_cm DECIMAL(5,2),
  current_weight_kg DECIMAL(5,2),
  goal_weight_kg DECIMAL(5,2),
  
  -- Fitness Profile
  activity_level VARCHAR(50), -- 'sedentary', 'lightly_active', 'moderately_active', 'very_active', 'extremely_active'
  fitness_goal VARCHAR(50), -- 'lose_weight', 'build_muscle', 'get_toned', 'improve_endurance', 'general_fitness', 'flexibility'
  target_body_areas TEXT[], -- Array: ['abs', 'arms', 'chest', 'back', 'legs', 'glutes', 'full_body']
  workout_frequency VARCHAR(50), -- 'daily', 'every_other_day', '2_3_times_week', 'flexible'
  primary_motivation TEXT,
  
  -- Preferences
  preferred_units VARCHAR(10) DEFAULT 'metric', -- 'metric' or 'imperial'
  language VARCHAR(10) DEFAULT 'en',
  theme VARCHAR(20) DEFAULT 'light', -- 'light', 'dark', 'auto'
  audio_coach_enabled BOOLEAN DEFAULT true,
  
  -- Notifications Settings
  workout_reminders BOOLEAN DEFAULT true,
  rest_day_reminders BOOLEAN DEFAULT true,
  motivational_messages BOOLEAN DEFAULT true,
  achievement_notifications BOOLEAN DEFAULT true,
  
  -- System
  onboarding_completed BOOLEAN DEFAULT false,
  onboarding_step INTEGER DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index for quick profile lookups
CREATE INDEX idx_user_profiles_onboarding ON user_profiles(onboarding_completed);
```

---

#### 11.2 Exercise Library

**Table: `exercises`**
```sql
CREATE TABLE exercises (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  
  -- Basic Info
  name VARCHAR(255) NOT NULL,
  description TEXT,
  instructions TEXT[], -- Step-by-step array
  tips TEXT,
  common_mistakes TEXT,
  
  -- Classification
  category VARCHAR(50), -- 'strength', 'cardio', 'flexibility', 'balance'
  primary_muscle_group VARCHAR(50), -- 'chest', 'back', 'legs', 'arms', 'shoulders', 'core', 'full_body'
  secondary_muscle_groups TEXT[], -- Array of muscle groups
  difficulty_level VARCHAR(20), -- 'beginner', 'intermediate', 'advanced'
  
  -- Equipment
  equipment TEXT[], -- ['none', 'dumbbells', 'barbell', 'resistance_band', 'yoga_mat', etc.]
  equipment_required BOOLEAN DEFAULT false,
  
  -- Exercise Type
  exercise_type VARCHAR(30), -- 'reps', 'time', 'distance'
  default_sets INTEGER DEFAULT 3,
  default_reps INTEGER,
  default_duration_seconds INTEGER,
  default_rest_seconds INTEGER DEFAULT 60,
  
  -- Media
  video_url TEXT,
  video_thumbnail_url TEXT,
  alternative_video_urls TEXT[], -- Different angles
  demonstration_gif_url TEXT,
  
  -- Alternatives & Modifications
  easier_alternative_id UUID REFERENCES exercises(id),
  harder_alternative_id UUID REFERENCES exercises(id),
  no_equipment_alternative_id UUID REFERENCES exercises(id),
  
  -- Metadata
  calories_per_minute DECIMAL(5,2),
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes for efficient querying
CREATE INDEX idx_exercises_muscle_group ON exercises(primary_muscle_group);
CREATE INDEX idx_exercises_difficulty ON exercises(difficulty_level);
CREATE INDEX idx_exercises_category ON exercises(category);
CREATE INDEX idx_exercises_equipment ON exercises USING GIN(equipment);
```

---

#### 11.3 Workout Programs

**Table: `workout_programs`**
```sql
CREATE TABLE workout_programs (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  
  -- Program Details
  title VARCHAR(255) NOT NULL,
  description TEXT,
  duration_weeks INTEGER DEFAULT 16,
  workouts_per_week INTEGER,
  
  -- Personalization
  based_on_goal VARCHAR(50),
  target_areas TEXT[],
  intensity_level VARCHAR(20), -- 'beginner', 'intermediate', 'advanced'
  
  -- Status
  status VARCHAR(20) DEFAULT 'active', -- 'active', 'completed', 'paused', 'archived'
  start_date DATE,
  expected_end_date DATE,
  actual_end_date DATE,
  
  -- AI Generation Metadata
  generated_by_ai BOOLEAN DEFAULT true,
  ai_model_version VARCHAR(50),
  generation_parameters JSONB,
  
  -- Progress
  current_week INTEGER DEFAULT 1,
  current_day INTEGER DEFAULT 1,
  completion_percentage DECIMAL(5,2) DEFAULT 0,
  
  -- Metadata
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_workout_programs_user ON workout_programs(user_id);
CREATE INDEX idx_workout_programs_status ON workout_programs(status);
CREATE INDEX idx_workout_programs_current_week ON workout_programs(current_week);
```

**Table: `workout_days`**
```sql
CREATE TABLE workout_days (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  program_id UUID REFERENCES workout_programs(id) ON DELETE CASCADE,
  
  -- Day Info
  week_number INTEGER NOT NULL,
  day_number INTEGER NOT NULL, -- Day of the program (1-112 for 16 weeks)
  day_of_week INTEGER, -- 1-7 (Monday-Sunday)
  title VARCHAR(255),
  description TEXT,
  
  -- Workout Details
  is_rest_day BOOLEAN DEFAULT false,
  focus_area VARCHAR(50), -- 'upper_body', 'lower_body', 'full_body', 'cardio', 'core'
  estimated_duration_minutes INTEGER,
  estimated_calories_burn INTEGER,
  difficulty_level VARCHAR(20),
  
  -- Metadata
  order_index INTEGER,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  
  UNIQUE(program_id, day_number)
);

-- Indexes
CREATE INDEX idx_workout_days_program ON workout_days(program_id);
CREATE INDEX idx_workout_days_week ON workout_days(week_number);
CREATE INDEX idx_workout_days_order ON workout_days(order_index);
```

**Table: `workout_exercises`**
```sql
CREATE TABLE workout_exercises (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  workout_day_id UUID REFERENCES workout_days(id) ON DELETE CASCADE,
  exercise_id UUID REFERENCES exercises(id) ON DELETE CASCADE,
  
  -- Exercise Assignment
  order_index INTEGER NOT NULL,
  
  -- Prescription
  sets INTEGER,
  reps INTEGER,
  duration_seconds INTEGER,
  rest_seconds INTEGER,
  weight_recommendation VARCHAR(100), -- 'bodyweight', '5-10kg', 'moderate', etc.
  
  -- Instructions Override (if different from exercise default)
  custom_instructions TEXT,
  custom_tips TEXT,
  
  -- Metadata
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_workout_exercises_day ON workout_exercises(workout_day_id);
CREATE INDEX idx_workout_exercises_order ON workout_exercises(order_index);
```

---

#### 11.4 Workout Tracking

**Table: `workout_sessions`**
```sql
CREATE TABLE workout_sessions (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  workout_day_id UUID REFERENCES workout_days(id) ON DELETE SET NULL,
  
  -- Session Info
  started_at TIMESTAMPTZ,
  completed_at TIMESTAMPTZ,
  duration_minutes INTEGER,
  
  -- Status
  status VARCHAR(20) DEFAULT 'in_progress', -- 'not_started', 'in_progress', 'completed', 'abandoned'
  completion_percentage DECIMAL(5,2) DEFAULT 0,
  
  -- Metrics
  total_exercises INTEGER,
  exercises_completed INTEGER,
  estimated_calories_burned INTEGER,
  actual_calories_burned INTEGER,
  
  -- User Feedback
  difficulty_rating INTEGER, -- 1-5
  energy_level_before INTEGER, -- 1-5
  energy_level_after INTEGER, -- 1-5
  user_notes TEXT,
  
  -- Metadata
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_workout_sessions_user ON workout_sessions(user_id);
CREATE INDEX idx_workout_sessions_status ON workout_sessions(status);
CREATE INDEX idx_workout_sessions_completed ON workout_sessions(completed_at);
CREATE INDEX idx_workout_sessions_date ON workout_sessions(DATE(started_at));
```

**Table: `exercise_logs`**
```sql
CREATE TABLE exercise_logs (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  workout_session_id UUID REFERENCES workout_sessions(id) ON DELETE CASCADE,
  workout_exercise_id UUID REFERENCES workout_exercises(id) ON DELETE SET NULL,
  exercise_id UUID REFERENCES exercises(id) ON DELETE SET NULL,
  
  -- Performance Data
  set_number INTEGER,
  reps_completed INTEGER,
  duration_seconds INTEGER,
  weight_used DECIMAL(6,2),
  weight_unit VARCHAR(10), -- 'kg', 'lbs'
  
  -- Time Tracking
  started_at TIMESTAMPTZ,
  completed_at TIMESTAMPTZ,
  rest_time_seconds INTEGER,
  
  -- Status
  completed BOOLEAN DEFAULT false,
  skipped BOOLEAN DEFAULT false,
  modified BOOLEAN DEFAULT false,
  modification_reason TEXT,
  
  -- Metadata
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_exercise_logs_session ON exercise_logs(workout_session_id);
CREATE INDEX idx_exercise_logs_exercise ON exercise_logs(exercise_id);
```

---

#### 11.5 Progress Tracking

**Table: `body_metrics`**
```sql
CREATE TABLE body_metrics (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  
  -- Weight
  weight_kg DECIMAL(5,2),
  
  -- Body Measurements (cm)
  chest_cm DECIMAL(5,2),
  waist_cm DECIMAL(5,2),
  hips_cm DECIMAL(5,2),
  left_arm_cm DECIMAL(5,2),
  right_arm_cm DECIMAL(5,2),
  left_thigh_cm DECIMAL(5,2),
  right_thigh_cm DECIMAL(5,2),
  
  -- Body Composition (if available)
  body_fat_percentage DECIMAL(4,2),
  muscle_mass_kg DECIMAL(5,2),
  bmi DECIMAL(4,2),
  
  -- Tracking
  measurement_date DATE NOT NULL,
  notes TEXT,
  
  -- Metadata
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_body_metrics_user ON body_metrics(user_id);
CREATE INDEX idx_body_metrics_date ON body_metrics(measurement_date);
```

**Table: `body_photos`**
```sql
CREATE TABLE body_photos (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  
  -- Photo Info
  photo_type VARCHAR(20), -- 'original', 'progress', 'predicted'
  storage_path TEXT NOT NULL, -- Supabase Storage path
  thumbnail_path TEXT,
  
  -- Context
  taken_at TIMESTAMPTZ,
  program_week INTEGER,
  weight_at_time DECIMAL(5,2),
  
  -- Mirror AI Data
  is_mirror_ai_processed BOOLEAN DEFAULT false,
  predicted_photo_id UUID REFERENCES body_photos(id),
  ai_analysis JSONB, -- Body composition data from AI
  
  -- Privacy
  is_encrypted BOOLEAN DEFAULT true,
  encryption_key_id VARCHAR(255),
  
  -- Metadata
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_body_photos_user ON body_photos(user_id);
CREATE INDEX idx_body_photos_type ON body_photos(photo_type);
CREATE INDEX idx_body_photos_date ON body_photos(taken_at);
```

---

#### 11.6 Nutrition Tracking (CalAI)

**Table: `meal_logs`**
```sql
CREATE TABLE meal_logs (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  
  -- Meal Info
  meal_type VARCHAR(20), -- 'breakfast', 'lunch', 'dinner', 'snack'
  meal_name VARCHAR(255),
  meal_description TEXT,
  consumed_at TIMESTAMPTZ NOT NULL,
  
  -- Nutrition Data
  total_calories INTEGER,
  protein_g DECIMAL(6,2),
  carbs_g DECIMAL(6,2),
  fat_g DECIMAL(6,2),
  fiber_g DECIMAL(6,2),
  sugar_g DECIMAL(6,2),
  sodium_mg DECIMAL(7,2),
  
  -- AI Processing
  logged_via VARCHAR(20), -- 'photo', 'voice', 'text', 'manual'
  photo_url TEXT,
  ai_processed BOOLEAN DEFAULT false,
  ai_confidence DECIMAL(4,2), -- 0-100
  ai_identified_foods JSONB,
  user_confirmed BOOLEAN DEFAULT false,
  
  -- Metadata
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_meal_logs_user ON meal_logs(user_id);
CREATE INDEX idx_meal_logs_date ON meal_logs(DATE(consumed_at));
CREATE INDEX idx_meal_logs_type ON meal_logs(meal_type);
```

**Table: `food_items`**
```sql
CREATE TABLE food_items (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  
  -- Food Info
  name VARCHAR(255) NOT NULL,
  brand VARCHAR(255),
  description TEXT,
  
  -- Serving Size
  serving_size DECIMAL(6,2),
  serving_unit VARCHAR(50), -- 'g', 'ml', 'oz', 'cup', 'piece', etc.
  
  -- Nutrition per Serving
  calories INTEGER,
  protein_g DECIMAL(6,2),
  carbs_g DECIMAL(6,2),
  fat_g DECIMAL(6,2),
  fiber_g DECIMAL(6,2),
  sugar_g DECIMAL(6,2),
  sodium_mg DECIMAL(7,2),
  
  -- Additional Nutrients
  vitamins JSONB,
  minerals JSONB,
  
  -- Classification
  category VARCHAR(100), -- 'protein', 'vegetable', 'fruit', 'grain', 'dairy', etc.
  dietary_tags TEXT[], -- ['vegan', 'gluten_free', 'keto_friendly', etc.]
  
  -- Barcode
  barcode VARCHAR(50),
  
  -- Source
  source VARCHAR(50), -- 'usda', 'user_added', 'ai_generated', 'brand'
  verified BOOLEAN DEFAULT false,
  
  -- Metadata
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_food_items_name ON food_items(name);
CREATE INDEX idx_food_items_barcode ON food_items(barcode);
CREATE INDEX idx_food_items_category ON food_items(category);
```

**Table: `daily_nutrition_goals`**
```sql
CREATE TABLE daily_nutrition_goals (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  
  -- Daily Goals
  target_calories INTEGER,
  target_protein_g INTEGER,
  target_carbs_g INTEGER,
  target_fat_g INTEGER,
  target_fiber_g INTEGER,
  target_water_ml INTEGER DEFAULT 2000,
  
  -- Calculated From
  based_on_weight_kg DECIMAL(5,2),
  based_on_activity_level VARCHAR(50),
  based_on_goal VARCHAR(50),
  
  -- Active Period
  effective_from DATE NOT NULL,
  effective_to DATE,
  is_active BOOLEAN DEFAULT true,
  
  -- Metadata
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_nutrition_goals_user ON daily_nutrition_goals(user_id);
CREATE INDEX idx_nutrition_goals_active ON daily_nutrition_goals(is_active);
```

---

#### 11.7 AI Coach

**Table: `ai_conversations`**
```sql
CREATE TABLE ai_conversations (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  
  -- Conversation Info
  title VARCHAR(255),
  conversation_type VARCHAR(50), -- 'general', 'workout_modification', 'nutrition_advice', 'motivation'
  
  -- Status
  status VARCHAR(20) DEFAULT 'active', -- 'active', 'archived'
  last_message_at TIMESTAMPTZ,
  
  -- Context
  related_workout_session_id UUID REFERENCES workout_sessions(id),
  related_program_id UUID REFERENCES workout_programs(id),
  
  -- Metadata
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_ai_conversations_user ON ai_conversations(user_id);
CREATE INDEX idx_ai_conversations_status ON ai_conversations(status);
```

**Table: `ai_messages`**
```sql
CREATE TABLE ai_messages (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  conversation_id UUID REFERENCES ai_conversations(id) ON DELETE CASCADE,
  
  -- Message Content
  role VARCHAR(20), -- 'user', 'assistant', 'system'
  content TEXT NOT NULL,
  
  -- Attachments
  attachments JSONB, -- Photos, workout data, meal data
  
  -- AI Metadata
  ai_model VARCHAR(50),
  tokens_used INTEGER,
  processing_time_ms INTEGER,
  confidence_score DECIMAL(4,2),
  
  -- Metadata
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_ai_messages_conversation ON ai_messages(conversation_id);
CREATE INDEX idx_ai_messages_created ON ai_messages(created_at);
```

---

#### 11.8 Achievements & Gamification

**Table: `achievements`**
```sql
CREATE TABLE achievements (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  
  -- Achievement Info
  name VARCHAR(255) NOT NULL,
  description TEXT,
  category VARCHAR(50), -- 'workout', 'streak', 'progress', 'milestone'
  
  -- Criteria
  criteria_type VARCHAR(50), -- 'workout_count', 'streak_days', 'weight_loss', 'program_completion'
  criteria_value INTEGER,
  
  -- Visual
  icon_url TEXT,
  badge_color VARCHAR(20),
  rarity VARCHAR(20), -- 'common', 'rare', 'epic', 'legendary'
  
  -- Metadata
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index
CREATE INDEX idx_achievements_category ON achievements(category);
```

**Table: `user_achievements`**
```sql
CREATE TABLE user_achievements (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  achievement_id UUID REFERENCES achievements(id) ON DELETE CASCADE,
  
  -- Unlock Info
  unlocked_at TIMESTAMPTZ DEFAULT NOW(),
  progress_value INTEGER, -- Current progress towards achievement
  is_completed BOOLEAN DEFAULT false,
  
  -- Context
  related_workout_session_id UUID REFERENCES workout_sessions(id),
  
  -- Metadata
  created_at TIMESTAMPTZ DEFAULT NOW(),
  
  UNIQUE(user_id, achievement_id)
);

-- Indexes
CREATE INDEX idx_user_achievements_user ON user_achievements(user_id);
CREATE INDEX idx_user_achievements_unlocked ON user_achievements(unlocked_at);
```

---

#### 11.9 Subscriptions

**Table: `subscriptions`**
```sql
CREATE TABLE subscriptions (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  
  -- Subscription Details
  tier VARCHAR(20) DEFAULT 'free', -- 'free', 'pro'
  status VARCHAR(20) DEFAULT 'active', -- 'active', 'trialing', 'past_due', 'canceled', 'expired'
  
  -- Billing
  billing_cycle VARCHAR(20), -- 'monthly', 'annual'
  price_paid DECIMAL(10,2),
  currency VARCHAR(3) DEFAULT 'USD',
  
  -- Payment Provider
  payment_provider VARCHAR(50), -- 'stripe', 'apple', 'google'
  external_subscription_id VARCHAR(255),
  external_customer_id VARCHAR(255),
  
  -- Dates
  trial_start_date TIMESTAMPTZ,
  trial_end_date TIMESTAMPTZ,
  current_period_start TIMESTAMPTZ,
  current_period_end TIMESTAMPTZ,
  canceled_at TIMESTAMPTZ,
  ended_at TIMESTAMPTZ,
  
  -- Features Access
  ai_coach_enabled BOOLEAN DEFAULT false,
  mirror_ai_enabled BOOLEAN DEFAULT false,
  calai_enabled BOOLEAN DEFAULT false,
  offline_downloads_enabled BOOLEAN DEFAULT false,
  
  -- Metadata
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_subscriptions_user ON subscriptions(user_id);
CREATE INDEX idx_subscriptions_status ON subscriptions(status);
CREATE INDEX idx_subscriptions_external ON subscriptions(external_subscription_id);
```

---

#### 11.10 Analytics & App Data

**Table: `user_activity_logs`**
```sql
CREATE TABLE user_activity_logs (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  
  -- Activity Info
  activity_type VARCHAR(50), -- 'login', 'workout_start', 'workout_complete', 'meal_log', 'ai_chat', etc.
  screen_name VARCHAR(100),
  action VARCHAR(100),
  
  -- Context
  metadata JSONB,
  
  -- Session
  session_id UUID,
  
  -- Timestamp
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_activity_logs_user ON user_activity_logs(user_id);
CREATE INDEX idx_activity_logs_type ON user_activity_logs(activity_type);
CREATE INDEX idx_activity_logs_date ON user_activity_logs(DATE(created_at));
```

**Table: `app_settings`**
```sql
CREATE TABLE app_settings (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  
  -- Setting Info
  key VARCHAR(100) UNIQUE NOT NULL,
  value JSONB,
  description TEXT,
  
  -- Metadata
  updated_by UUID REFERENCES auth.users(id),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index
CREATE INDEX idx_app_settings_key ON app_settings(key);
```

---

### Database Functions & Triggers

```sql
-- Function: Update updated_at timestamp
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply to all tables with updated_at
CREATE TRIGGER update_user_profiles_updated_at
  BEFORE UPDATE ON user_profiles
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- Repeat for other tables...

-- Function: Calculate workout completion percentage
CREATE OR REPLACE FUNCTION calculate_workout_session_completion()
RETURNS TRIGGER AS $$
BEGIN
  UPDATE workout_sessions 
  SET 
    completion_percentage = (
      SELECT (COUNT(*) FILTER (WHERE completed = true)::DECIMAL / NULLIF(COUNT(*), 0)) * 100
      FROM exercise_logs 
      WHERE workout_session_id = NEW.workout_session_id
    ),
    exercises_completed = (
      SELECT COUNT(DISTINCT exercise_id)
      FROM exercise_logs
      WHERE workout_session_id = NEW.workout_session_id 
        AND completed = true
    )
  WHERE id = NEW.workout_session_id;
  
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_workout_completion
  AFTER INSERT OR UPDATE ON exercise_logs
  FOR EACH ROW EXECUTE FUNCTION calculate_workout_session_completion();
```

---

### Row Level Security (RLS) Policies

```sql
-- Enable RLS on all user-specific tables
ALTER TABLE user_profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE workout_programs ENABLE ROW LEVEL SECURITY;
ALTER TABLE workout_sessions ENABLE ROW LEVEL SECURITY;
ALTER TABLE body_metrics ENABLE ROW LEVEL SECURITY;
ALTER TABLE body_photos ENABLE ROW LEVEL SECURITY;
ALTER TABLE meal_logs ENABLE ROW LEVEL SECURITY;
ALTER TABLE ai_conversations ENABLE ROW LEVEL SECURITY;
ALTER TABLE subscriptions ENABLE ROW LEVEL SECURITY;

-- Example Policy: Users can only access their own data
CREATE POLICY "Users can view own profile"
  ON user_profiles FOR SELECT
  USING (auth.uid() = id);

CREATE POLICY "Users can update own profile"
  ON user_profiles FOR UPDATE
  USING (auth.uid() = id);

-- Repeat similar policies for other tables...

-- Public read access for exercise library
ALTER TABLE exercises ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Anyone can view exercises"
  ON exercises FOR SELECT
  TO authenticated
  USING (true);
```

---

## 12. App Folder Structure (React Native + Expo)

```
fit-ai-app/
│
├── app/                                    # Expo Router app directory
│   ├── (auth)/                            # Auth group (no bottom tabs)
│   │   ├── _layout.tsx                    # Auth layout
│   │   ├── welcome.tsx                    # Welcome screen
│   │   ├── login.tsx                      # Login screen
│   │   ├── register.tsx                   # Registration screen
│   │   └── forgot-password.tsx
│   │
│   ├── (onboarding)/                      # Onboarding flow
│   │   ├── _layout.tsx
│   │   ├── question-[step].tsx            # Dynamic route for questions
│   │   ├── mirror-ai.tsx                  # Mirror AI photo capture
│   │   └── program-preview.tsx            # Show generated program
│   │
│   ├── (tabs)/                            # Main app (with bottom tabs)
│   │   ├── _layout.tsx                    # Tabs layout
│   │   ├── index.tsx                      # Home/Dashboard
│   │   ├── workouts/
│   │   │   ├── index.tsx                  # Workouts list
│   │   │   ├── [id].tsx                   # Workout detail
│   │   │   └── execute/
│   │   │       └── [sessionId].tsx        # Workout execution screen
│   │   ├── progress/
│   │   │   ├── index.tsx                  # Progress overview
│   │   │   ├── history.tsx                # Workout history
│   │   │   ├── metrics.tsx                # Body metrics
│   │   │   └── achievements.tsx           # Achievements
│   │   └── profile/
│   │       ├── index.tsx                  # Profile overview
│   │       ├── settings.tsx               # Settings
│   │       ├── subscription.tsx           # Subscription management
│   │       └── edit-profile.tsx
│   │
│   ├── (pro)/                             # PRO features (protected)
│   │   ├── _layout.tsx                    # Pro layout with paywall
│   │   ├── ai-coach/
│   │   │   ├── index.tsx                  # Conversations list
│   │   │   └── [conversationId].tsx       # Chat screen
│   │   ├── mirror-ai/
│   │   │   ├── index.tsx                  # Mirror AI dashboard
│   │   │   ├── capture.tsx                # Take photo
│   │   │   └── timeline.tsx               # Transformation timeline
│   │   └── calai/
│   │       ├── index.tsx                  # CalAI dashboard
│   │       ├── log-meal.tsx               # Meal logging
│   │       └── nutrition-stats.tsx        # Nutrition analytics
│   │
│   ├── (modals)/                          # Modal screens
│   │   ├── exercise-detail.tsx
│   │   ├── alternative-exercises.tsx
│   │   └── achievement-unlocked.tsx
│   │
│   ├── _layout.tsx                        # Root layout
│   └── +not-found.tsx                     # 404 screen
│
├── src/
│   ├── components/                        # Reusable components
│   │   ├── ui/                           # UI primitives
│   │   │   ├── Button.tsx
│   │   │   ├── Card.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Modal.tsx
│   │   │   ├── Avatar.tsx
│   │   │   ├── Badge.tsx
│   │   │   ├── ProgressBar.tsx
│   │   │   ├── ProgressRing.tsx
│   │   │   └── LoadingSpinner.tsx
│   │   │
│   │   ├── workout/                      # Workout-specific components
│   │   │   ├── ExerciseCard.tsx
│   │   │   ├── ExerciseVideo.tsx
│   │   │   ├── SetTracker.tsx
│   │   │   ├── RestTimer.tsx
│   │   │   ├── WorkoutTimer.tsx
│   │   │   ├── WorkoutProgressBar.tsx
│   │   │   └── DifficultyIndicator.tsx
│   │   │
│   │   ├── progress/                     # Progress components
│   │   │   ├── WeightChart.tsx
│   │   │   ├── WorkoutCalendar.tsx
│   │   │   ├── StatsCard.tsx
│   │   │   ├── AchievementBadge.tsx
│   │   │   └── StreakIndicator.tsx
│   │   │
│   │   ├── nutrition/                    # Nutrition components
│   │   │   ├── MealCard.tsx
│   │   │   ├── MacroChart.tsx
│   │   │   ├── CalorieRing.tsx
│   │   │   └── FoodSearchBar.tsx
│   │   │
│   │   ├── ai/                          # AI-related components
│   │   │   ├── ChatMessage.tsx
│   │   │   ├── ChatInput.tsx
│   │   │   ├── MirrorComparison.tsx
│   │   │   └── AIThinkingIndicator.tsx
│   │   │
│   │   ├── onboarding/                  # Onboarding components
│   │   │   ├── QuestionCard.tsx
│   │   │   ├── OnboardingProgress.tsx
│   │   │   └── PhotoGuidelines.tsx
│   │   │
│   │   └── common/                      # Common components
│   │       ├── Header.tsx
│   │       ├── BottomSheet.tsx
│   │       ├── EmptyState.tsx
│   │       └── ErrorBoundary.tsx
│   │
│   ├── services/                         # External services & APIs
│   │   ├── supabase/
│   │   │   ├── client.ts                # Supabase client setup
│   │   │   ├── auth.ts                  # Auth functions
│   │   │   ├── storage.ts               # Storage functions
│   │   │   └── database.ts              # Database helpers
│   │   │
│   │   ├── api/                         # API integrations
│   │   │   ├── deepseek.ts              # DeepSeek AI integration
│   │   │   ├── mirrorAI.ts              # Mirror AI service
│   │   │   ├── calAI.ts                 # CalAI service
│   │   │   └── payments.ts              # Payment processing
│   │   │
│   │   └── native/                      # Native modules
│   │       ├── camera.ts
│   │       ├── notifications.ts
│   │       └── storage.ts
│   │
│   ├── hooks/                           # Custom React hooks
│   │   ├── useAuth.ts
│   │   ├── useWorkout.ts
│   │   ├── useTimer.ts
│   │   ├── useSubscription.ts
│   │   ├── useProgress.ts
│   │   ├── useNutrition.ts
│   │   ├── useAICoach.ts
│   │   ├── useMirrorAI.ts
│   │   └── useSupabase.ts
│   │
│   ├── store/                           # State management (Zustand/Redux)
│   │   ├── index.ts
│   │   ├── slices/
│   │   │   ├── authSlice.ts
│   │   │   ├── workoutSlice.ts
│   │   │   ├── programSlice.ts
│   │   │   ├── progressSlice.ts
│   │   │   ├── nutritionSlice.ts
│   │   │   └── uiSlice.ts
│   │   └── middleware/
│   │       ├── logger.ts
│   │       └── persistence.ts
│   │
│   ├── utils/                           # Utility functions
│   │   ├── calculations/
│   │   │   ├── calories.ts              # Calorie calculations
│   │   │   ├── bmi.ts                   # BMI calculations
│   │   │   ├── macros.ts                # Macro calculations
│   │   │   └── metrics.ts               # Unit conversions
│   │   │
│   │   ├── formatters/
│   │   │   ├── date.ts
│   │   │   ├── time.ts
│   │   │   ├── number.ts
│   │   │   └── weight.ts
│   │   │
│   │   ├── validators/
│   │   │   ├── email.ts
│   │   │   ├── password.ts
│   │   │   └── input.ts
│   │   │
│   │   └── helpers/
│   │       ├── array.ts
│   │       ├── string.ts
│   │       ├── async.ts
│   │       └── platform.ts
│   │
│   ├── constants/                       # App constants
│   │   ├── theme.ts                     # Theme/styling constants
│   │   ├── config.ts                    # App configuration
│   │   ├── api.ts                       # API endpoints
│   │   ├── workout.ts                   # Workout constants
│   │   └── nutrition.ts                 # Nutrition constants
│   │
│   ├── types/                           # TypeScript types
│   │   ├── index.ts
│   │   ├── database.ts                  # Database types (generated)
│   │   ├── workout.ts
│   │   ├── user.ts
│   │   ├── nutrition.ts
│   │   ├── ai.ts
│   │   └── navigation.ts
│   │
│   └── lib/                             # Third-party library configs
│       ├── react-native-paper.ts        # Paper theme config
│       ├── analytics.ts                 # Analytics setup
│       └── error-tracking.ts            # Error tracking (Sentry)
│
├── assets/                              # Static assets
│   ├── images/
│   │   ├── logo.png
│   │   ├── welcome-bg.png
│   │   └── placeholders/
│   ├── videos/
│   │   └── exercises/                   # Exercise demo videos
│   ├── animations/                      # Lottie animations
│   │   ├── loading.json
│   │   └── success.json
│   ├── fonts/
│   └── icons/
│
├── scripts/                             # Build/deployment scripts
│   ├── generate-types.ts                # Generate DB types from Supabase
│   ├── seed-exercises.ts                # Seed exercise database
│   └── migrate.ts                       # Database migration runner
│
├── docs/                                # Documentation
│   ├── CONTEXT.md                       # This file
│   ├── API.md                           # API documentation
│   └── CONTRIBUTING.md
│
├── .env.example                         # Environment variables template
├── .env.local                          # Local environment variables
├── .gitignore
├── app.json                            # Expo configuration
├── package.json
├── tsconfig.json
├── babel.config.js
├── metro.config.js
└── README.md
```

---

### Key Folder Structure Principles

1. **Expo Router File-Based Routing:**
   - Route groups in parentheses: `(auth)`, `(tabs)`, `(pro)`
   - Dynamic routes: `[id].tsx`, `[step].tsx`
   - Layout files: `_layout.tsx`

2. **Feature-Based Organization:**
   - Components grouped by feature/domain
   - Co-located related files

3. **Separation of Concerns:**
   - `/app` for routing and screens
   - `/src` for business logic, components, and utilities
   - `/assets` for static resources

4. **Type Safety:**
   - TypeScript types mirroring database schema
   - Auto-generated types from Supabase

5. **Scalability:**
   - Modular structure for easy feature additions
   - Clear separation between free and PRO features
   - Reusable component library

---

### Environment Variables (.env.example)

```bash
# Supabase
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# DeepSeek AI
EXPO_PUBLIC_DEEPSEEK_API_KEY=your-deepseek-key
EXPO_PUBLIC_DEEPSEEK_API_URL=https://api.deepseek.com

# Payments (Stripe/RevenueCat)
EXPO_PUBLIC_STRIPE_PUBLISHABLE_KEY=your-stripe-key
STRIPE_SECRET_KEY=your-stripe-secret

# Analytics
EXPO_PUBLIC_ANALYTICS_ID=your-analytics-id

# App Config
EXPO_PUBLIC_APP_ENV=development
EXPO_PUBLIC_API_TIMEOUT=30000
```

---

**Document Version:** 1.1  
**Last Updated:** October 25, 2025  
**Status:** Complete Specification with Database Schema & Folder Structure
