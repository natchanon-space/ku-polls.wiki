## Goal

1. The UI has better navigation and layout.
2. The questions have end date for voting.

## Features

1. The `Question` has `end_date` attribute which is the ending date for voting.
2. The `Question` has the following methods:
  - `is_published` returns `True` if the current date is on or after the question’s publication date
  - `can_vote` returns `True` if voting is currently allowed for this question
3. The UI has been improved.

## Acceptance Criteria

1. Navigation is navigate to the page properly.
2. Index page shows all active questions.
3. Clients can vote before ending date, not after that.