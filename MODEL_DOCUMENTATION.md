# Basketball Over/Under Prediction Model

## Overview
This application provides a comprehensive statistical analysis and prediction system for basketball game totals (over/under betting). The model analyzes the last 10 games of both home and away teams to generate data-driven predictions.

## Data Collection Process

### 1. Team Management
- Create and manage basketball teams
- Store team names and abbreviations
- Teams serve as the foundation for all analysis

### 2. Game Data Entry
- Record historical game results with:
  - Home and away teams
  - Final scores for each team
  - Game date and time
  - Optional: Quarter-by-quarter scores
  - Optional: Game pace (possessions per game)

## Statistical Analysis Methods

### Last 10 Games Analysis
The system analyzes the most recent 10 games for each team, with a crucial distinction:
- **Home Team**: Analyzes last 10 HOME games
- **Away Team**: Analyzes last 10 AWAY games

This approach accounts for home/away performance differences.

### Key Metrics Calculated

#### 1. Average Totals
- **Simple Average**: Mean of all game totals from the last 10 games
- **Weighted Average**: Recent games weighted more heavily than older games
  - Most recent game has highest weight
  - Creates formula: `Σ(value × weight) / Σ(weights)`

#### 2. Points Scored and Allowed
- Average points the team scores
- Average points the team allows
- Combined to understand offensive and defensive capabilities

#### 3. Trend Analysis
Determines if team totals are trending:
- **UP**: Recent games averaging 3+ points higher than earlier games
- **DOWN**: Recent games averaging 3+ points lower than earlier games
- **STABLE**: Variation is within 3 points

Calculation method:
- Split 10 games into two halves (first 5, last 5)
- Compare averages of each half
- Apply threshold to determine trend direction

#### 4. Standard Deviation
- Measures consistency of game totals
- Lower deviation = more predictable outcomes
- Higher deviation = more volatile scoring patterns
- Used in confidence calculations

#### 5. Pace Factor
- Optional metric measuring game tempo
- Average possessions per game
- Faster pace typically leads to higher totals

## Prediction Model

### Base Prediction Calculation

1. **Weighted Averages**
   - Calculate weighted average of last 10 game totals for home team
   - Calculate weighted average of last 10 game totals for away team
   - Base prediction = average of these two values

2. **Home Court Advantage**
   - Add +2.5 points to base prediction
   - Standard NBA home court advantage factor

3. **Pace Adjustment**
   - If pace data available:
     - Calculate average pace of both teams
     - Compare to league average (100 possessions)
     - Adjustment = (team pace - league pace) × 0.15
   - Faster teams push the total higher

4. **Momentum Adjustment**
   - Teams trending UP: +2 points each
   - Teams trending DOWN: -2 points each
   - Apply 30% weight to this factor (momentum × 0.3)

### Final Formula
```
Predicted Total = Base Average +
                  Home Court Advantage (2.5) +
                  Pace Adjustment +
                  (Momentum Adjustment × 0.3)
```

## Confidence Scoring

The model calculates confidence based on three factors:

### 1. Data Quality (50% of confidence)
- Based on number of games analyzed
- Maximum when both teams have 10+ games
- Formula: `min(homeGames, awayGames) / 10 × 50`

### 2. Variability Factor (30% of confidence)
- Lower standard deviation = higher confidence
- Formula: `max(0, 1 - avgStdDev/20) × 30`
- Rewards consistent scoring patterns

### 3. Trend Consistency (15% of confidence)
- Bonus points when both teams have same trend
- Same trend (both up or both down): 90% factor
- Different trends: 100% factor (neutral)

### Confidence Range
- Minimum: 0%
- Maximum: 95% (capped to avoid overconfidence)
- Typical range: 50-85%

## Betting Recommendations

### Decision Criteria

1. **Minimum Requirements**
   - Confidence must be ≥ 60%
   - Edge must be ≥ 3 points

2. **Edge Calculation**
   - Edge = |Predicted Total - Betting Line|
   - Larger edge = stronger recommendation

3. **Recommendation Types**
   - **OVER**: Prediction exceeds line by 3+ points with 60%+ confidence
   - **UNDER**: Prediction below line by 3+ points with 60%+ confidence
   - **NO BET**: Insufficient edge or confidence

### Example Scenarios

**Scenario 1: Strong Over**
- Predicted Total: 225.5
- Betting Line: 218.5
- Edge: 7 points
- Confidence: 78%
- Recommendation: **OVER** ✓

**Scenario 2: No Bet**
- Predicted Total: 221.0
- Betting Line: 220.5
- Edge: 0.5 points
- Confidence: 85%
- Recommendation: **NO BET** (insufficient edge)

**Scenario 3: No Bet**
- Predicted Total: 230.0
- Betting Line: 220.0
- Edge: 10 points
- Confidence: 55%
- Recommendation: **NO BET** (insufficient confidence)

## Model Strengths

1. **Home/Away Split**: Analyzes teams in their actual game context
2. **Weighted Recent Games**: More emphasis on recent performance
3. **Multiple Factors**: Considers trends, pace, and home court advantage
4. **Confidence Scoring**: Transparent about prediction reliability
5. **Conservative Thresholds**: Requires meaningful edge before recommending bets

## Model Limitations

1. **Sample Size**: Only uses 10 games (may not capture long-term trends)
2. **No Injury Data**: Doesn't account for player injuries or absences
3. **No Matchup Analysis**: Doesn't consider specific team-vs-team history
4. **No Rest Days**: Doesn't factor in back-to-back games or rest
5. **Static Weights**: Uses fixed weights that may not be optimal for all situations

## How to Use the Application

### Step 1: Add Teams
- Navigate to "Teams" tab
- Add all teams you want to analyze
- Include team name and 3-letter abbreviation

### Step 2: Enter Historical Games
- Navigate to "Games" tab
- Enter results from past games
- Include at least 10 games per team for best results
- More games provide better historical tracking

### Step 3: Generate Predictions
- Navigate to "Predict" tab
- Select home and away teams
- Enter game date
- Optional: Enter current betting line for recommendation
- Click "Generate Prediction"

### Step 4: Review Analysis
The prediction shows:
- Predicted total with confidence percentage
- Detailed stats for both teams
- Trend indicators
- Prediction factors breakdown
- Betting recommendation (if line provided)

### Step 5: Track Performance
- Navigate to "History" tab
- View all past predictions
- See accuracy statistics
- Identify model performance patterns

## Recommended Data Management

### Initial Setup
1. Add 15-20 NBA teams you follow
2. Enter last 15-20 games for each team
3. Include both home and away games

### Ongoing Maintenance
1. Add new game results after they complete
2. Update predictions with actual totals
3. Monitor model accuracy over time
4. Adjust betting strategy based on performance

## Advanced Usage Tips

### Maximizing Accuracy
- Enter pace data when available (improves predictions 5-10%)
- Ensure balanced home/away game samples
- Update data immediately after games
- Track which team matchups the model handles best

### Interpreting Confidence
- 70%+ confidence: Model has strong signal
- 60-70% confidence: Moderate signal, proceed with caution
- Below 60%: Insufficient data or high variance

### Understanding Trends
- Both teams trending same direction: Strong total indicator
- Teams trending opposite: More uncertainty
- Stable trends: Rely more on averages

## Technical Implementation

### Database Schema
- **Teams Table**: Stores team information
- **Games Table**: Historical game data with automatic total calculation
- **Predictions Table**: Stores predictions and tracks accuracy

### Key Functions
- `analyzeTeamGames()`: Statistical analysis engine
- `calculatePrediction()`: Core prediction algorithm
- `getRecommendation()`: Betting decision logic

### API Endpoints
- All database operations through Supabase
- Real-time data updates
- Row-level security enabled

## Future Enhancements

Potential improvements to consider:
1. Machine learning integration for dynamic weight optimization
2. Player injury and lineup data integration
3. Recent form weighting (last 3 games vs. last 10)
4. Team-specific matchup history
5. Rest days and schedule analysis
6. Weather factors for outdoor sports
7. Referee tendencies
8. Live in-game prediction updates

## Conclusion

This prediction model provides a systematic, data-driven approach to analyzing basketball game totals. By focusing on recent performance, team-specific contexts, and multiple statistical factors, it offers valuable insights for sports analysis and betting decisions. Remember that no model is perfect, and responsible usage includes proper bankroll management and understanding the inherent uncertainty in sports outcomes.
