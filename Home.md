Random notes for Redesign

Goal: Permit use as general scorekeeping application.
Required change: Store round results as deltas in score. Store additional details with a round result that are game-specific.

Game has Rounds
Round has player scores
Round has round details

Game can produce a list of RoundSummary -> cumulative score for each player.

ScoresheetView -> gets cumulative scores from game model to render from
ScoresheetView -> Game-specific rendering gets game-specific data for each round
ScoresheetHeader -> Get last round's cumulative scores


PlayRound - outcome of a round should be a Round (per-round scores and potentially game-specific data)


