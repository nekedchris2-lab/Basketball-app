# Quick Start Guide

## Basketball Over/Under Prediction System

### Setup Instructions

1. **Configure Environment Variables**
   - Open `.env` file
   - Add your Supabase credentials:
     ```
     VITE_SUPABASE_URL=your_actual_supabase_url
     VITE_SUPABASE_ANON_KEY=your_actual_anon_key
     ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Database is Already Set Up**
   - Tables created: teams, games, predictions
   - Row-level security enabled
   - Indexes optimized for queries

### Basic Workflow

#### Step 1: Add Teams (2 minutes)
Go to **Teams** tab and add a few teams:
```
Name: Los Angeles Lakers
Abbreviation: LAL

Name: Boston Celtics
Abbreviation: BOS

Name: Golden State Warriors
Abbreviation: GSW
```

#### Step 2: Enter Game Data (5 minutes)
Go to **Games** tab and add historical games:

**Example Entry:**
- Home Team: LAL
- Away Team: BOS
- Date: Recent date
- Home Score: 115
- Away Score: 110
- Pace: 102.5 (optional)

**Tip**: Add at least 10 games per team for accurate predictions.

#### Step 3: Generate Prediction (30 seconds)
Go to **Predict** tab:
1. Select home team
2. Select away team
3. Enter game date
4. (Optional) Enter betting line
5. Click "Generate Prediction"

#### Step 4: View Results
The system shows:
- Predicted total score
- Confidence percentage
- Team statistics and trends
- Betting recommendation (if line entered)

### Example Prediction Output

```
Predicted Total: 223.5
Confidence: 76.8%

OVER Recommendation
Model predicts 223.5 vs line of 218.5
5.0 point edge with 76.8% confidence

Home Team (LAL):
- Games Analyzed: 10
- Avg Total: 225.3
- Avg Points Scored: 118.2
- Trend: UP ↗

Away Team (BOS):
- Games Analyzed: 10
- Avg Total: 221.8
- Avg Points Scored: 112.5
- Trend: STABLE →
```

### Understanding the Model

**What it analyzes:**
- Last 10 home games for home team
- Last 10 away games for away team
- Scoring trends and patterns
- Game pace and tempo
- Statistical consistency

**Prediction factors:**
- Home court advantage: +2.5 points
- Pace adjustments: Based on team tempo
- Momentum: Recent performance trends
- Weighted averages: Recent games matter more

**Confidence based on:**
- Amount of data available
- Scoring consistency
- Trend alignment

### Tips for Best Results

1. **Data Quality Matters**
   - Enter at least 10-15 games per team
   - Include recent games
   - Add pace data when possible

2. **Interpreting Confidence**
   - 70%+ = Strong prediction
   - 60-70% = Moderate confidence
   - Below 60% = Need more data

3. **Betting Recommendations**
   - Only shows OVER/UNDER if:
     - Confidence ≥ 60%
     - Edge ≥ 3 points
   - Otherwise shows "NO BET"

4. **Track Performance**
   - Check **History** tab regularly
   - Monitor accuracy percentage
   - Identify which matchups work best

### Sample Data Set (For Testing)

You can use this sample data to test the system:

**Lakers vs Celtics Recent Games:**

Lakers Home Games (last 10):
- vs PHX: 118-115 (Total: 233)
- vs DEN: 125-120 (Total: 245)
- vs MIA: 110-105 (Total: 215)
- Continue with 7 more...

Celtics Away Games (last 10):
- @ BRK: 108-104 (Total: 212)
- @ MIL: 115-111 (Total: 226)
- @ CHI: 102-99 (Total: 201)
- Continue with 7 more...

### Common Questions

**Q: How many games should I enter?**
A: Minimum 10 per team. 15-20 is ideal for better accuracy.

**Q: Should I update after every game?**
A: Yes, keeping data current improves predictions.

**Q: What if confidence is low?**
A: Add more historical games or wait for more data.

**Q: Can I use this for live betting?**
A: The model is designed for pre-game analysis, not live betting.

**Q: How accurate is the model?**
A: Check the History tab for your personal accuracy rate. Typically 65-75% within 5 points.

### Next Steps

1. Add your favorite teams
2. Enter recent game results
3. Generate your first prediction
4. Track results in History tab
5. Refine your approach based on accuracy

### Support

For detailed model explanation, see `MODEL_DOCUMENTATION.md`

### Mathematical Background

**Weighted Average Formula:**
```
Σ(game_total × game_weight) / Σ(weights)
```

**Prediction Formula:**
```
Predicted Total =
  (Home Weighted Avg + Away Weighted Avg) / 2 +
  Home Court Advantage (2.5) +
  Pace Adjustment +
  Momentum Factor (0.3)
```

**Trend Detection:**
```
Recent Half Avg - Older Half Avg
If difference > 3: UP
If difference < -3: DOWN
Else: STABLE
```

Enjoy using the Basketball Analytics system!
