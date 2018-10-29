### Use Case 1
##### US.1.1
As a user, I want to access QUOI using the browser toolbar.

|Category|Description|
|--------|-----------|
|Paricipating Actors|User|
|Goal|Access QUOI|
|Trigger|User wants to access QUOI|
|PreCondition|User is using Google Chrome and has QUOI installed|
|PostCondition|User has access to QUOI|
|Flow|1. User clicks on QUOI icon on browser toolbar|
||2. QUOI popup window appears on browser toolbar|
|Exceptions||
|Includes||
|Extends||
|Related Artifacts||

&nbsp;

### Use Case 2
##### US.2.1
As a user, I want to see QUOI within the context menu.
##### US.2.2
As a user, I want to access QUOI using the context menu.

|Category|Description|
|--------|-----------|
|Paricipating Actors|User|
|Goal|Access QUOI|
|Trigger|User wants to access QUOI|
|PreCondition|User is using Google Chrome and has QUOI installed|
|PostCondition|User has access to QUOI|
|Flow|1. User right clicks anywhere on the current page|
||2. Context Menu is displayed|
||3. Icon for QUOI appears on the context menu|
||4. User selects QUOI within the context menu|
||5. QUOI popup window appears on the browser toolbar|
|Exceptions||
|Includes||
|Extends||
|Related Artifacts||

&nbsp;

### Use Case 3
##### US.3.1
As a user, I want to see definitions for my chosen word.
##### US.3.2
As a user, I want to see different definitions and the current dictionaries for a given word.
#### US.3.3
As a user, I want to search for definitions using the search bar.

|Category|Description|
|--------|-----------|
|Paricipating Actors|User|
|Goal|View word definition(s)|
|Trigger|User wants to find a word's meaning|
|PreCondition|User is using Google Chrome and has QUOI installed|
|PostCondition|User views definitions of a word|
|Flow|1. User inputs word via context menu (by highlighting the word and opening QUOI) or search bar|
||2. QUOI popup window displays current definitions of given word|
|Exceptions| 1. Search results return no definition for the given word|
|| 1.1 User is notified that no definitions exist (for the current dictionary)
|Includes||
|Extends||
|Related Artifacts||

&nbsp;

### Use Case 4
#### US.4.1
As a user, I want to access the search bar within QUOI.

|Category|Description|
|--------|-----------|
|Paricipating Actors|User|
|Goal|Access QUOI's search bar|
|Trigger|User wants to access the search bar to look for a word|
|PreCondition|User is using QUOI and is in another page other than the homepage|
|PostCondition|User has access to the search bar|
|Flow|1. User has QUOI window open (from any page)|
||2. User clicks on the back button at the top right of the window|
||3. Popup window changes back to the homepage with the search bar being displayed|
|Exceptions| 1. User is already on the search page|
|| 2. User is not using QUOI|
|| 2.1 User opens QUOI through the context menu (without highlighting a word) or browser toolbar|
|| 2.2 QUOI popup window is displayed and shows the search bar|
|Includes|Use Case 1, Use Case 2|
|Extends||
|Related Artifacts||

&nbsp;

### Use Case 5
#### US.5.1
As a user, I want to toggle which dictionaries to use and not use.

|Category|Description|
|--------|-----------|
|Paricipating Actors|User|
|Goal|Choose which dictionaries to use and not use|
|Trigger|User wants to change dictionaries|
|PreCondition|User is using Google Chrome and has QUOI installed|
|PostCondition|User can choose what dictionaries to use|
|Flow|1. User has QUOI window open (from any page)|
||2. User clicks on option button|
||3. Popup window displays list of dictionaries|
||4. User can toggle which dictionaries to use|
|Exceptions| 1. User is already on the options page|
|| 1.1 User simply toggles which dictionaries to use|
|Includes||
|Extends||
|Related Artifacts||







