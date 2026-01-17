# Features
1. Authentication with Clerk - Prudent & Jeremiah 0%
2. Profile Onboarding - Emmanuel & Dominion 0%
3. Catalog for Profiles - Joseph & Queen — 50%
4. Convex Integrating - Prudent - 100% ✅
5. Simple Searching Feature for Profile - 
6. Sorting & Filters
7. User Profile Page
8. User Dashboard

## Auth with Clerk
We want anyone to signup and login using Clerk. That includes session management.

## Profile Onboarding
Basically some information from the users. 
1. Full name
2. Email - comes from clerk
3. Phone Numbers 
4. Role

## Catalog for Profiles
1. We want to see a list of profiles on the platform

# Interfaces
```ts
interface AuthUser { 
  identifier: "email" | "phone" | "uid"
  password: string;
}

interface Profile { 
  firstName: string;
  lastName: string;
  profileImage: string;
  email: string;
  phoneNumbers: string[]
  username: string;
  title: Title['id']
}

interface Title {
  id: string;
  name: string // e.g Software Engineer, Student
  role: Role['id']
}
```
