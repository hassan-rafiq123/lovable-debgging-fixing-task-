## Overview

This changelog outlines five bugs that were found and fixed in the  
Lead Management & Scheduling App.

---

### 1. Leads Not Saved to Database

**File**: `src/services/databaseService.ts`  
**Severity**: Major  
**Status**: Fixed

#### What Happened

Lead entries appeared in the UI but were lost after a browser refresh.

#### Cause of the Issue

Data was being stored only in local state without any insert operation to Supabase.

#### Solution Implemented

Added a database insert function to run immediately after successful form submission.

#### Result

- ✅ Permanent storage of leads
- ✅ Synced local and remote data
- ✅ Eliminated accidental data loss

---

### 2. AI Response Index Bug

**File**: `src/services/aiHandler.ts`  
**Severity**: Critical  
**Status**: Fixed

#### What Happened

The AI service often replied with a generic fallback message rather than a tailored answer.

#### Cause of the Issue

The code incorrectly accessed `choices[1]` instead of `choices[0]` in the API result.

#### Solution Implemented

Corrected the index to ensure the intended AI-generated text is returned.

#### Result

- ✅ More precise and relevant AI outputs
- ✅ Reduced fallback reliance
- ✅ Improved interaction quality

---

### 3. Duplicate Confirmation Email Issue

**File**: `src/services/emailService.ts`  
**Severity**: Critical  
**Status**: Fixed

#### What Happened

Submitting a lead triggered two identical confirmation emails.

#### Cause of the Issue

The send function was called from two separate points without any control check.

#### Solution Implemented

Removed the extra call and added a safeguard to ensure it runs only once.

#### Result

- ✅ Only one confirmation email per lead
- ✅ Reduced server overhead
- ✅ Lower chance of emails being flagged as spam

---

### 4. Missing Industry Field in Leads

**File**: `src/types/Lead.ts`  
**Severity**: Critical  
**Status**: Fixed

#### What Happened

The industry selected in the form wasn’t being stored in the lead record.

#### Cause of the Issue

The `Lead` interface did not contain an `industry` property after form changes.

#### Solution Implemented

Added the property and ensured proper mapping in form submissions.

#### Result

- ✅ Complete lead data
- ✅ Accurate segmentation options
- ✅ No silent loss of industry information

---

### 5. Router Deprecation Warnings

**File**: `src/routes/routerConfig.ts`  
**Severity**: Minor  
**Status**: Fixed

#### What Happened

Console displayed deprecation warnings during navigation.

#### Cause of the Issue

The router configuration lacked `startTransition` and `relativeSplatPath` flags.

#### Solution Implemented

Added both flags as recommended in the React Router v7 migration guide.

#### Result

- ✅ Warning-free logs
- ✅ Better forward compatibility
- ✅ Cleaner development environment
