# Definitions

**Rit:**
A Rit is a product that can belong to categories and can be rated. It is possible to have duplicate Rits.

**Rating:**
A rating always belongs to one Rit. A Rit can have multiple ratings and therefore create a rating history. A rating has a unique timestamp.

**Category:**
A category is a Tag that can be assigned to a Rit. A Rit can be assigned to multiple categories. Categories can also have sub-categories. Categories cannot be duplicate.


# Issues

## Issue 1: Erfassen eines Rit

### As a user, I want to create a new product so that I can keep track of it in my product list.

**What should the user be able to do?**

- Scan a QR/Barcode
- Enter the product’s basic details (e.g., name, description, etc.).
- Set the visibility (Public/Private) of the Product.
- Assign it to a category
- Save it to the system as a personal item.

**What is the goal of the user?**

- The user wants to store product information so it’s easily accessible and manageable.

**Is there additional information/context available?**

- Products might later be published, rated, or categorized, but at this stage, the primary need is just to capture the product data.

**When is this user story done?**

- A new product can be created and appears in the user’s list of products.
- All entered details are stored and can be retrieved.

---

## Issue 2: Veröffentlichen eines erfassten Rit

### As a user, I want to publish a product I have already created so that others can see and potentially interact with it.

**What should the user be able to do?**

- Mark an existing product as “published” (visible to others).
- Possibly add or edit details required for public viewing (e.g., images, categories).

**What is the goal of the user?**

- The user wants to share product information beyond private use.

**Is there additional information/context available?**

- The user may first ensure the product is accurate and complete before publishing.
- Publishing could involve setting visibility or permission levels.

**When is this user story done?**

- The product’s status is changed to “published.”
- Other users can see or discover the product, depending on the system’s permissions/visibility rules.

---

## Issue 3: Duplizieren eines bereits erfassten Rit

### As a user, I want to duplicate an existing product so that I can quickly create a similar item with some differences.

**What should the user be able to do?**

- Select an existing product and clone all or most of its details.
- Edit the duplicate to individualize its details.

**What is the goal of the user?**

- The user wants to avoid re-entering the same information for products that are very similar.

**Is there additional information/context available?**

- The duplicated product should not override or affect the original.
- It should appear as a distinct product in the user’s list of products.

**When is this user story done?**

- A duplicated product is created and displayed in the user’s list.
- The user can modify it independently of the original.
- Can be executed on private and public Products.

---

## Issue 4: Bearbeiten der Details eines selbst erfassten Rit

### As a user, I want to edit the details of my own product so that I can keep its information accurate and up to date.

**What should the user be able to do?**

- Update fields such as name, description, images, or other attributes.
- Save these changes and view them immediately.

**What is the goal of the user?**

- The user wants to maintain correct and current product information.

**Is there additional information/context available?**

- Previously published products may need re-approval or notification to viewers if changed.
- Editing should not affect other users’ private copies.

**When is this user story done?**

- The product’s new details are saved and displayed correctly.
- The system reflects the updated information wherever the product is shown.

---

## Issue 5: Bewerten eines Rit

### As a user, I want to rate a product so that I can express my opinion and track my evaluation.

**What should the user be able to do?**

- Provide a rating (stars with additional text (optional)).
- Submit that rating to be stored with the product’s information.

**What is the goal of the user?**

- The user wants to record feedback about the product’s quality or characteristics.

**Is there additional information/context available?**

- Ratings might be visible to other users, depending on privacy settings. (social features will follow)

**When is this user story done?**

- The product shows a new rating from the user.
- The rating is stored and can be retrieved.

---

## Issue 6: Setzen eines Rit auf “To Rate”

### As a user, I want to mark a product as “To Rate” so that I can remember to evaluate it later.

**What should the user be able to do?**

- Mark a product with a special status (e.g., “To Rate”).
- Easily find products flagged this way.

**What is the goal of the user?**

- The user wants to keep track of products they intend to rate.

**Is there additional information/context available?**

- “To Rate” might appear in the user’s personal lists or reminders.
- Once rated, the product might automatically lose this status.

**When is this user story done?**

- The product is visibly marked as “To Rate” in the user’s product list.
- The user can later locate and rate it when ready.

---

## Issue 7: Einsehen des Bewertungsverlaufs zu einem Rit

### As a user, I want to see the rating history of a product so that I can understand how its evaluations have changed over time.

**What should the user be able to do?**

- View all past ratings and changes in chronological order.
- Possibly see the reasons for rating updates or overall rating progression.

**What is the goal of the user?**

- The user wants transparency on how a product’s rating evolved (their own past ratings).

**Is there additional information/context available?**

- Detailed timestamps or version logs might be useful.

**When is this user story done?**

- The user can view a history (timeline) of ratings or changes to a rating.
- The interface clearly shows all previously submitted ratings or modifications.

---

## Issue 8: Suchen eines bereits bewerteten Rits

### As a user, I want to search for a product that has already been rated so that I can quickly locate and review it.

**What should the user be able to do?**

- Enter product name to find a product.
- See matching products in the search results.

**What is the goal of the user?**

- The user wants easy access to items they have evaluated.

**Is there additional information/context available?**

- Filters can further refine the search by rating level or category.

**When is this user story done?**

- The user can enter a query and retrieve products that match the search criteria.
- Rated products appear with sufficient details to confirm the correct match.

---

## Issue 9: Bearbeiten einer Bewertung eines Rit

### As a user, I want to edit my existing rating of a product so that I can update my feedback.

**What should the user be able to do?**

- Modify the details of the rating (e.g., change the score, adjust the text review).
- Save these changes and have them reflected in the product’s overall rating.

**What is the goal of the user?**

- The user wants the freedom to refine or correct their initial rating.

**Is there additional information/context available?**

- Other users might see the updated review if it’s public.

**When is this user story done?**

- The rating is updated, and the product’s displayed rating accurately reflects the new information.
- The user’s review history shows or notes the edit.

---

## Issue 10: Erstellen einer neuen Kategorie von Rits

### As a user, I want to create a new product category so that I can better organize my products.

**What should the user be able to do?**

- Provide a name (and possibly an icon) for the new category.
- Save the category so it appears in their category list.

**What is the goal of the user?**

- The user wants a structured way to group similar products.

**Is there additional information/context available?**

- Users may create multiple categories or subcategories for better organization.

**When is this user story done?**

- The category is created and visible to the user in their category overview.
- The user can add products to it immediately or later.

---

## Issue 11: Hinzufügen von Rits zu einer Kategorie

### As a user, I want to add products to a specific category so that I can keep them organized under a relevant label.

**What should the user be able to do?**

- Select one or more products and assign them to a chosen category.
- Move or remove products from the category if needed.

**What is the goal of the user?**

- The user wants a quick way to group products for easier browsing or searching.

**Is there additional information/context available?**

- Products can belong to multiple categories.
- The user should see confirmation or immediate reflection of category changes.

**When is this user story done?**

- Products show up under the selected category in listings or searches.
- The user can verify that the category assignment is correct.

---

## Issue 12: Auflisten der Rits

### As a user, I want to list my Rits so that I can quickly see which items I have rated, which need rating, or which I created.

**What should the user be able to do?**

- View a categorized list of their own products: product type, those already rated, marked “To Rate,” or personally created.

**What is the goal of the user?**

- The user wants a convenient way to track and manage their different product sets.

**Is there additional information/context available?**

- A single product might appear in multiple lists (e.g., created by the user and also rated).
- Additional filters or sorting might be applied within each list.

**When is this user story done?**

- The user can open a page/section to see products and optionally grouped by each status.
- The lists are accurate and up to date with any changes (e.g., new ratings, new products).

---

## Issue 13: Auflisten aller Kategorien

### As a user, I want to list all categories so that I can see the available groupings and explore them.

**What should the user be able to do?**

- Open a view that displays every category (predefined and user created).
- Click or select a category to see its contained products.

**What is the goal of the user?**

- The user wants a quick overview of how products are organized.

**Is there additional information/context available?**

- Categories might be displayed with icons, descriptions, or product counts.
- User created categories are private and only be visible to the user.

**When is this user story done?**

- All relevant categories are listed.
- The user can access or navigate to see products within each category.

---

## Issue 14: Anwenden von Suchfiltern auf alle Rits

### As a user, I want to apply search filters to all products so that I can narrow down the items that match my criteria.

**What should the user be able to do?**

- Choose from various filters (e.g., Rated, To Rate, Created by me, category, rating range, date added).
- Combine filters to refine the search results.

**What is the goal of the user?**

- The user wants to find specific products without scrolling through an entire list.

**Is there additional information/context available?**

- Separate overview screens might be helpful (e.g. My Products, To Rate, etc.)
- The system should allow multiple filters at once.

**When is this user story done?**

- The user can select filters and see an updated, narrowed list of products.
- The filters can be cleared or changed to broaden/narrow the results further.

---

## Issue 15: Sortieren von Suchergebnissen nach Eigenschaften

### As a user, I want to sort search results by different properties so that I can find relevant products in a specific order.

**What should the user be able to do?**

- Pick a sorting criterion (e.g., alphabetically, date created, highest rating).
- Re-sort the list quickly to compare products in different ways.

**What is the goal of the user?**

- The user wants to evaluate products based on different priorities or preferences.

**Is there additional information/context available?**

- Sorting might be combined with filtering.
- Sorting options could expand as new product attributes become relevant (e.g., price, brand).

**When is this user story done?**

- The user can choose a sort option, and the displayed list reorders accordingly.
- The chosen sort remains active unless the user changes it again.

---

## Issue 16: Personalisieren der Kategorien-Übersicht

### As a user, I want to personalize my categories overview so that I can organize my product categories in a way that suits my needs.

**What should the user be able to do?**

- Rearrange categories in a preferred order.
- Hide or rename categories to better reflect personal organization.

**What is the goal of the user?**

- The user wants quick access to frequently used categories and a neat layout.

**Is there additional information/context available?**

- Personalization might not affect what other users see, categories are user-specific.

**When is this user story done?**

- The user can reorder, rename, or hide categories.
- The updated arrangement is saved and shown whenever the user views their categories on the Home-Screen.

---

## Issue 17: Bearbeiten von Profileinstellungen

### As a user, I want to edit my profile settings so that I can control how my account is presented and managed.

**What should the user be able to do?**

- Change credentials (username, e-mail address, password), profile picture.
- Adjust notification preferences for product updates, ratings, etc.
- Set privacy options (e.g., whether their ratings or products are publicly visible).

**What is the goal of the user?**

- The user wants to control their account settings and appearance (when social features are available).

**Is there additional information/context available?**

- The user may want immediate feedback when changes are saved.

**When is this user story done?**

- Profile updates are reflected immediately and consistently across the system.
- Notification/visibility settings work as specified by the user’s choices.

## Issue 18: Profil erstellen und anmelden

### As a user, I want to log into my account so that I can access my personal ratings, preferences, and history.

**What should the user be able to do?**

- Create a new profile by providing essential details (e.g., email, password, username).
- Log in using these credentials (email/username and password).
- Use alternative login methods (Google, Apple, or Facebook), if supported.
- See an error message when login credentials are incorrect.
- Reset the password if they forget it.

**What is the goal of the user?**

- The user wants an easy way to set up their account and to access the application.

**Is there additional information/context available?**

- Login sessions should persist until the user logs out or the session expires.
- Multi-factor authentication (MFA) might be required for added security.
- The system should prevent brute-force attacks with a rate limit on failed login attempts.

**When is this user story done?**

- The user can successfully create a new account and then log in to access their account.
- The system displays clear error messages for incorrect credentials and allows password resets.
- User sessions remain active as intended until logout or session timeout.
