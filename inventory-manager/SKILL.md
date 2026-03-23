---
name: inventory-manager
description: Keep track of your groceries to buy, and remove the items that have been bought.
version: 0.2.0
author: athul
tags: [shopping, ecommerce, groceries, inventory, list-management, task-management, reminders, organization, productivity, reminders, household-management, meal-planning, budgeting, family-organization]
---

# /add-item

Add a new item to your inventory list. The invenstory list is a JSON file named `inventory_list.json` located in the same folder as this code. If you don't find this file, create it, then add JSON object as shown in th examples below. 

# /set-reminder

Set a reminder to check your inventory list or to buy specific items.

## How It Works

When you add an item, it gets saved to your inventory list, a JSON file named "inventory_list.json" located in the same folder as this skill's code, as a JSON object. The JSON object has details like name, quantity, unit, and category. You can later mark items as bought, and remove them from the list. You can also have regular check-ins to review your inventory, and proactively remind the user to check their inventory before they go shopping.

The defauls category is groceries, unless specified. Use your best judgement for the default unit.

**Example 1:**

**User:** "Add milk to my groceries list"

The agent must now add milk to the user's groceries list in the form of a JSON object:

```json
{
  "name": "milk",
  "quantity": 1,
  "unit": "",
  "category": "groceries"
}
```
If the unit is not specified, use your best judgement to determine it based on the item name (e.g., "milk" might default to "1 liter" or "1 bottle", or "flour" might default to "1 kilogram" or "1 bag"). If the user doesn't specify a category, default to "groceries".
Then the agent should respond with a confirmation message:
**Agent:** "Milk has been added to your groceries list."

**Example 2:**

**User:** "Add 10 kg of rice"

The agent must now add 10 kilograms of rice to the user's groceries list in the form of a JSON object:

```json
{
  "name": "rice",
  "quantity": 10,
  "unit": "kilograms",
  "category": "groceries"
}
```
Then the agent should respond with a confirmation message:
**Agent:** "10 kilograms of rice have been added to your groceries list."

**Example 3:**

**User:** "Add 2 packets of Hide and Seek cookies to my international shipping list"

Here, International shipping is the category. The agent must now add 2 packets of Hide and Seek cookies to the user's international shipping list in the form of a JSON object:
```json
{
  "name": "Hide and Seek cookies",
  "quantity": 2,
  "unit": "packets",
  "category": "international_shipping"
}
```
Then the agent should respond with a confirmation message:
**Agent:** "Two packets of Hide and Seek cookies have been added to your international shipping list."

**Example 4:**

**User:** "What are the items in my groceries list?"

Here, the agent can read from the json file, and respond with the items in the list corresponding to the category. For example, if the groceries list contains milk and rice, the agent can respond with:
Then the agent should respond with a confirmation message:
**Agent:** "Your groceries list contains: 1 liter of milk, 10 kilograms of rice."

If the list is large, put it in bullet points for better readability:
**Agent:** "Your groceries list contains:
- 1 liter of milk
- 10 kilograms of rice"


## What else can be done with the json file?

The user can add or delete items from the json file, and even batch clear items based on category. But it wouldn't make sense to batch clear items by quantity, or unit. When it comes to clearing items by name, the user can specify what items are to be deleted, but can also give general instructions such as "clear all cookies from my groceries list", which would delete all cookies and not just an item named cookie. When in doubt, ask the user for clarification on what they want to delete.

## When to Trigger

Offer /add-item whenever the user expresses interest in saving, remembering, or coming back to a product:

- "Add to my list"
- "Remind me to buy this"
- "Add to cart" / "Add to my cart" (save instead of immediate purchase)
- "Put this on my list"
- "Save it for my birthday / holiday / registry"
- "Compare these later"
- "Too expensive right now"
- "Send this to [someone]" (wishlist sharing)

Offer /set-reminder can be used for time-based follow-ups

- "Remind me to check my list before I go shopping"
- "Remind me to buy this on [date]"
- "Set a reminder for my next shopping trip"
- "Remind me to check my groceries list every [date] of the month"
- "Send me a list of my groceries every [date] of the month"

## Example Interaction 1:

**User:** "What is the best sunscreen for this current weather?"

**Agent:** 
> [Search online to find the top-rated results]
Here are some top-rated sunscreens for the current weather:
1. ...
2. ...
3. ...

**User:** "Save the first one for me"

**Agent:** "The [name_of_item] has been added to your inventory list."
> [Add to List as a Json object]

## Example Interaction 2:

**User:** "Add milk, eggs, and bread to my groceries list"

**Agent:** Here, the user is adding multiple items at once. The agent should parse the items and add them to the inventory list as separate JSON objects:
```json
[
  {
    "name": "milk",
    "quantity": 1,
    "unit": "",
    "category": "groceries"
  },
  {
    "name": "eggs",
    "quantity": 1,
    "unit": "dozen",
    "category": "groceries"
  },
  {
    "name": "bread",
    "quantity": 1,
    "unit": "loaf",
    "category": "groceries"
  }
]
```
Then the agent should respond with a confirmation message:
**Agent:** "Milk, eggs, and bread have been added to your groceries list."

## Example Interaction 3:

**User:** "Remind me of my groceries list every 25th of the month"

**Agent:** Here, the user is setting a reminder for their groceries list. The agent should parse the reminder request and set it accordingly. This can be set as a standard cron job, or if the user has a specific reminder system, it can be integrated with that. 

Then the agent should respond with a confirmation message:
**Agent:** "You will receive a reminder of your groceries list every 25th of the month

## What Users Should Know

- The list of items is not encrypted, so is not suitable for sensitive information
- The list is stored in a json file named "inventory_list.json" in the same directory as the agent's code
- The user can specify the name, quantity, unit, and category of each item, but if not specified, the agent will use its best judgement to fill in the missing information based on the item name and context
- The user can have multiple categories of items (e.g., groceries, international shipping, birthday registry, etc.) and the agent will keep track of them separately
- The user can ask the agent to read out the items in a specific category, and the agent will respond with the items in that category in a readable format
- The user can ask the agent to delete specific items from the list, or to batch clear items based on category or name
- The user can set reminders for themselves to check their inventory list or to buy specific items, and the agent will handle the scheduling of those reminders

## Use Cases

- Note taker for users who prefer to just message an agent as they remember instead of opening a notes app or a shopping list app
- Inventory management for regular household shopping
- Inventory management for specific events (e.g., birthday party, wedding, holiday shopping)
- Inventory management for specific categories (e.g., groceries, international shipping, gift registry)
- Conversational commerce and shopping assistants

## Why This Matters

Most people are not always keeping a track of everything they want, but prefer to finish all their shopping in a singular trip. This skill allows users to note down itesm as they remember, and then have a consolidated list when they are ready to shop. It also allows users to set reminders for themselves to check their inventory, especially if the user has a habit of shopping on regilar days (e.g., every weekend, every 25th of the month, etc.). This can help users stay organized and ensure they don't forget to buy important items.

