# default leaderboard settings (v1.4.0+)

**SimHub** -> **DynLeaderboard** side tab -> **Dynamic leaderboards** tab

leaderboard name `gaps`

## leaderboard rotation

- :white_check_mark: RelativeOnTrackWoPit
- :white_check_mark: RelativeOverall
- :white_check_mark: PartialRelativeClass
- :ballot_box_with_check: RelativeOnTrack
- :ballot_box_with_check: RelativeClass
- :ballot_box_with_check: PartialRelativeOverall
- :ballot_box_with_check: RelativeCup
- :ballot_box_with_check: PartialRelativeCup

any relative leaderboard will work

## number of positions
- overall leaderboards: 7
- relative leaderboards: 3
- partial relative leaderboards : top 2, relative 2

## properties used by leaderboard

### properties for each car
- `Car information`
  - :white_check_mark: Car.Number
  - :white_check_mark: Car.Manufacturer
  - :white_check_mark: Car.Class
  - :white_check_mark: Car.Class.Color
  - :white_check_mark: Team.CupCategory.Color
  - :white_check_mark: Team.CupCategory.TextColor
- `Lap information`
  - :white_check_mark: Laps.Last.Time
  - :white_check_mark: Laps.Last.S1/2/3
  - :white_check_mark: Laps.Best.Time
  - :white_check_mark: Laps.Best.S1/2/3
  - :white_check_mark: BestS1/2/3
  - :white_check_mark: Laps.Current.IsValid
  - :white_check_mark: Laps.Current.IsOutLap
- `Best to best`
  - :white_check_mark: Laps.Best.Delta.ToClassBest
  - :white_check_mark: Laps.Best.Delta.Dynamic.ToFocusedBest
- `Last to best`
  - :white_check_mark: Laps.Last.Delta.ToClassBest
- `Last to last`
  - :white_check_mark: Laps.Last.Delta.Dynamic.ToFocusedLast
- `Gaps`
  - :white_check_mark: Gap.ToFocused.OnTrack
  - :white_check_mark: Gap.Dynamic.ToFocused
- `Positions`
  - :white_check_mark: Position.Dynamic
- `Pit information`
  - :white_check_mark: Pit.IsIn
- `Other`
  - :white_check_mark: IsFinished
  - :white_check_mark: IsFocused
  - :white_check_mark: IsOverallBestLapCar
  - :white_check_mark: IsClassBestLapCar
  - :white_check_mark: IsCupBestLapCar
  - :white_check_mark: RelativeOnTrackLapDiff

### properties for each driver
- `Names`
  - :white_check_mark: InitialPlusLastName
