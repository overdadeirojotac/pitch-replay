# Quantitative analysis metrics — specification v1.1

This document defines the first event and aggregation contract for the quantitative-analysis extension. It is a specification, not a claim that these events are already detected automatically.

## 1. General principles

- Produce collective totals by team and individual totals by player.
- Every event should retain: match, period, timestamp, team, player/actor, optional receiver/opponent, event type, outcome, start coordinates, end coordinates, tracking IDs, detection method, and confidence/review status.
- Use pitch coordinates in metres and the calibrated pitch dimensions from the tracking clip.
- Divide the pitch length into defensive, middle, and attacking thirds relative to the team's direction of attack in that period.
- Exclude frames/events when the relevant area is outside the known camera-view polygon, tracking is unobserved, or pitch mapping is unusable. Unknown must remain unknown, not be silently counted as zero.
- Keep automated suggestions reviewable. Event recognition and named-player identity are not currently supplied reliably by Pitch Replay.
- Avoid double counting: subtypes such as key passes, through-line-breaking passes, and crosses are tags on pass attempts, not extra passes.

## 2. Collective metrics

### 2.1 Final-third entries created and conceded

**Created entry:** one controlled possession entry into the attacking third, either by a player carrying the ball across the boundary or by a completed pass received under control beyond that boundary.

**Conceded entry:** the corresponding opponent entry into the team's defensive third. A created entry for one team must match one conceded entry for the opponent.

Count one event per entry episode. A new entry may be counted after the team has first moved the controlled ball back out of the attacking third and then re-enters. Uncontrolled deflections or clearances that do not establish possession do not count.

Record the player who carries the ball across the boundary or makes the pass that produces the controlled reception. For a pass entry, also retain the receiver. Do not count both passer and receiver as separate entries.

### 2.2 Ball losses and recoveries by third

- **Loss:** the team had controlled possession and the opponent obtains control, or the team loses the ball out of play through its action. Record the location of the loss.
- **Recovery:** a player/team obtains controlled possession from the opponent, a loose ball, an interception, or a tackle. Record the location where control is established.
- Report losses and recoveries separately in the defensive, middle, and attacking thirds.
- A tackle attempt that does not result in team control is not a recovery.
- Distinguish opponent-controlled turnover from ball-out loss in the event detail, even if both contribute to the loss total.

### 2.3 Shooting

Count deliberate attempts to score. Report:
- Total shots.
- Shots on target: goals and attempts that would enter the goal but are saved/deflected by the goalkeeper or stopped by a defender on the goal line.
- Off-target shots: attempts that miss the goal, including woodwork when the attempt does not result in a goal.
- Blocked shots: attempts blocked by an outfield defender before reaching the goal.

Reconciliation: total shots = on-target + off-target + blocked. A goal is also a shot on target. Own goals should be stored separately and not credited as a shooter's goal unless the competition's event convention explicitly requires it.

### 2.4 Passing

Report:
- Pass attempts (total passes).
- Completed passes.
- Pass accuracy = completed passes / pass attempts × 100. If there are no attempts, report null, not 0%.
- Key passes: completed passes that directly create a shot attempt by a teammate.
- Line-breaking/penetrative passes (the agreed label is **passes de ruptura**): passes that find a teammate beyond at least one opponent defensive line, with the teammate controlling or intentionally playing the ball. The event must be assessed against opponent positions/lines at the moment of the pass; it is not merely a forward pass or a pass that travels a fixed distance.
- Crosses: passes played from a wide channel toward the penalty area/central scoring area. Record attempt and completion separately where possible.

Key passes, passes de ruptura, and crosses are overlapping classifications within pass attempts. Do not add them to total passes as separate events. A pass can carry more than one tag.

### 2.5 Possession

Possession is the share of valid controlled-ball time for each team over all time in which possession can be assigned reliably. Exclude stoppages and periods of indeterminate control from the denominator. Report each team's percentage and the measured-time denominator.

### 2.6 1v1 duels

Record genuine direct individual confrontations, not every close marking or pressure action.

**Offensive 1v1:** an attacker in controlled possession directly attempts to beat an opponent.
- Attempted, won, lost, and success percentage (won / attempted × 100).
- Won when the attacker beats the defender and retains control or creates a clear immediate advantage.
- Lost when the defender wins control, the attacker loses the ball, or the action ends without the attacker achieving the intended advantage.

**Defensive 1v1:** a defender directly confronts the ball carrier.
- Attempted, won, lost, and success percentage (won / attempted × 100).
- Won when the defender takes control, prevents the attacker from progressing and forces a retreat/recycle, or forces the ball out.
- Lost when the attacker beats the defender and creates a clear immediate advantage.

Link the offensive and defensive records to the same duel ID so the two perspectives can be audited. A duel may be marked inconclusive during review; do not force uncertain cases into won/lost.

## 3. Individual metrics

For each identified player, report:

- **Shooting:** total shots, on-target shots, off-target shots, blocked shots, and goals.
- **Passing:** pass attempts, completed passes, accuracy, key passes, passes de ruptura, and crosses. Where possible, report completed/attempted for each subtype.
- **Ball losses:** losses in the defensive, middle, and attacking thirds.
- **Ball recoveries:** recoveries in the defensive, middle, and attacking thirds.
- **1v1 offensive:** attempts, wins, losses, and success percentage.
- **1v1 defensive:** attempts, wins, losses, and success percentage.
- **Goal contribution:** goals and assists.

Assists are assigned according to the chosen competition/event convention and should link to the goal event. An assist may also be tagged as a key pass; this is not an additional pass attempt.

Individual attribution rules:
- Loss: player who had control immediately before the turnover.
- Recovery: player who first establishes controlled possession.
- Pass: player who made the pass; retain receiver separately.
- Shot/goal: player who made the attempt/scored.
- Assist: player credited with the final pass or action leading directly to the goal.
- Duel: attacker and defender are credited from their respective perspectives under the same duel ID.

## 4. Required event data

Minimum event record:

| Field | Purpose |
|---|---|
| event_id | Stable unique identifier |
| duel_id | Links the two sides of a 1v1 |
| match_id, period | Match and half/period |
| timestamp | Match clock time |
| team_id, player_id | Team and actor |
| receiver_id, opponent_id | Optional related players |
| event_type, subtype | e.g. pass / key pass / pass de ruptura |
| outcome | completed, failed, won, lost, etc. |
| start_x, start_y | Ball/action origin in pitch metres |
| end_x, end_y | Ball/action end in pitch metres |
| tracking_ids | Associated tracker identities |
| detection_method | Automatic, assisted, or manual |
| confidence, review_status | Quality control and audit |

The event table is the source of truth. Collective and individual reports should be generated by aggregating this same table, which keeps totals consistent.

## 5. Detection and validation constraints

Pitch Replay provides tracked positions and some derived positional measurements, but it does not currently provide validated recognition for every event in this specification or stable named-player identity. The extension must therefore be staged:

1. Extract and calibrate the video and generate player/ball tracks.
2. Link track IDs to named players, with manual correction where identity switches occur.
3. Generate candidate events from trajectories and ball possession changes.
4. Apply event-specific rules and retain confidence/visibility information.
5. Provide a review screen or editable event file for correcting candidates.
6. Aggregate only validated events into reports.

Metrics requiring interpretation of defensive organization (especially passes de ruptura and 1v1 duels) should not be represented as ground truth from coordinates alone. They need reliable tracking and human review during the initial validation phase.

## 6. Open implementation decisions

- Competition-specific rules for assists and own goals.
- Whether crosses are classified by origin zone and target zone in the report.
- Whether entries, losses, and recoveries should be additionally split by possession phase or transition type.
- How to represent goalkeeper distribution and claims (not in v1.1).
- Whether inconclusive duels appear in the exported report or only in the audit trail.

