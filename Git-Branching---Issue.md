# Git Branching - Issue

## New Issue
Jedes neue Issue welches auf dem Board erstellt wird, muss mit einer eindeutigen ID gekennzeichnet sein. Der Name sieht dann wie folgt aus: > MillN - IssueXY> 
Jedem Issue muss ein Label der Layer, ein Assignee, das Projekt und ein Milestone zugeordnet sein.

## New Branch
Jedem Issue wird ein neuer Branch zugeordnet. Hier ist wichtig dass die IssueID die gleich ist wie die BranchID. Die Namenskonvention sieht daher wie folgt aus: > MillN-IssueXY> 
Alle Branches werden von dem backtotheroot Branch abgeleitet. Für ein Subissue wird von dem aktuellen Branch aus abgeleitet.

Hat man ein Issue abgeschlossen, dann wird zunächst ein PullRequest auf den backtotheroot Branch gestellt, welcher vom Teamkollegen gereviewed wird. In dieser Zeit wird das Ticket in die > In Review > Spalte geschoben. Sobald der PullRequest angenommen wird kann auch das Ticket geschlossen werden