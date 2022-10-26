# Introduction
This is the standard process of development in Ruby on Rails framework. All of the team members should go through this document and apply best practices mentioned in this document in their day to day working.

## Pre-Required Setups
1. Ruby on Rails
1. MySQL
1. Sublime/VS code or preferred editor of your choice
1. Project Setup (Each product have its own database along with database for unit testing)

## Redmine
* All members must do their work against a Redmine ticket. 
* They should also log the time against that Redmine on daily basis.
* If the specifications or design changes are happening then the document should be updated accordingly linked in the Redmine
* All fields should be filled properly in Redmine like status, assignee, reviewer, QA etc (all fields must be filled properly before the status marked deployed)
* Comments are mandatory for the discussion with PM or any stakeholder about what was the outcome of discussion

## Design Approvals
All features having database changes/additions or dealing with complex logic must be discussed with **`Seniors`** and approval will be required before starting implementation. However the task assignee should have prior analysis of design and impact on application w.r.t performance, security, scalability and user experience etc.
## Query Performance
All developers need to analyze their code from performance perspective. <br/>Developers should run `EXPLAIN` statement on the query and verify the indexes and possible number of rows scanning etc.
<br/>Developers should also visualize the impact of query on a large scattered database i.e. records against that query are not continuous and are in millions.
<br/>Developers should also review their code and run `bullet` gem on their code to avoid any `N+1` queries. And also run the `rake-mini-profiler` for any computation/memory impact due to their code.
## Security Analysis
## Coding Conventions/Styles
## Test Cases
## DRY coding
## Staging Test
## Production Test
## Integrations Setup
## Integrations Checklist
## API Checklist