# Use Case: View Application Error

## Overview

**Use Case ID:** UC-010   
**Use Case Name:** View Application Error   
**Primary Actor:** Visitor (and Clinic User, via any failure flow)   
**Goal:** Present a friendly error page in the React frontend whenever a REST API call fails or a route cannot be resolved, so users are never shown a raw stack trace or an unstyled error. Also reachable on demand via the "Error" navigation link, which mirrors the Spring PetClinic `/oups` demonstration page.   
**Status:** Approved

## Preconditions

- The PetClinic application (frontend and backend) is running.

## Main Success Scenario

1. A failure occurs — a REST API call returns an error status, the user navigates to a route that does not match any
   registered frontend route, **or** the user clicks the "Error" link in the navigation.
2. The frontend resolves the failure to the application error view.
3. The frontend renders the application error view inside the application shell (header and navigation) showing:
    - A heading "Something happened...".
    - A paragraph with the error message returned by the API (or a generic message for unmatched routes).
    - A "Back to Home" link that returns the user to the welcome page (UC-001).
4. Visitor optionally follows the "Back to Home" link to exit the error flow.

## Alternative Flows

### A1: Resource Not Found

**Trigger:** A REST API call returns HTTP 404 — for example UC-005 A1 when an unknown owner id is supplied, or
UC-006 / UC-007 / UC-008 / UC-009 when an owner or pet id cannot be resolved — or the user opens a URL that does not
match any registered frontend route.

**Flow:**

1. The frontend resolves the failure to the not-found variant of the error view.
2. The frontend renders the error view using the message from the API's 404 response (or a default "not found" message
   for an unmatched route).
3. Use case ends.

### A2: Unexpected Error

**Trigger:** A REST API call returns HTTP 500 (or any other unexpected error response), including the error returned by
the `/oups` demonstration endpoint.

**Flow:**

1. The frontend resolves the failure to the generic variant of the error view.
2. The frontend renders the error view using the message from the API's error response.
3. Use case ends.

## Postconditions

### Success Postconditions

- The application error view is rendered inside the application shell.
- The navigation header remains available so the user can leave the error view via any nav link.
- No data is modified.

### Failure Postconditions

_None — the error view is itself the terminal state for failed navigations._

## Business Rules

### BR-001: Anonymous Access

The application error view is reachable without authentication. This matches UC-001 and UC-002.

### BR-002: Navigation Shell Preserved

The error view renders inside the application shell so the header and navigation remain functional. Users are never stranded on a blank page.

### BR-003: Message Only, No Stack Trace

The API error responses and the error view display a human-readable message but never a stack trace. Stack traces remain visible in server logs and developer tools only.

### BR-004: `/oups` Demonstration Endpoint

A `/oups` demonstration endpoint exists purely to showcase the error view. Calling it always returns an error response whose message is `"Expected: controller used to showcase what happens when an exception is thrown"`, matching the Spring PetClinic original.
