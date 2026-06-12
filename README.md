# construction-contact-form-automation

## What it does
When a homeowner submits a quote enquiry on a construction company website, this automation:

1. Creates a contact in OnePageCRM automatically
2. Tags the contact as a Website Enquiry
3. Creates an immediate next action — "Call re: website enquiry"
4. Creates a Day 3 follow up next action
5. Logs the submission to Google Sheets for tracking

## The problem it solves
Trades businesses receive enquiries through their website but have no systematic way to capture them. Leads go cold because the owner is on site and forgets to call back. This automation makes sure every enquiry is captured and followed up without any manual work.

## Tools used
- Tally — contact form
- Make.com — automation layer
- OnePageCRM — CRM and next action management
- Google Sheets — submission tracking

## Flow diagram
Tally form submitted → OnePageCRM contact created → Tagged → Next action (today) → Next action (day 3) → Google Sheets row added

## Status
✅ Complete and working
