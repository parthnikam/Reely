# Reely


## Problem
> Social media algorithm reels continuously push  low-value addictive brainrot content to users.   Users don’t have a simple, fast and secure way to purge unwanted material and replace preferred topics without endless manual scrolling, complex settings or platform-specific workarounds. 


## Solution
> It is a mobile app that removes fruitless content from all your social media platforms and replaces it with useful content that you are genuinely interested in. 

At its core is a hovering island which deploys an agent, the agent views your screen and takes actions on the screen dislikes/removes/blocks unwanted brainrot, and it searches for useful content to follow based on what the user wants. 
It continually keeps a track of the content already removed in a session and updates its memory.   Thus, the agent curates your feed across any social media platform to remove brainrot.  


## Architecture
> The core of the app is an agent which interfaces the screen through a hovering island in a 	user session. 
    
> We construct each session as an agentic graph with four key primitives: 

    1. Observe: Capture current screen (screenshot) + optional accessibility tree. Send to vision model → structured tags + usefulness score. 	
    
    2. Memory: Short-term working memory (current session log, recent tags, last actions, current goal phase). Long-term preference memory (user-defined likes/dislikes + patterns the agent has 		 learned this session).  
Every action writes an entry: what was seen, what was decided, what was clicked, outcome.
