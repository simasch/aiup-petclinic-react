# Use Case: View Veterinarians

## Overview

**Use Case ID:** UC-002   
**Use Case Name:** View Veterinarians   
**Primary Actor:** Visitor   
**Goal:** Browse the list of veterinarians employed at the clinic along with their specialties.   
**Status:** Approved

## Preconditions

- At least one veterinarian exists in the database (otherwise the list is simply empty).

## Main Success Scenario

1. Visitor opens the "Veterinarians" page in the navigation bar.
2. The frontend requests the first page of veterinarians from the REST API (e.g. `GET /api/vets?page=0`).
3. The backend returns the page as JSON; for each vet it includes the first name, last name, and the list of
   specialties.
4. The frontend renders the veterinarians list showing, for each vet, the first name, last name, and a comma-separated
   list of specialties (or "none" if no specialties are held).
5. As the Visitor scrolls toward the end of the list, the frontend requests and appends the next page from the REST API
   until all entries have been loaded.

## Alternative Flows

### A1: Data-Access Error

**Trigger:** The REST API fails to load veterinarians in step 3.
**Flow:**

1. The backend returns an HTTP error response with a JSON error body.
2. The frontend shows the application error view (UC-010) instead of the vet list.
3. Use case ends.

## Postconditions

### Success Postconditions

- The requested page (or full list) of veterinarians is rendered or returned to the caller.
- No data is modified.

### Failure Postconditions

- On data-access errors, the application error view is shown and no vet list is displayed.

## Business Rules

### BR-001: Paged Loading

The veterinarians list is loaded incrementally: the REST API serves veterinarians in pages and the frontend fetches the
next page as the user scrolls (infinite scrolling). There are no user-visible page controls.

### BR-002: Specialty Ordering

Within each vet, specialties are listed alphabetically by name.

### BR-003: Anonymous Access

Browsing veterinarians does not require authentication.
