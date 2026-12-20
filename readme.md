# Consistify  —  A Community-Driven Habit Tracker
 
**A social, analytics-driven habit tracker built with Django. Track habits with friends, stay accountable, and compete on consistency, backed by streaks, a consistency score, and visual insights.**
 
<div align="center">
 
[Features](https://github.com/ehtesam75/Consistify#-features) • [Habit Types](https://github.com/ehtesam75/Consistify#-habit-types) • [Analytics](https://github.com/ehtesam75/Consistify#-analytics--insights) • [Consistency Score](https://github.com/ehtesam75/Consistify#-consistency-score) • [Friends](https://github.com/ehtesam75/Consistify#-friends--progress-sharing)
 
</div>
 
## 🚀 Overview
 
Consistify is a **social habit-tracking platform**. Instead of tracking habits alone, you share progress with friends, hold each other accountable, and compete on consistency.
 
Behind that sits flexible habit management and detailed progress analytics:
 
- Customizable schedules, priorities, categories, and quantity-based tracking
- Plan changes never rewrite your history, so past progress always stays accurate
- Every habit is recorded as a **single percentage**, so streaks, scores, and rankings all come from one consistent model

## ✨ Features

| Area | What you get |
|------|--------------|
| **Authentication** | User registration and login, with habits kept private to each user |
| **Habit Management** | Multiple habits with Binary, Partial, or Quantitative tracking |
| **Unified Tracking** | One `completion_percentage` field drives every metric |
| **Analytics** | Consistency Score, completion rate, streaks, best day, trends, missed vs completed, finalized-day reporting |
| **Habit Detail Page** | Completion history, streaks, average daily value, consistency score, trend charts |
| **Global Dashboard** | Overview of all habits, best and weakest performers, overall discipline summary |
| **Friends** | Friend requests, friend analytics, friends-only leaderboard, opt-in progress sharing |
| **UI/UX** | Responsive design, dark mode, dashboard-style interface, drag-and-drop ordering, charts |

## 🧩 Habit Types

| Type | How you track it | Stored as |
|------|------------------|-----------|
| **Binary** | Done / Not Done | Done → 100%, Not Done → 0% |
| **Partial** | Slider from 0-100%, with optional numeric input | The chosen percentage |
| **Quantitative** | A measurable goal, such as water intake or study hours | `current value / target value` as a percentage |

## 📈 Analytics & Insights

### 🔍 In-Depth Performance Analysis
 
Understand exactly where you are winning and where you are slipping:
 
- **By category:** see which habit categories you are improving in and which are failing, with category rankings
- **By habit:** spot your top-performing habits and the ones that need attention
- **Over time:** track performance across weeks, months, and years, with completion trends and weekly and monthly reports
- **Habit comparison:** compare the performance of different habits side by side
- **Most improved and most declined** habits at a glance
- **Biggest score boosters and drags:** see which habits lift or pull down your overall score
- Best-day tracking and missed vs completed analysis

### 🗓️ Finalized-Day Analytics

- Analytics use completed days through yesterday, so an unfinished day never skews your scores
- The Today page stays fully live, and today's progress counts in analytics once the day ends
- Applies everywhere: Consistency Score, completion rate, charts, reports, and leaderboards
- Rolls over automatically at local midnight

### 📊 Average Scheduled-Session Progress

One shared, priority-weighted average across **every scheduled session** powers all completion rates: habit progress evaluation, performance reports, and global statistics.

| Priority | Weight |
|----------|:------:|
| High | 1.3 |
| Medium | 1.0 |
| Low | 0.8 |

- Each session contributes its partial completion percentage, multiplied by its priority weight.
- Missing scheduled sessions count as 0% once their day is finalized.
- **Schedule, priority, and category settings are effective-dated.** Plan edits take effect the next day, so a later change can never rewrite historical due dates or report weights.

## 🧠 Consistency Score

```
Score = 0.35·Q + 0.20·F + E × (0.30·R + 0.15·M)
```

| Component | Weight | What it measures |
|-----------|:------:|------------------|
| **Q** - Completion quality | 35% | How much scheduled work was completed, counting partial progress. The longest-window signal. |
| **F** - Full completion | 20% | How often sessions hit exactly 100%. Stops partial-credit gaming. |
| **R** - Consistency rhythm | 30% × E | Reliability and continuity over the last 7 scheduled sessions (a *level* signal) |
| **M** - Recent momentum | 15% × E | Whether recent performance is improving, declining, or stable (a *trend* signal) |
| **E** - Evidence factor | scales R and M | How much consistency has been *demonstrated* so far, based on session count |

New habits build their score gradually as sessions accumulate, so a single session can't max out the score.

## 👥 Friends & Progress Sharing

- Search for users, send and manage friend requests, and view accepted friends' profile analytics.
- Compare scores on a **friends-only leaderboard** for the last 30 days or all tracked history.
- **Progress Sharing is a separate, mutual opt-in between accepted friends.** One friend sends a sharing request and the other accepts. While sharing is active, each can see the other's *yesterday-only* scheduled check-ins. These show habit name, completion status/percentage, and quantitative value, target, and unit where applicable, but not habit descriptions or a browsable check-in history. Either person can stop sharing, and removing the friendship ends sharing too.
