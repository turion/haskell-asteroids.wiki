# Meeting 2016-05-09

## Members

Liv, Chris

## Content

### work Flow
* Branching and issue tracking
    * New issue [issue number and title]
    * `git checkout master`
    * `git pull`
    * `branch-name := #issueNumber-keyWord` - e.g. for issue # 8 with title "create necessary datatypes" --> branch-name := "#8-datatypes"
    * `git checkout -b [branch-name]`
    * work...
    * `git commit ...`
    * `git fetch`
        * if changes in master:
        * `git checkout master`
        * `git pull`
        * `git checkout [branch-name]`
        * `git merge master`
    * `git push origin [branch-name]`
    * github.com --> pull requests
    * create pull request from [branch-name] into master with message "closes #[issue number]"
    * Chris will merge pull requests
* Document meetings, concepts, important features either in wiki and or in comments of code
* Meetings on Mondays 16:15 - 17:45 and regularly on Wednesday 16:00 - 17:30
* Report in Overleaf --> Chris creates template

### Game concept
* Two worlds possible:
    * Torus edges (if camera fixed on ship, edges not really noticable)
    * Torus edges, but with a certain radius around the ship, the ship stays always in center of current world (camera as well)
* Camera:
    * Fixed on ship is preferable
    * Orientation as ship is desirable
* Goal / content:
    * Survive
    * Avoid hitting asteroids
    * Farming of some kind by destruction
    * Different kinds of asteroids: normal, farm, big farm, super solid, ... (different materials?)
    * Power ups in form of weapons, more life, ... (passively, but actively is nice to have)
    * Enemies spawn over time | different types, heavy, strong, fast ...
    * (possibly multiplayer --> death match, team deathmatch, coop...)
* Controls via keyboard
* Physics
    * Gravity?
    * Asteroid collision?
    * Acceleration and thrust?

### Milestones

1. Display space ship
2. Display asteroids
3. Move space ship
4. Moving asteroids
5. Collision
6. Shooting
7. Gamge concepts (points, enemies, asteroid kinds)

## Next meeting
* Ask about report
* Report proceedings
* Ask for guidance