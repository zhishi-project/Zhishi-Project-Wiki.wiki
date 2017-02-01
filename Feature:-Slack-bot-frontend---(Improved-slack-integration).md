

|Target Release   |   Incremental demos |
|  ---            |   -----             |
|Document Status   |   `Draft`           |
|Document owner    | Innocent Amadi |
| Designer  | Unassigned        |
| Developers | Cyril, Kolawole, Elsis |
| Senior Engineer | Oreoluwa |
|Tech Team Lead   | Makinwa   |



## Goals

Build a Slack integration to serve as a functional frontend to Zhishi


## Background and strategic fit

Andelans are already used to slack as the major tool of communication. Instead of competing, this feature hopes to complement Slack’s strengths with Zhishi’s awesomeness 😃


## Assumptions (Product and Dev)
* Andelans prefer to do as much as they can on slack
* Andelans will be more likely to integrate with zhishi’s features if they can do so on slack
* Slack’s APIs allow for enough developer integration to allow us achieve this integration goals on the platform
* Zhishi’s backend is robust enough to respond to request from different clients
* Zhishi already has a notification micro service


## Requirements

**Actions flow charts** =>


**System architecture overview** =>


**UML Diagram** =>

|# |Title | User Story | Details | Notes |
| ---- | --- | --- | --- | --- |
| 1. | Post a question on slack | As an Andelan in Andela team on slack, I can type a keyword followed by a question to have it posted on Zhishi | * Non-registered user gets prompted to register automatically. * Registered users get shown a list of related questions to make sure a similar question hasn’t already been asked. | - |
|2. |Answer a question on Slack |As an Andelan, When I get notified of a question on slack, I can answer the question directly on slack | * User can request a list of answers to the said question to prevent duplication. |- |
|3. | Add comments to a question | As an Andelan, when I get notified of a question on slack,  I can comment on the question directly on slack. |* User can request a list of comments to the said question to prevent duplication. |- |
|4. | Tag other slack users or channels to questions, answers and comments directly from slack |As an Andelan, when I post a question, answer or comment on slack, then I can tag another slack user or a channel to get it posted to that channel or get the user notified. * Users can tag another slack user or a channel to get it posted to that channel or get the user notified.| * User tag other users and/or channel using slack username and/or channel name. |- |
|5. |Search for already asked questions. | As an Andelan, I can search for related questions on Zhishi using a specific keyword followed by a string to search with. |* User can search zhishi’s database directly from search| - |
|6. | Vote on questions, answers and comment. | As an Andelan, when I see a zhishi question, answer or comment on slack, then I can vote on it while still on slack. |<ul><li>User can upvote or downvote and see how their vote affect the total points allocated.</li><li>User gets notified on Slack when their question, answer or comment is upvoted</li></ul> |- |


