# Adult You Wiki

## 1. Login
- /login → Home

## 2. Home (/home)
- User Dashboard
  - Profile
  - XP
  - Progress Summary

## 3. Core Areas under Home
- Branches
  - /branch/:branchId
    - Branch Overview
    - Modules
      - /module/:moduleId
        - Module Overview
        - Games
          - /game/:gameId
            - Game Overview
            - /play (Execute Game)

- Wherecrow's Perch
  - /search
    - Search Overlay
    - Branch Filtering
    - Chat with Wherecrow AI
    - /back/:back (Return Home)

- Octacle Workshop
  - Profile Settings
  - Accessibility Settings
    - Language Settings
      - Change Language
      - Confirm Change

- Community Garden
  - /community garden/:linktree
    - Launch Linktree

- Woods of Wisdom
  - Playlists
    - Playlist Overview
    - Modules in Playlist
    - Know Pages
      - Learning Sessions (Text/Audio/Video/Interactive)

---

## 4. Data Objects
- User
- Branch
- Module
- Game
- Know

## 5. Core Functions
- Play Game (`playGame(gameId)`)
- Launch Linktree (`launchLinktree(link)`)
- Chat with Wherecrow (`chatWithWherecrow(input)`)

## 6. Systems Behavior (Observer Pattern Notes)
- Observers announce without knowing listeners
- Dynamic observer lists
- Non-blocking UI thread
- Lightweight notification system